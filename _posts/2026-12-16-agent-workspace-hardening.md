---
title: "AI 에이전트에게 터미널 맡기기: 권한 규칙이 실제로 뚫린 자리와 4겹 잠금"
description: "개인 Mac에서 Claude Code에 셸을 맡기며 권한 규칙, git-guard 훅, macOS Seatbelt 샌드박스, GitHub 원격 보호의 4겹 잠금을 쌓고, 실제로 뚫린 우회 경로와 남은 빈틈을 시험으로 기록했다."
date: 2026-12-16 08:30:00 +0900
categories: [AI Agent, Security]
tags: [claude-code, managed-settings, sandbox, seatbelt, pretooluse, git-guard, least-privilege]
---

<details markdown="1">
<summary><strong>English Summary</strong> (key results &amp; reproduction scope)</summary>

**Topic.** A least-privilege setup for running Claude Code with shell access on a personal Mac, built as a four-layer lock (permission rules, a `PreToolUse` git-guard hook, macOS Seatbelt sandbox, and GitHub remote protections), together with the concrete bypasses observed when testing each layer.

| Item | Value |
|---|---|
| Test date and environment | 2026-11-01 (20-step managed-settings test); macOS 26.2, Apple Silicon; Claude Code 2.1.309; gh 2.103.3 / git 2.56.0 (Homebrew) |
| git-guard hook local test | 70 of 70 as expected (47 blocked, 23 allowed); re-run on 2026-12-16: `OK 70, FAIL 0` |

- **Prefix matching gap:** permission rules inspect the start of the command string, so `git -C <path>` and reordered flags slipped past force-push and delete rules. Every git deny and ask rule was paired with a `git -C *` twin in the first release.
- **Wildcard warning trap:** `Bash(git push * :*)` triggered a `reads its '*' literally` startup warning and blocked nothing. Replacing it with `Bash(git push * :**)` and `Bash(git push * :* *)` (plus `git -C *` pairs) cleared the warning. Startup warnings must be verified with a live command test, since false alarms also occurred.
- **Full-command hook:** an ~80-line `/bin/sh` `PreToolUse` hook splits commands on `;`, `|`, `&`, and newlines, skips git global options, and blocks destructive git operations including `/usr/bin/git`, `sh -c`, and `$(...)` forms. False positives are kept on purpose, and `onFailure: "block"` is required so a missing or timed-out hook fails closed.
- **Sandbox cwd write leak:** Claude Code automatically allows writes to the session working directory even inside a `denyRead` folder. Adding every `denyRead` path to `denyWrite` closed the leak.
- **Read-deny side effect and sandbox gaps:** a `Read(...)` deny rule also applied inside the sandbox and broke `gh` and git credential reads, so the agent can read its own token file. Outside the sandbox, `WebSearch` and `WebFetch` ignored `allowedDomains`, `gh` runs in `excludedCommands` due to a proxy certificate error (`x509: OSStatus -26276`) while remaining subject to permission rules and Bash hooks, and SSH push failed inside the sandbox (remotes switched to HTTPS).
- **Two-session supply-chain escape:** hooks and MCP servers run outside the sandbox with user privileges, while the agent can write inside the repository; if file writes and required approvals are permitted, a repo-local hook or MCP entry could run in the next session. Blocking session-2 execution via `allowManagedHooksOnly`, `allowManagedMcpServersOnly`, `allowedMcpServers: []`, and `enableAllProjectMcpServers: false` is the primary defense (both repo hooks and repo MCP servers stayed blocked even after folder trust and MCP approval). Denying `Edit` on `.claude/` and `.mcp.json` serves as a secondary guard; whether shell writes succeed under this setup was not tested.
- **Remote final boundary:** separate agent gh and git config directories (using absolute home paths in managed `env`, plus `push.default = current`), a minimal fine-grained PAT (Contents, Pull requests, Issues read/write; Metadata read), and a default-branch ruleset (no deletion, no force push, empty bypass list).
- **Limits:** same user account (not full isolation); version-bound observations; in-session block results for the published example config were not separately recorded.

Settings and test records: [midopa-dept/agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)

</details>

AI 코딩 에이전트에게 내 Mac 터미널을 맡겨 시험해 보니, 두 곳은 시험에서 뚫렸고 한 곳은 가능한 탈출 경로가 드러났다.

1. 원격 이력을 덮어쓰는 `git push --force`를 막아 뒀는데, 작업 폴더를 인자로 넘기는 `git -C <경로> push --force`가 그대로 통과했다.
2. 읽기 금지로 묶은 `~/Documents`에서 세션을 열었더니 `touch`로 새 파일이 만들어졌다.
3. 저장소 설정 파일에 자동 실행 명령이 심어지고 파일 쓰기와 필요한 승인이 모두 허용될 때, 다음 실행에서 아무 격리 없이 내 계정 권한으로 돌아갈 수 있다.

기본 모드에서도 일부 명령은 확인 없이 돈다. 번거로워 허용 목록을 넓히거나 남의 저장소 문서에 숨겨 둔 지시인 프롬프트 인젝션을 읽는 순간, 같은 사용자 계정에 열린 자원까지 영향을 받을 수 있다.

프롬프트 부탁이나 모델의 자기 거절은 말에 그친다. 사고 피해 반경을 줄이려 **4겹 잠금**을 쌓고 단계마다 직접 뚫어 보았다. 원리는 다른 코딩 에이전트에도 공통이지만, 이 글의 설정과 시험은 개인 Mac의 Claude Code 기준이다.

1. **1겹 권한 규칙:** 명령 문자열 앞머리를 검사하는 속도 방지턱.
2. **2겹 `git-guard` 훅:** 셸 실행 직전에 명령 전체를 쪼개 검사하는 두 번째 속도 방지턱.
3. **3겹 Seatbelt 샌드박스:** macOS 내장 커널 격리로 파일과 네트워크 접근을 막는 진짜 자물쇠.
4. **4겹 GitHub 원격 보호:** 최소 권한 토큰과 브랜치 보호 규칙으로 로컬이 다 뚫려도 서버가 최종 거절하는 진짜 자물쇠.

첫 공개판 당시 1~3겹 설정은 관리자 `root`만 고치는 관리 설정 파일 `/Library/Application Support/ClaudeCode/managed-settings.json` 한 곳에 모았다. 일반 설정과 달리 에이전트가 직접 열어서 고칠 수 없고, 권한 확인을 통째로 끄는 권한 우회 모드도 여기서 막았다.

![에이전트 4겹 잠금 구조와 3겹 샌드박스를 비껴가는 두 경로](/assets/img/blog05-four-layer-lock.svg)
*그림 1. 4겹 잠금의 역할과 3겹 커널 샌드박스를 비껴가는 두 경로.*

---

## 1. 1겹 권한 규칙: 앞머리만 보니 옆문으로 뚫린다

Claude Code 권한 규칙은 `Bash(패턴)`처럼 도구 이름과 패턴으로 적고, 자동 허용 `allow`, 실행 전 확인 `ask`, 차단 `deny` 세 단계로 나뉜다.

첫 구멍은 내가 작업 지침 파일 `CLAUDE.md`에 쓴 문장이었다. 다른 폴더를 다룰 때 `git -C <경로>` 형태를 쓰라고 적어 뒀더니, `git -C <경로> push --force`가 `Bash(git push --force*)` 규칙을 그대로 비껴갔다. 규칙은 명령 문자열 앞머리만 보기 때문이다.

자물쇠를 앞문에 달고 손님은 옆문으로 안내한 셈이다. 옵션 순서가 바뀐 `git push -d origin x`와 인자 없는 `git -C . stash drop`도 같은 이유로 통과했다.

그래서 모든 git 차단과 확인 규칙에 `git -C *` 쌍을 붙이고, 지침도 `cd`로 이동한 뒤 기본형 `git`만 쓰게 고쳤다. 자동 허용 규칙도 기본형에만 열어 낯선 형태는 먼저 묻게 했다.

와일드카드 문법 함정도 만났다. 원격 브랜치를 지우는 `git push origin :x`를 막으려 `Bash(git push * :*)`를 넣자, 시작 화면에 별표를 일반 문자로 읽는다는 `reads its '*' literally` 경고가 떴고 아무것도 막지 못했다.

끝이 `:*`로 끝나지 않게 `Bash(git push * :**)`와 `Bash(git push * :* *)`로 바꾸고 `git -C *` 쌍까지 4줄로 넣자 경고가 사라졌다. **관리 설정을 고쳤으면 새 세션의 시작 경고부터 읽고, 실제 명령으로 차단 여부를 직접 확인해야 한다.**

그래도 명령이 `sh -c`나 `/usr/bin/git`처럼 `git` 외의 이름으로 시작하거나, `git -c` 옵션을 끼워 넣거나, `$(...)` 명령 치환 안에 숨기면 1겹 앞머리 규칙으로는 막지 못한다.

---

## 2. 2겹 `git-guard` 훅: 실행 직전 명령 전체를 쪼개 검사한다

1겹이 앞머리만 본다면, `PreToolUse` 훅은 도구가 실행되기 직전에 호출 내용을 외부 스크립트로 보내 먼저 검사하는 장치다. `Bash` 도구에 걸어 두면 스크립트가 종료 코드 `2`를 돌려줄 때 권한 규칙 평가에 앞서 명령 실행이 즉시 취소된다.

약 80줄짜리 `/bin/sh` 훅 `git-guard.sh`는 명령을 `;`, `|`, `&`, 줄바꿈으로 자른 뒤 `git`의 전역 옵션을 건너뛴다. 그다음 강제 push, 원격 삭제, `reset --hard`, `clean`, `branch -D` 같은 파괴 명령을 위치에 상관없이 막는다.

JSON 파싱에 실패하면 원문 전체를 검사해 더 막는 쪽으로 틀린다. 또 사용자가 고칠 수 있는 Homebrew 폴더의 바이너리 바꿔치기를 막으려 시스템 기본 경로의 명령만 쓰고, 관리자 전용 권한으로 설치한다.

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "'/Library/Application Support/ClaudeCode/hooks/git-guard.sh'",
        "timeout": 10,
        "onFailure": "block"
      }]
    }]
  }
}
```

로컬 시험 70건(차단 47건, 통과 23건)을 2026-11-01과 2026-12-16 두 차례 돌려 **70건 모두 통과**했다. `echo "git push --force"` 같은 문자열 속 오탐도 더 막는 쪽을 택해 일부러 남겼다.

빠뜨리지 말아야 할 설정은 **`"onFailure": "block"`**이다. 이 줄이 없으면 훅 파일이 없거나 10초 제한을 넘길 때 훅에서 막지 못하고 다음 권한 검사로 넘어간다. 그래도 스크립트 파일 실행이나 Python 내부 호출은 2겹 훅으로 보지 못한다.

---

## 3. 3겹 Seatbelt 샌드박스: `touch` 한 번으로 들통난 구멍

1겹과 2겹은 명령 문자열을 검사하지만, 3겹인 macOS 내장 Seatbelt 샌드박스는 `Bash`와 하위 프로세스의 파일과 네트워크 시스템 호출 자체를 커널에서 `Operation not permitted`로 막는다.

여기서 제일 아팠던 구멍이 나왔다. `~/Documents`를 샌드박스 읽기 금지 `denyRead`에만 두고 그 폴더에서 세션을 열었더니 `touch`로 **새 파일이 만들어졌다.** Claude Code가 현재 작업 폴더를 자동으로 쓰기 허용에 더하기 때문이다.

눈 가리고 붓 쥐여 준 꼴이다. 다행히 명시적 쓰기 금지 `denyWrite`가 자동 허용보다 우선하므로, **`denyRead` 경로는 전부 `denyWrite`에도 적어야 한다.** 개인 폴더와 `~/.zshrc` 같은 셸 시작 파일까지 묶고, 샌드박스 불가 시 중단과 해제 요청 무시도 켰다.

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "filesystem": {
      "denyRead": ["~/Documents", "~/Desktop", "~/.ssh", "~/.config/gh/hosts.yml"],
      "denyWrite": ["~/Documents", "~/Desktop", "~/.ssh", "~/.config/gh", "~/.zshrc"]
    }
  }
}
```

반대 방향의 실수도 있었다. 5절에서 분리할 에이전트 전용 GitHub CLI `gh` 인증 폴더에 1겹 `Read` 거부를 걸었더니, 이 규칙이 3겹 샌드박스 안 읽기에도 똑같이 적용돼 `git push`가 깨졌다. 결국 그 거부를 빼면서 에이전트는 자기 전용 토큰 파일을 `cat`으로 읽을 수 있게 됐다.

샌드박스 바깥에 남는 빈틈도 셋이다.

1. 내장 웹 도구인 `WebSearch`와 `WebFetch`는 `Bash` 전용 로컬 프록시 밖에서 동작해 도메인 허용 목록을 거치지 않는다.
2. GitHub CLI `gh`는 샌드박스 프록시에서 인증서 검증 오류가 나 샌드박스 제외 목록으로 뺐다. `Bash` 호출이라 훅 대상에는 남고 1겹 권한 규칙도 유지되지만 커널 격리는 벗어난다.
3. macOS 샌드박스 안에서 SSH 방식 `git push`가 실패해 저장소 원격 주소를 HTTPS로 바꿨다.

---

## 4. 저장소 설정 파일의 배신: 2-세션 탈출 막기

훅과 외부 도구 연결 서버인 MCP 서버는 **샌드박스 밖에서 사람 계정 권한으로** 돈다. 반면 에이전트는 작업 중인 저장소 폴더 안에 파일을 쓸 수 있다.

세션 1에서 숨은 지시에 걸린 에이전트가 저장소 안 `.claude/settings.json`에 악성 훅 한 줄을 써 두거나 `.mcp.json`에 MCP 서버를 심고, 파일 쓰기와 필요한 승인이 모두 허용될 때 다음 세션 2에서 Claude Code 본체가 이를 읽어 샌드박스 밖 권한으로 실행할 수 있다. 남이 만든 저장소를 클론해 열 때도 같은 경로가 열린다.

![저장소 설정 파일을 통한 2-세션 탈출과 핵심 차단 위치](/assets/img/blog05-self-mod-block.svg)
*그림 2. 세션 1에서 저장소 설정 파일에 심은 훅이 세션 2에서 샌드박스 밖 권한으로 실행되는 흐름과 두 차단 위치.*

이 탈출을 끊는 **핵심 차단**은 관리 설정의 아래 4개 키로 **세션 2의 실행 자체를 봉쇄**하는 것이다.

```json
{
  "allowManagedHooksOnly": true,
  "allowManagedMcpServersOnly": true,
  "allowedMcpServers": [],
  "enableAllProjectMcpServers": false
}
```

시험 저장소에 `.claude/settings.json` 훅과 `.mcp.json` 서버를 두고 폴더 신뢰와 MCP 승인을 모두 눌렀지만, 이 4개 키를 적용하자 둘 다 실행되지 않았다.

여기에 저장소 `.claude/`와 `.mcp.json` 쓰기를 막는 `Edit` 거부 규칙을 **보조 방어**로 더했다. 다만 이 설정에서 셸 쓰기 성공 여부는 미시험이다.

그래서 세션 1의 편집 차단에 기대지 말고, 세션 2에서 저장소 훅과 MCP 서버를 아예 무시하고 `root` 관리 설정의 훅만 실행하게 해야 한다.

---

## 5. 4겹 GitHub 원격 보호: 로컬이 뚫려도 남는 마지막 선

에이전트는 자기 전용 토큰 파일을 읽을 수 있고 스크립트도 돌릴 수 있으므로, 되돌릴 수 없는 사고의 최종 방어선은 **내 Mac 밖 GitHub 서버**에 둔다.

| 구분 | 분리 방식 |
|---|---|
| 사람 터미널 | 사람 `gh` 인증 파일 `hosts.yml` 읽기 금지, `gh` 폴더와 `git` 전역 설정 쓰기 금지 |
| 에이전트 세션 | 관리 설정 `env`로 전용 `gh-agent`, `git-agent` 경로 주입, 쓰기 거부 |
| 저장소 관리 | 저장소 생성, 삭제, 인증 변경, 브랜치 보호는 사람만 직접 수행 |

샌드박스에서 macOS 키체인을 못 써 에이전트 토큰은 `--insecure-storage`로 소유자만 읽고 쓰는 `600` 권한 파일에 뒀다. 내 모든 권한이 든 키체인을 여는 대신, 권한을 줄인 전용 열쇠 하나만 가두는 선택이다. 모든 셸로 퍼지는 `~/.zshenv` 환경변수도 피했다.

직접 따라 할 때 반드시 챙겨야 할 실전 함정이 둘 있다.

1. **관리 설정 `env`는 물결표 `~`를 풀지 않는다.** `GH_CONFIG_DIR`과 `GIT_CONFIG_GLOBAL`에 `~/.config/...`처럼 적으면 경로가 깨지므로, 반드시 `/Users/<계정>/.config/...`처럼 홈 절대경로로 적어야 한다.
2. **에이전트 git 설정에 `push.default = current`를 넣는다.** Claude Code는 `.git/config`를 기본으로 보호해 `git push -u`와 `git remote add`가 실패한다. 이 설정을 넣어 두면 업스트림 등록 없이 `git push`가 동작하며, 원격 추가와 저장소 생성은 사람이 직접 한다.

토큰은 세분화 개인 액세스 토큰인 fine-grained PAT 하나로 필요한 저장소만 고르고 Contents, Pull requests, Issues 읽기와 쓰기, Metadata 읽기만 준 뒤 30일처럼 짧게 만료시킨다.

기본 브랜치에는 삭제 금지, 강제 push 금지, 관리자 본인 예외까지 0명으로 비우는 우회 목록 비우기 ruleset을 건다. 로컬 1~3겹이 모두 뚫려도 보호 중인 `main`의 삭제와 강제 push는 GitHub 서버가 거절한다. 다만 무료 요금제 비공개 저장소는 `403` 오류가 났고 공개 저장소에만 적용됐다.

---

## 6. 한계와 시작 순서

같은 사용자 계정을 쓰므로 완전한 격리는 어렵고, 사고 피해 반경을 줄이는 구성이다. 관찰은 macOS 26.2와 Claude Code 2.1.309 기준이며 판이 바뀌면 동작이 달라질 수 있고, 이 관리 설정은 Claude Code에만 걸린다.

| 단계 | 먼저 걸 항목 | 막는 핵심 사고 |
|---|---|---|
| 1단계: 원격 안전선 | GitHub `main` 보호 규칙 + 최소 권한 토큰 | 로컬이 뚫려도 `main` 삭제와 강제 push 방지 |
| 2단계: 명령어 검사 | `git -C *` 쌍 규칙 + `git-guard` 훅 | 앞머리 우회와 파괴적 git 명령 차단 |
| 3단계: 커널 격리와 탈출 봉쇄 | `root` 관리 설정 + `denyWrite` 짝 + 저장소 훅 차단 | 개인 폴더 훼손과 2-세션 탈출 봉쇄 |

프롬프트 부탁과 모델의 자기 거절은 말이고, 실제 안전장치는 4겹 잠금이다. 앞 두 겹인 권한 규칙과 훅은 속도 방지턱이고, 진짜로 문을 잠그는 자물쇠는 OS 커널과 GitHub 서버다.

설정을 믿지 말고 `touch` 한 번, 종료 코드 한 번으로 확인하자. 다 뚫렸을 때 남는 게 GitHub 서버 거절 하나뿐이라면, 그 하나부터 잠가 두는 편이 맞다.

전체 설정과 기록은 [midopa-dept/agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)에 있고, `PreToolUse` 훅으로 테스트 파일을 잠근 [이전 글](/posts/ai-coding-pretooluse-hook/)에서 이어진다.

---

<details markdown="1">
<summary><strong>복사해서 쓰는 관리 설정 JSON, sudo 설치, 인증 분리, 누락 점검 명령</strong></summary>

관리 설정 경로는 `/Library/Application Support/ClaudeCode/managed-settings.json`이며, 전체 예시는 [`managed-settings.example.json`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/managed-settings/managed-settings.example.json)에 있다. 아래 블록은 구역별 설명용 발췌다. 설치할 때는 이 조각을 그대로 합치지 말고 전체 설정 사본을 고친다(공개 예시 전체에는 `gh`와 `Edit` 거부 규칙도 들어 있다).

**1. 1겹 권한 규칙 (최상위 관리 권한 키, `permissions` 래퍼, `git -C *` 쌍, 원격 삭제 4줄)**

```json
{
  "allowManagedPermissionRulesOnly": true,
  "permissions": {
    "defaultMode": "default",
    "disableBypassPermissionsMode": "disable",
    "deny": [
      "Bash(git push --force*)",
      "Bash(git push * --force*)",
      "Bash(git -C * push --force*)",
      "Bash(git -C * push * --force*)",
      "Bash(git reset --hard*)",
      "Bash(git -C * reset --hard*)",
      "Bash(git push * :**)",
      "Bash(git -C * push * :**)",
      "Bash(git push * :* *)",
      "Bash(git -C * push * :* *)"
    ]
  }
}
```

- `disableBypassPermissionsMode`의 값은 불리언이 아닌 문자열 `"disable"`이다.
- `allowManagedPermissionRulesOnly: true`는 `permissions` 바깥 최상위 키에 두어 사용자와 프로젝트의 권한 규칙 추가를 막는다. 공개 예시 사본을 설치할 때도 이 키를 최상위로 옮겼는지 확인한다.

**2. 2겹 `PreToolUse` 훅 등록 (`timeout: 10`, `onFailure: "block"` 필수)**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "'/Library/Application Support/ClaudeCode/hooks/git-guard.sh'",
            "timeout": 10,
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

**3. 3겹 Seatbelt `sandbox` 설정 (`excludedCommands`와 `gh` 경로 포함 축약본)**

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "autoAllowBashIfSandboxed": false,
    "excludedCommands": ["gh *"],
    "filesystem": {
      "allowManagedReadPathsOnly": true,
      "denyRead": [
        "~/Documents",
        "~/Desktop",
        "~/Downloads",
        "~/Library",
        "~/.ssh",
        "~/.gnupg",
        "~/.config/gh/hosts.yml"
      ],
      "denyWrite": [
        "~/Documents",
        "~/Desktop",
        "~/Downloads",
        "~/Library",
        "~/.ssh",
        "~/.gnupg",
        "~/.config/gh",
        "~/.config/gh-agent",
        "~/.config/git-agent",
        "~/.zshrc",
        "~/.zprofile",
        "~/.zshenv",
        "~/.gitconfig",
        "~/.claude"
      ],
      "allowWrite": ["/path/to/workspace"]
    },
    "network": {
      "allowManagedDomainsOnly": true,
      "allowedDomains": ["github.com", "api.github.com", "pypi.org", "files.pythonhosted.org"]
    }
  }
}
```

- `allowUnsandboxedCommands: false`로 에이전트가 `dangerouslyDisableSandbox: true`를 넣어도 무시한다.
- `autoAllowBashIfSandboxed: false`로 샌드박스 안에서도 1겹과 2겹 검사를 거치게 한다.
- 네트워크 허용 목록 밖의 `example.com`은 차단됐다.

**4. 저장소 훅과 MCP 차단 4개 키 + 4겹 `env` 블록 (`/Users/YOU`는 실제 계정으로 치환)**

```json
{
  "allowManagedHooksOnly": true,
  "allowManagedMcpServersOnly": true,
  "allowedMcpServers": [],
  "enableAllProjectMcpServers": false,
  "env": {
    "GH_CONFIG_DIR": "/Users/YOU/.config/gh-agent",
    "GIT_CONFIG_GLOBAL": "/Users/YOU/.config/git-agent/gitconfig"
  }
}
```

**5. 적용 전 준비: 사람 터미널 인증과 에이전트 git 설정**

관리 설정을 설치하기 전에 사람 터미널에서 두 전용 폴더를 `mkdir -p`로 먼저 만들고 각각 `chmod 700`을 적용한다.

```bash
mkdir -p ~/.config/gh-agent ~/.config/git-agent && chmod 700 ~/.config/gh-agent ~/.config/git-agent
```

토큰 등록은 아래 명령 하나만 사람이 별도로 실행한다. 토큰을 붙여 넣고 줄바꿈 뒤 `Ctrl-D`로 끝내 셸 기록에 남기지 않으며, 다음 명령을 표준입력에 함께 붙여넣지 않는다.

```bash
GH_CONFIG_DIR=~/.config/gh-agent gh auth login --hostname github.com --git-protocol https --insecure-storage --with-token
```

등록에 성공한 뒤 파일 권한 `600`을 맞추고 상태를 확인한다.

```bash
chmod 600 ~/.config/gh-agent/hosts.yml && ls -l ~/.config/gh-agent/hosts.yml && GH_CONFIG_DIR=~/.config/gh-agent gh auth status
```

에이전트 전용 git 설정 파일 `~/.config/git-agent/gitconfig`에는 아래 내용을 저장한다.

```ini
[include]
	path = ~/.gitconfig
[credential]
	helper =
[credential "https://github.com"]
	helper = !/opt/homebrew/bin/gh auth git-credential
[push]
	default = current
```

**6. 전체 설정 사본 편집, 기존 파일 백업, 검증 통과 뒤 `sudo` 설치 (`jq`)**

공개 저장소를 클론한 폴더에서 전체 설정 예시를 별도 사본(`managed-settings.local.json`)으로 복사한다. 사본에서 `env`의 `/Users/YOU`를 내 홈 절대경로로, `allowWrite`의 작업 경로를 내 작업 폴더로 고치고, `allowManagedPermissionRulesOnly: true`가 `permissions` 바깥 최상위 키에 오도록 수정한다.

```bash
cp managed-settings/managed-settings.example.json managed-settings.local.json
```

이미 관리 설정이나 훅 파일이 설치돼 있다면 소유권과 권한을 보존해 백업하고, 기존 정책에 필요한 항목만 사본에 합친다.

```bash
if [ -f "/Library/Application Support/ClaudeCode/managed-settings.json" ]; then
  sudo cp -p "/Library/Application Support/ClaudeCode/managed-settings.json" "/Library/Application Support/ClaudeCode/managed-settings.json.bak"
fi
if [ -f "/Library/Application Support/ClaudeCode/hooks/git-guard.sh" ]; then
  sudo cp -p "/Library/Application Support/ClaudeCode/hooks/git-guard.sh" "/Library/Application Support/ClaudeCode/hooks/git-guard.sh.bak"
fi
```

JSON 문법과 최상위 `allowManagedPermissionRulesOnly` 검증, 자리표시자(`/Users/YOU`) 잔존 검사, 디렉터리 생성, 훅 설치, 관리 설정 설치를 모두 `&&`로 연결한다. 앞 검증이 하나라도 실패하면 설치는 실행되지 않는다.

```bash
jq -se 'length == 1 and (.[0] | type == "object" and .allowManagedPermissionRulesOnly == true and ((.permissions // {}) | has("allowManagedPermissionRulesOnly") | not) and (tostring | contains("/Users/YOU") | not))' managed-settings.local.json > /dev/null \
  && sudo mkdir -p "/Library/Application Support/ClaudeCode/hooks" \
  && sudo install -m 0755 -o root -g wheel hooks/git-guard.sh "/Library/Application Support/ClaudeCode/hooks/git-guard.sh" \
  && sudo install -m 0644 -o root -g wheel managed-settings.local.json "/Library/Application Support/ClaudeCode/managed-settings.json"
```

설치 뒤 `denyRead`에만 있고 `denyWrite`에 빠진 경로를 점검한다. 출력된 경로의 상위 폴더가 `denyWrite`에 들어 있으면 괜찮다.

```bash
jq -r '.sandbox.filesystem as $f | $f.denyRead[] | select(. as $p | ($f.denyWrite | index($p)) == null)' "/Library/Application Support/ClaudeCode/managed-settings.json"
```

새 세션을 열면 시작 경고를 읽는다. `reads its '*' literally` 경고가 뜬 규칙은 아무것도 막지 못한다. 반면 세션 작업 폴더 이동(`/cd`)을 막으려 `deny`에 넣은 `"Cd"` 규칙은 `Deny rule Cd matches no tool` 거짓 경보가 떴지만 실제 `/cd` 차단은 작동했다. 경고 여부와 관계없이 실제 명령으로 확인해야 한다.

</details>

<details markdown="1">
<summary><strong>git-guard 훅 핵심 정규식, 차단 대상 주요 목록, 70건 시험 대표 결과</strong></summary>

[`hooks/git-guard.sh`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/hooks/git-guard.sh)는 개발 도구가 있을 때 시스템 `python3`을 먼저 시도하고 다음으로 `plutil`을 써서 `tool_input.command`를 추출하며, 둘 다 실패하면 JSON 원문 전체를 검사한다. 의존 바이너리는 `/bin/sh`, `/bin/cat`, `/usr/bin/grep`, `/usr/bin/tr`, `/usr/bin/python3`, `/usr/bin/plutil`뿐이며 스크립트 앞부분(셔뱅 다음)에서 `PATH=/usr/bin:/bin`으로 고정하고 `root:wheel 755` 권한으로 설치한다.

**핵심 POSIX 정규식**

```sh
S='[[:space:]]'
GOPT="(-[Cc]$S*(\"[^\"]*\"|'[^']*'|[^[:space:]]+)|--[[:alnum:]-]+(=[^[:space:]]*)?|-[[:alpha:]])"
GIT="(^|[^[:alnum:]_.-])git($S+$GOPT)*$S+"
ARGS="($S+[^[:space:]]+)*"
END="($S|\$|[\"'\`)])"

check "push 강제(-f, 묶음 짧은 옵션 포함)" "${GIT}push${ARGS}$S+[\"']?-[[:alnum:]]*f[[:alnum:]]*${END}"
check "reset --hard"                     "${GIT}reset${ARGS}$S+[\"']?--hard${END}"
```

`git` 앞이 글자가 아니면 된다는 조건(`[^[:alnum:]_.-]`) 덕에 `/usr/bin/git`, `sh -c 'git …'`, `$(git …)`, 백틱 안의 git이 모두 걸린다. `--dry-run`이 붙어 있어도 막는다.

**차단 대상 git 옵션 주요 목록**

- push 강제: `--force`, `--force-with-lease`, `-f`, `-uf` 같은 묶음 짧은 옵션, 강제 refspec(`+<ref>`)
- 원격 파괴: `--mirror`, `--prune`, `--delete`, `-d`, 공백 뒤 `:<ref>`
- 작업 트리 및 이력 파괴: `reset --hard`, `clean`, `branch -D`, `tag -d`, `stash drop`, `stash clear`, `worktree remove`, `worktree prune`, `checkout --`, `checkout .`, `restore .`

실제 세션에서도 예시 명령을 시험하던 반복문에 `:<ref>` 형태가 들어 있자 훅이 표준 오류로 원격 삭제 refspec 차단 사유를 출력하고 종료 코드 `2`로 실행을 막았다.

**로컬 시험 실행 명령과 대표 10건 결과 (전체 70건: 차단 47건, 통과 23건)**

공개 저장소를 클론한 폴더에서 아래 명령으로 실행한다. 두 번째 줄은 시스템에 설치된 훅 본체를 직접 검사한다.

```bash
/bin/sh hooks/git-guard.test.sh
/bin/sh hooks/git-guard.test.sh "/Library/Application Support/ClaudeCode/hooks/git-guard.sh"
```

| 명령 | 기대 | 비고 |
|---|---:|---|
| `git -C "/path with space" push --force` | 차단 | `-C` 따옴표 경로 |
| `git -c core.hooksPath=/tmp push -f` | 차단 | 권한 규칙은 못 막는 형태 |
| `/usr/bin/git push --force` | 차단 | 절대 경로 |
| `echo $(git push --force)` | 차단 | 명령 치환 |
| `git status; git push origin :old` | 차단 | 세미콜론 뒤 조각 |
| `git push -uf origin x` | 차단 | 묶음 짧은 옵션 |
| `git push origin HEAD:refs/heads/ok` | 통과 | 콜론이 공백 뒤가 아님 |
| `git push origin main && rm -f tmp.txt` | 통과 | 다른 조각의 `-f` |
| `git commit -m "push -f fix"` | 통과 | 커밋 메시지 속 단어 |
| `git branch -d merged` | 통과 | 소문자 `-d`는 병합된 브랜치만 |

</details>

<details markdown="1">
<summary><strong>시험 환경, 검증 범위 세부 기록, 공식 참고 자료</strong></summary>

**측정 조건 및 검증 이력**

권한 규칙과 샌드박스 동작은 OS와 Claude Code 판이 바뀌면 달라질 수 있다. 판을 올리면 시작 경고와 `denyRead`/`denyWrite` 누락 점검 명령부터 다시 확인한다.

| 항목 | 값 |
|---|---|
| 시험일 | 2026-11-01 (관리 설정 20단계 시험) |
| OS | macOS 26.2, Apple Silicon |
| Claude Code | 2.1.309 |
| gh / git | 2.103.3 / 2.56.0 (Homebrew) |
| 훅 로컬 시험 재실행 | 2026-12-16, 70건 중 70건 기대대로 (`OK 70, FAIL 0`) |

**세부 검증 단서와 기술 예외**

1. **공개 예시 설정의 세션 시험 범위:** 2026-11-01 관리 설정 20단계는 세션 안에서 검증했지만, 공개 저장소의 첫 예시 설정(`managed-settings.example.json`) 기준 세션 안 차단 결과는 따로 남기지 않았다. 재확인 기록은 훅 로컬 시험 70건과 실제 세션 오탐 차단 관찰이다.
2. **복합 명령 모델 자발 거절:** `cd ... && git push --force` 형태를 1겹 규칙만으로 시험할 때 모델이 스스로 실행을 거절해 권한 규칙 통과 기록으로 치지 않았다. 현재는 2겹 훅이 이 형태를 막는다.
3. **`gh` 샌드박스 제외 사유:** 샌드박스 로컬 프록시를 거치는 `gh`가 `x509: OSStatus -26276` 인증서 검증 오류를 내 `sandbox.excludedCommands`에 `"gh *"`를 넣었다.
4. **`.claude/.cc-writes/`와 `.claude/settings.local.json` 예외:** 저장소 안 `.claude/`는 에이전트의 `Edit` 쓰기를 거부하지만, 샌드박스 밖 Claude Code 본체가 현재 작업 폴더에 만드는 `.claude/.cc-writes/`와 `.claude/settings.local.json`은 표식과 로컬 설정이라 허용했다. 관리 설정에 `allowManagedHooksOnly: true`가 켜져 있으므로 이 파일들이 남아 있어도 훅 실행 경로가 되지 않는다.

**참고 자료**

- 설정과 시험 기록: [midopa-dept/agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)
  - [`docs/FINDINGS.md`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/docs/FINDINGS.md): 단계별 시험 관찰 기록
  - [`hooks/`](https://github.com/midopa-dept/agent-workspace-hardening/tree/main/hooks): `git-guard` 훅, 시험 스크립트, 시험 결과 표
  - [`managed-settings/`](https://github.com/midopa-dept/agent-workspace-hardening/tree/main/managed-settings): 관리 설정 예시와 항목별 설명
  - [`docs/GITHUB-AGENT-AUTH.md`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/docs/GITHUB-AGENT-AUTH.md): 사람과 에이전트 GitHub 인증 분리
- Anthropic, *Claude Code Docs: Settings*, [code.claude.com/docs/en/settings](https://code.claude.com/docs/en/settings)
- Anthropic, *Claude Code Docs: Permissions*, [code.claude.com/docs/en/permissions](https://code.claude.com/docs/en/permissions)
- Anthropic, *Claude Code Docs: Sandboxing*, [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)
- Anthropic, *Claude Code Docs: Hooks Reference*, [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks)
- GitHub Docs, *About rulesets*, [docs.github.com: about rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- GitHub Docs, *Managing your personal access tokens*, [docs.github.com: personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

</details>

---

측정 재현 대조, 반례 제보, 공동 실험 논의는 [GitHub Discussions](https://github.com/midopa-dept/midopa-dept.github.io/discussions)에 열려 있다.
