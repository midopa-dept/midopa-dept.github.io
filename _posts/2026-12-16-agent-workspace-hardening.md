---
title: "AI 에이전트에게 터미널을 쥐여 주며 만든 최소 권한 울타리: 권한 규칙이 뚫린 자리와 4겹 방어"
description: "Claude Code에 셸을 맡기며 권한 규칙, git-guard 훅, Seatbelt 샌드박스, GitHub 원격 설정의 4겹 울타리를 쌓고, 접두 매칭과 cwd 쓰기 허용처럼 실제로 뚫린 자리를 시험으로 기록했다."
date: 2026-12-16 08:30:00 +0900
categories: [AI Agent, Security]
tags: [claude-code, managed-settings, sandbox, seatbelt, pretooluse, git-guard, least-privilege]
---

<details markdown="1">
<summary><strong>English Summary</strong> (key results &amp; reproduction scope)</summary>

**Topic.** A least-privilege setup for letting Claude Code run a shell on a personal Mac, built from four layers (permission rules → `PreToolUse` git-guard hook → Seatbelt sandbox → GitHub ruleset and a minimal-scope token), each tested for where it actually failed.

| Item | Value |
|---|---|
| Test date / environment | 2026-11-01 (20-step managed-settings test); macOS 26.2, Apple Silicon; Claude Code 2.1.309; gh 2.103.3 / git 2.56.0 |
| git-guard hook local test | 70 of 70 as expected (47 blocked, 23 allowed); re-run on 2026-12-16: `OK 70, FAIL 0` |

- **F1, prefix matching:** permission rules match the start of the command string, so `git -C <path>` forms slipped past the force-push deny rules; every git deny/ask now has a `git -C *` twin.
- **F2:** `:*` is a wildcard only at the end of a pattern; the mid-pattern `:*` rule blocked nothing. A rule with a startup warning is effectively no rule.
- **F4, git-guard:** an ~80-line `/bin/sh` hook splits commands on `;` `|` `&` and newlines, skips git global options, and blocks forced pushes, remote deletes, hard resets, `clean`, `branch -D` and more, including `/usr/bin/git`, `sh -c` and `$(…)` forms. False positives are kept on purpose. Without `onFailure: "block"`, a missing or timed-out hook lets the command through.
- **F5:** the session `cwd` is automatically write-allowed in the sandbox, even inside a denyRead folder; rule adopted: every denyRead path also goes into denyWrite.
- **F6:** a `Read(…)` deny also applies to reads inside the sandbox and broke `gh`/git credential reads; that deny was removed, so the agent can read its own token file.
- **Gaps outside the sandbox:** WebSearch/WebFetch ignored `allowedDomains`; `gh` runs outside the sandbox; SSH push fails inside it (remotes switched to HTTPS).
- **F10:** a repo-local `.claude/settings.json` hook or `.mcp.json` server is a supply-chain path; with `allowManagedHooksOnly` and related settings, neither ran even after folder trust and MCP approval.
- **Last line of defense is remote:** a fine-grained PAT (Contents, Pull requests, Issues read/write; Metadata read) plus a default-branch ruleset (no deletion, no force push, empty bypass list).
- **Limits:** not full isolation (same UID); observations are tied to the versions above; in-session block results for the first public config were not recorded.

Settings and test records: [midopa-dept/agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)

</details>

[지난 글](/posts/ai-coding-pretooluse-hook/)은 `PreToolUse` 훅으로 테스트 파일을 잠그는 데서 끝났다. 그리고 마지막 절에 이렇게 적고 넘어갔다. “`Bash` 문자열 검사는 커널 샌드박스가 아니다.”

말은 쉽다. 그럼 커널 쪽 울타리는 무엇이고, 그걸 깔면 끝인가. 이 글은 그 질문의 실전 쪽 답이다. 개인 Mac에서 Claude Code가 셸을 쓰며 일하도록 맡기면서 관리 설정(managed settings)·훅·샌드박스·GitHub 설정을 겹쳐 쌓았고, 단계마다 시험해서 **어디서 뚫렸는지를** 따로 적어 두었다. 설정과 시험 기록은 [midopa-dept/agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)에 공개해 두었다. 여기서는 그중 첫 공개판의 핵심만 추린다.

먼저 측정 조건부터 밝혀 둔다. 이 글의 관찰은 아래 판에서 성립한다. 권한·샌드박스 동작은 판이 바뀌면 달라질 수 있다.

| 항목 | 값 |
|---|---|
| 시험일 | 2026-11-01 (관리 설정 20단계 시험) |
| OS | macOS 26.2, Apple Silicon |
| Claude Code | 2.1.309 |
| gh / git | 2.103.3 / 2.56.0 (Homebrew) |
| 훅 로컬 시험 재실행 | 2026-12-16, 70건 중 70건 기대대로 |

그리고 하나 고백할 것이 있다. 지난 글 4-2절에서는 훅을 **저장소 안의** `.claude/settings.json`에 걸라고 썼다. 이 글의 울타리 안에서는 그 훅이 돌지 않는다. 일부러 돌지 않게 막았다. 이유는 5절에 있다.

---

## 0. 무엇을 막으려 하는가

에이전트는 사람과 **같은 사용자 계정으로** 셸을 실행한다. 지시를 잘못 알아듣기도 하고, 읽은 파일이나 웹 페이지에 심어 둔 지시(prompt injection)를 그대로 따르기도 한다. 악의가 있어서가 아니라, 시키는 대로 하는 물건이라서다. 그래서 목표는 “사고가 안 나게”가 아니라 **사고가 났을 때 닿는 범위를 줄이는 것으로** 잡았다.

| 위험 | 통제 |
|---|---|
| 개인 자료·키 읽기, 다른 볼륨 훼손 | 샌드박스 파일시스템 deny(읽기·쓰기), 권한 규칙 `Read`·`Edit` deny |
| 외부로 자료 반출 | 샌드박스 네트워크 도메인 허용 목록(`Bash` 하위 프로세스) |
| 되돌릴 수 없는 git 작업 | 권한 deny·ask → git-guard 훅 → GitHub 브랜치 보호·토큰 범위 |
| 저장소에 심은 훅·MCP 서버가 다음 세션에서 실행 | 관리 설정의 훅·MCP만 허용, 저장소 안 `.claude/`·`.mcp.json` 쓰기 거부 |
| 사람의 GitHub 인증 사용 | 에이전트 전용 gh·git 설정, 범위를 줄인 토큰 |
| 에이전트가 자기 제한을 푸는 것 | root 소유 관리 설정, 권한 우회 모드 끔, 샌드박스 밖 실행 요청 불가 |

층은 넷이다. 안쪽부터 바깥쪽 순서다.

1. **권한 규칙:** `Bash(git push --force*)` 같은 deny·ask·allow. 명령 문자열을 본다.
2. **`PreToolUse` 훅:** 명령 전체를 정규식으로 본다(git-guard).
3. **샌드박스:** macOS의 Seatbelt로 `Bash`와 그 하위 프로세스의 파일·네트워크 접근을 커널에서 막는다.
4. **원격:** GitHub의 브랜치 보호(ruleset)와 최소 권한 토큰.

1–3층과 에이전트 인증 분리는 `/Library/Application Support/ClaudeCode/managed-settings.json` 한 파일에 들어 있다. 관리 설정은 사용자·프로젝트 설정보다 우선하고, root 소유라 에이전트가 고칠 수 없다. `allowManagedPermissionRulesOnly`로 사용자·프로젝트가 규칙을 더하지 못하게 하고, `disableBypassPermissionsMode`로 권한 우회 모드를 끈다.

---

## 1. 권한 규칙은 명령 문자열의 접두 매칭이다 (F1)

처음 크게 뚫린 자리는 우습게도 내가 쓴 작업 지침이었다.

당시 지침은 에이전트에게 `git -C <경로>` 형태로 git을 부르라고 시켰다. 에이전트는 충실하게 따랐다. 늘 `git -C <경로> push --force …`로 쳤고, 그러자 `Bash(git push --force*)` 같은 deny가 **하나도 걸리지 않았다.** 규칙은 문자열 앞부분이 `git push`로 시작하는지를 보는데, 명령은 `git -C`로 시작했으니까. (지침은 `-C`로 쓰라고 해 놓고 규칙은 기본형만 막았다. 자물쇠를 앞문에 달고 손님은 옆문으로 안내한 셈이다.)

조치는 두 갈래였다.

- 모든 git deny·ask에 `git -C *` 변형을 짝으로 더했다.
- 지침은 “`cd`로 들어간 뒤 기본형 `git …`만 쓴다, `git -c`는 쓰지 않는다”로 바꿨다.

```json
"deny": [
  "Bash(git push --force*)",
  "Bash(git push * --force*)",
  "Bash(git -C * push --force*)",
  "Bash(git -C * push * --force*)",
  "Bash(git reset --hard*)",
  "Bash(git -C * reset --hard*)"
]
```

allow 규칙도 기본형에만 맞게 두었다. 그래서 에이전트가 낯선 형태로 git을 부르면 자동 허용되지 않고 질문이 뜬다. 틀려도 안전한 쪽으로 틀리게 만든 것이다.

옵션 순서도 같은 함정이다(F3). `Bash(git push * -d*)`는 있었지만 옵션이 앞에 오는 `git push -d origin x`는 빠져 있었다. 인자 없는 `git -C . stash drop`도 ask 규칙을 비껴갔다.

그래도 남는 것이 있다. 권한 규칙은 `sh -c '…'`, `git -c k=v …`, `/usr/bin/git …`, `$(…)` 안의 명령을 보지 못한다. Claude Code 권한 문서도 인자를 제한하려는 `Bash` 패턴은 깨지기 쉽다고(fragile) 적는다. 규칙을 아무리 늘려도 결국 문자열 앞머리 싸움이다.

---

## 2. 시작 경고를 읽어라: `:*`는 끝에서만 와일드카드다 (F2)

원격 브랜치 삭제 refspec(`git push origin :x`)을 막으려고 `Bash(git push * :*)`를 넣었다. 세션을 열자 시작 화면에 경고가 떴다.

```text
… reads its `*` literally …
```

패턴 맨 끝의 `:*`만 와일드카드이고, 가운데의 `:*`는 글자 그대로 `:*`라는 뜻이다. 그 규칙은 아무것도 막지 못하고 있었다. 지금은 아래 두 줄로 바꿨고, 훅도 같은 경우를 막는다.

```json
"Bash(git push * :**)",
"Bash(git push * :* *)"
```

교훈은 짧다. **경고가 난 규칙은 없는 규칙이다.** 관리 설정을 바꿨으면 새 세션의 시작 경고부터 읽는다. (그렇다고 경고를 다 믿을 것도 아니다. 같은 시험에서 “Deny rule `Cd` matches no tool” 경고가 떴지만 `/cd`는 실제로 막혔다. 거짓 경보였다.)

---

## 3. 명령 전체를 보는 문지기: git-guard 훅 (F4)

권한 규칙이 앞머리만 본다면, 명령 전체를 보는 층을 하나 더 두면 된다. 지난 글의 `PreToolUse` 훅과 같은 구조다. `Bash` 도구가 실행되기 직전에 Claude Code가 호출 정보를 JSON으로 `stdin`에 넘기고, 훅이 `exit 2`를 돌려주면 명령은 실행되지 않는다.

[`hooks/git-guard.sh`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/hooks/git-guard.sh)는 80줄 남짓한 `/bin/sh` 스크립트다. 하는 일은 셋이다.

1. JSON에서 `tool_input.command`를 꺼낸다. 시스템 `python3` → `plutil` 순으로 시도하고, 둘 다 실패하면 JSON 원문 전체를 검사한다(더 막는 쪽으로 틀린다).
2. 명령을 `;` `|` `&` 줄바꿈으로 잘라 조각으로 나눈다. `&&`·`||`도 여기서 나뉜다.
3. 각 조각에서 `git` 뒤의 전역 옵션(`-C <경로>`, `-c <키=값>`, `--옵션`)을 건너뛰고, 하위 명령과 위험 옵션을 위치에 상관없이 찾는다.

핵심 정규식은 이 부분이다.

```sh
S='[[:space:]]'
GOPT="(-[Cc]$S*(\"[^\"]*\"|'[^']*'|[^[:space:]]+)|--[[:alnum:]-]+(=[^[:space:]]*)?|-[[:alpha:]])"
GIT="(^|[^[:alnum:]_.-])git($S+$GOPT)*$S+"
ARGS="($S+[^[:space:]]+)*"
END="($S|\$|[\"'\`)])"

check "push 강제(-f, 묶음 짧은 옵션 포함)" "${GIT}push${ARGS}$S+[\"']?-[[:alnum:]]*f[[:alnum:]]*${END}"
check "reset --hard"                     "${GIT}reset${ARGS}$S+[\"']?--hard${END}"
```

`git` 앞이 글자가 아니면 된다는 조건(`[^[:alnum:]_.-]`) 덕에 `/usr/bin/git`, `sh -c 'git …'`, `$(git …)`, 백틱 안의 git이 모두 걸린다. `--dry-run`이 붙어 있어도 막는다. 막는 대상은 push 강제(`--force`, `--force-with-lease`, `-uf` 같은 묶음 옵션 포함), `--mirror`, `--prune`, 원격 삭제(`--delete`, `-d`, `:<ref>`), 강제 refspec(`+<ref>`), `reset --hard`, `clean`, `branch -D`, `tag -d`, `stash drop`·`clear`, `worktree remove`·`prune`, `checkout --`, `checkout .`, `restore .`이다.

의존하는 것은 `/bin/sh`, `/usr/bin/grep`, `/usr/bin/tr`, `/usr/bin/python3`, `/usr/bin/plutil`뿐이다. 첫 줄에서 `PATH=/usr/bin:/bin`으로 고정한다. 사용자가 바꿀 수 있는 Homebrew 바이너리를 훅이 부르면, 에이전트가 그 바이너리를 바꿔치기해 문지기를 무력화할 수 있기 때문이다.

### 3-1. 시험: 70건 중 70건

저장소를 받아 아래 한 줄로 돌린다. 설치본을 검사하려면 경로를 인자로 준다.

```bash
/bin/sh hooks/git-guard.test.sh
```

2026-11-01 결과는 **70건 모두 기대대로였다.** 차단 47건, 통과 23건이다. 이 글을 쓰며 2026-12-16에 다시 돌린 결과도 `합계: OK 70, FAIL 0`이었다. 일부를 옮기면 이렇다.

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

### 3-2. 오탐은 일부러 남겼다

문자열 안의 위험 명령도 막는다. `echo "git push --force"`는 차단이다. 덜 막는 쪽보다 더 막는 쪽으로 틀리게 설계했다.

그 대가는 내가 치른다. 공개 저장소를 준비하던 세션에서 치환 스크립트에 시험 문자열이 들어 있다는 이유로 훅이 `Bash` 명령을 막았다. 이 글을 쓰며 예시 명령을 훅에 넣어 보려던 반복문도 그대로 걸렸다.

```text
git-guard: 차단 — 원격 삭제 refspec(공백 뒤 :<ref>) (관리 설정 hook, /Library/Application Support/ClaudeCode/hooks/git-guard.sh)
```

(문지기 시험을 하려다 문지기에게 막혔다. 시험 명령을 파일에 적어 읽게 바꾸고서야 지나갔다.) 귀찮지만, 이 정도 귀찮음이면 받아들일 만하다.

### 3-3. `onFailure: "block"`을 빼먹지 말 것

관리 설정에는 이렇게 건다.

```json
"allowManagedHooksOnly": true,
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
```

`onFailure: "block"`이 없으면 훅 파일이 없거나, 실행되지 않거나, 10초를 넘길 때 **명령이 그냥 통과된다.** 문지기가 자리를 비우면 문이 열리는 구조다. 훅 파일은 `root:wheel 755`로 설치해 에이전트가 고치지 못하게 둔다.

그래도 훅의 한계는 지난 글에서 적은 그대로다. 스크립트 파일을 만들어 실행하거나, Python에서 git을 부르는 경로는 보지 않는다. 문자열을 보는 문지기는 문자열 밖을 모른다.

---

## 4. 커널 쪽 울타리: Seatbelt 샌드박스 (F5·F6·F8)

문자열이 아니라 **실제 시스템 호출을** 막는 층이 샌드박스다. Claude Code는 macOS에서 Seatbelt로 `Bash`와 그 하위 프로세스를 가둔다. 에이전트가 무슨 문자열을 쓰든, 막힌 경로에 쓰려고 하면 커널이 `Operation not permitted`를 돌려준다.

```json
"sandbox": {
  "enabled": true,
  "failIfUnavailable": true,
  "allowUnsandboxedCommands": false,
  "autoAllowBashIfSandboxed": false,
  "filesystem": {
    "allowManagedReadPathsOnly": true,
    "denyRead":  ["~/Documents", "~/Desktop", "~/Downloads", "~/Library", "~/.ssh", "~/.gnupg"],
    "denyWrite": ["~/Documents", "~/Desktop", "~/Downloads", "~/Library", "~/.ssh", "~/.gnupg",
                  "~/.zshrc", "~/.zprofile", "~/.zshenv", "~/.gitconfig", "~/.claude"],
    "allowWrite": ["/path/to/workspace"]
  },
  "network": {
    "allowManagedDomainsOnly": true,
    "allowedDomains": ["github.com", "api.github.com", "pypi.org", "files.pythonhosted.org"]
  }
}
```

(위는 줄인 예시다. 전체는 저장소의 [`managed-settings.example.json`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/managed-settings/managed-settings.example.json)에 있다.)

- `failIfUnavailable`: 샌드박스를 못 쓰면 세션을 시작하지 않는다.
- `allowUnsandboxedCommands: false`: 에이전트가 `dangerouslyDisableSandbox: true`를 넣어도 무시된다. 시험에서 막힌 볼륨에 `touch`를 다시 쳤고, 여전히 실패했다.
- `autoAllowBashIfSandboxed: false`: 샌드박스 안이라는 이유만으로 명령을 자동 허용하지 않는다. 권한 규칙과 훅은 그대로 거친다.
- 셸 시작 파일(`~/.zshrc` 등)의 쓰기 거부: 사람이 다음에 터미널을 열 때 실행되는 파일을 에이전트가 고치지 못하게 한다.
- 네트워크: 허용 목록 밖의 도메인(`example.com`)은 차단됐다.

### 4-1. `cwd`는 자동으로 쓰기 허용이 된다 (F5)

여기서 제일 아팠던 발견이다. `~/Documents`는 denyRead에만 넣어 두었다. 읽지 못하게 했으니 됐다고 생각했다. 그런데 그 폴더를 작업 폴더로 열어 세션을 시작했더니 `touch`가 **성공했다.**

Claude Code는 세션의 `cwd`를 샌드박스 쓰기 허용에 자동으로 더한다. 읽기 금지 폴더라도 거기서 세션을 열면 쓰기는 열린다. (읽지는 못하는데 쓸 수는 있는 폴더. 눈 가리고 붓 쥐여 준 꼴이다.)

조치는 단순하다. denyRead에 넣은 홈 폴더를 전부 denyWrite에도 넣었다. 그 뒤 같은 시험에서 `touch`·`mkdir` 모두 `Operation not permitted`가 나왔다. 명시적 deny가 `cwd` 자동 허용보다 우선한다.

원칙으로 굳혀 두었다. **denyRead 경로는 denyWrite에도 넣는다.** 빠진 것은 아래 한 줄로 찾는다. 나온 경로의 상위 폴더가 denyWrite에 있으면 괜찮다.

```bash
jq -r '.sandbox.filesystem as $f | $f.denyRead[] | select(. as $p | ($f.denyWrite | index($p)) == null)' "/Library/Application Support/ClaudeCode/managed-settings.json"
```

### 4-2. 막을수록 좋은 것도 아니다 (F6)

반대 방향의 실수도 했다. 에이전트용 gh 설정 폴더를 `Read(~/.config/gh-agent/**)`로 막았더니, 같은 세션의 gh와 git credential helper도 그 폴더를 읽지 못해 push가 깨졌다. `Read(…)` 권한 규칙은 `Read` 도구에만 걸리는 게 아니라 샌드박스 안의 읽기에도 적용된다.

그래서 그 deny는 뺐다. 결과적으로 **에이전트는 자기 토큰 파일을 `cat`으로 읽을 수 있다.** 도구가 읽어야 하는 파일을 에이전트만 못 읽게 할 방법은 같은 사용자 계정 안에서는 없다. 이 구멍은 6절의 토큰 범위로 메운다.

### 4-3. 샌드박스 바깥에 남는 것 (F7·F8)

솔직하게 적어야 할 빈틈이 셋 있다.

1. **WebSearch·WebFetch 도구는 `allowedDomains`와 상관없이 동작했다.** 샌드박스 프록시는 `Bash` 하위 프로세스에만 걸린다. 네트워크 제한을 `Bash` 밖까지 기대하면 안 된다.
2. **gh는 샌드박스 밖에서 돈다.** 샌드박스 프록시를 거치는 gh가 인증서 검증에 실패해서(`x509: OSStatus -26276`) `excludedCommands: ["gh *"]`로 뺐다. 권한 규칙은 그대로 걸리지만 파일·네트워크 제한은 받지 않는다. 그래서 `gh repo delete`, `gh auth`, `gh api`의 쓰기 플래그 같은 쓰기 하위 명령을 deny로 막았다. 그 막음은 다시 1절의 접두 매칭 한계를 가진다.
3. **macOS 샌드박스에서는 SSH push가 실패한다.** 원격을 HTTPS로 바꿨다.

---

## 5. 저장소 안의 `.claude/settings.json`은 공급망이다 (F10)

이제 서두의 고백으로 돌아간다.

훅과 MCP 서버는 **샌드박스 밖에서** 실행된다. 한편 에이전트는 작업 폴더 안에 파일을 쓸 수 있다. 둘을 이으면 이렇게 된다. 에이전트가 저장소 안의 `.claude/settings.json`에 훅을 한 줄 써 넣는다. 다음 세션이 그 저장소를 열면, 그 훅은 샌드박스 밖에서 사람 권한으로 돈다. 프롬프트 인젝션 한 번이 다음 세션의 샌드박스 탈출이 되는 경로다. 남이 만든 저장소를 클론해 열 때도 같은 일이 일어날 수 있다.

시험은 이렇게 했다. 시험 폴더에 `.claude/settings.json`(`SessionStart` 훅)과 `.mcp.json`(stdio 서버)을 두고, 폴더 신뢰와 “Use this MCP server”를 **모두 승인했다.** 그래도 둘 다 실행되지 않았다. `/mcp`에는 내장 서버만 보였다. 막은 설정은 이 넷이다.

```json
"allowManagedHooksOnly": true,
"allowManagedMcpServersOnly": true,
"allowedMcpServers": [],
"enableAllProjectMcpServers": false
```

여기에 더해 저장소 안 `.claude/`·`.mcp.json`은 `Edit` deny 규칙으로 쓰기 자체를 막는다. (예외가 하나 있다. 샌드박스 밖의 Claude Code 본체는 `cwd`에 `.claude/.cc-writes/`와 `.claude/settings.local.json`을 만들었다. 실행 경로가 아닌 표식·로컬 설정이라 허용했다.)

그래서 지난 글의 4-2절은 이렇게 고쳐 읽어야 한다. 혼자 쓰는 저장소에서 가볍게 시작할 때는 저장소의 `.claude/settings.json`에 훅을 거는 게 제일 빠르다. 하지만 에이전트가 그 파일을 쓸 수 있는 한, **문지기를 세우는 그 자리가 실행기를 심는 자리이기도 하다.** 울타리를 제대로 치려면 훅은 root 소유 경로에 두고 관리 설정에서 건다. git-guard가 그렇게 설치되어 있다.

---

## 6. 마지막 방어선은 원격에 둔다: 브랜치 보호와 최소 권한 토큰

여기까지 쌓아도, 같은 사용자 권한으로 도는 프로그램을 완전히 가두지는 못한다. 에이전트는 스크립트 파일을 만들어 돌릴 수 있고, 4-2절에서 봤듯 자기 토큰도 읽을 수 있다. 그래서 되돌릴 수 없는 일의 마지막 방어는 **내 Mac 밖에** 둔다.

### 6-1. 사람과 에이전트의 인증을 가른다

| 항목 | 사람 | 에이전트 세션 |
|---|---|---|
| gh 설정 폴더 | `~/.config/gh/` (에이전트 읽기·쓰기 거부) | `~/.config/gh-agent/` (쓰기 거부, 읽기는 가능) |
| git 전역 설정 | `~/.gitconfig` | `~/.config/git-agent/gitconfig` |
| 주입 | 없음 | 관리 설정 `env`의 `GH_CONFIG_DIR`·`GIT_CONFIG_GLOBAL` |
| 저장소 생성·삭제·인증 변경·브랜치 보호 | 사람 | 하지 않음(deny) |

관리 설정의 `env`는 Claude Code 세션에만 들어가고 사람의 터미널에는 없다. (참고로 이 `env`는 `~`를 풀지 않는다. 홈 절대경로로 적어야 한다.)

토큰은 `~/.zshenv`의 `GH_TOKEN`이 아니라 에이전트 전용 폴더의 파일에 둔다. 환경변수에 두면 사람 터미널, 스크립트, 다른 도구까지 모든 zsh가 토큰을 받고 하위 프로세스와 크래시 로그로도 번진다. 샌드박스 안에서는 키체인을 쓸 수 없어 파일 저장(`--insecure-storage`)을 쓰고, 파일 권한은 `600`으로 둔다.

에이전트 git 설정에는 `push.default = current`를 넣는다. `.git/config`는 Claude Code가 기본으로 보호하는 경로라 에이전트가 `git push -u`나 `git remote add`를 할 수 없기 때문이다(F9). 원격 추가와 저장소 생성은 사람이 한다.

### 6-2. 토큰은 최소 권한으로

에이전트용 토큰은 fine-grained PAT 하나다.

- **권한:** Contents·Pull requests·Issues Read and write, Metadata Read. 그 밖(Actions·Workflows·Administration·Secrets 등)은 주지 않는다.
- **저장소:** 필요한 저장소만 고른다.
- **만료:** 짧게(예: 30일). 만료 전에 새로 발급하고 옛 토큰은 폐기한다.

에이전트가 토큰을 `cat`으로 읽어 엉뚱한 데 쓰더라도, 이 토큰으로는 저장소를 지우거나 브랜치 보호를 풀 수 없다. (보호하지 않은 브랜치에 밀어 넣거나 그 브랜치를 지우는 것은 여전히 된다. 그래서 다음 절이 필요하다.)

### 6-3. 기본 브랜치 ruleset

기본 브랜치에 ruleset을 건다.

- 삭제 금지(Restrict deletions)
- force push 금지(Block force pushes)
- 우회 목록(bypass list)은 비운다

권한 규칙·훅·샌드박스가 모두 뚫려도, `main`에 대한 force push와 삭제는 GitHub 서버가 거절한다. 다만 비공개 저장소는 요금제에 따라 ruleset·브랜치 보호를 쓰지 못할 수 있다. 무료 계정에서는 403이 났다. 공개 저장소는 쓸 수 있다. (보호가 제일 필요한 비공개 저장소가 돈을 내야 보호된다는 건, 뭐, 그렇다.)

---

## 7. 한계: 이 울타리가 못 하는 것

과장하지 않기 위해 한계를 그대로 남긴다.

1. **완전 격리가 아니다.** 에이전트는 사람과 같은 UID로 돈다. 권한 규칙과 훅은 “보통 쓰는 형태”를 막는 장치이고, 샌드박스는 정해 둔 경로와 도메인만 막는다. 이 구성이 하는 일은 피해 반경을 줄이는 것이다. 되돌릴 수 없는 일의 최종 방어선은 원격 브랜치 보호와 최소 권한 토큰이다.
2. **판에 묶인 관찰이다.** 위 동작은 macOS 26.2, Claude Code 2.1.309 기준이다. `cwd` 자동 쓰기 허용이나 `:*` 해석 같은 동작은 판이 바뀌면 달라질 수 있다. 판을 올리면 시작 경고와 F5 확인 명령부터 다시 본다.
3. **세션 안 차단 시험은 기록이 비어 있다.** 첫 공개판 설정의 세션 안 차단 결과는 따로 남기지 않았다. 있는 것은 훅 로컬 시험 70/70과, 실제 세션에서 훅이 명령을 막은 관찰(3-2절)이다.
4. **복합 명령에서 권한 규칙만의 동작은 확인하지 못했다.** `cd … && git push --force` 형태를 권한 규칙만으로 시험하려 했는데, 모델이 스스로 실행을 거절했다. (시험 대상이 시험을 거부했다.) 지금은 훅이 이 형태를 막는다. 그리고 그 거절은 시험 결과로 치지 않았다. 모델이 한 번 거절했다고 다음에도 거절한다는 보장은 없다.
5. **도구별 빈틈:** WebFetch·WebSearch는 네트워크 허용 목록 밖이고, gh는 샌드박스 밖이며, 에이전트는 자기 토큰을 읽을 수 있다(4-3, 4-2절).
6. **Claude Code에만 걸린다.** 이 관리 설정은 다른 에이전트 CLI에는 적용되지 않는다. 다른 도구를 쓴다면 그 도구의 격리를 따로 세워야 한다.

---

## 맺으며: 부탁과 자물쇠

정리하면 층이 여섯이다. 프롬프트의 부탁, 모델의 자기 거절, 권한 규칙, 훅, 커널 샌드박스, 원격 설정. 앞의 둘은 **말이다.** 대화가 길어지면 잊히고, 다음 세션에서 같은 판단을 한다는 보장도 없다. 뒤의 넷은 자물쇠다. 그중에서도 문자열을 보는 두 층(규칙·훅)은 속도 방지턱이고, 실제로 문을 잠그는 것은 커널과 원격이다.

시험해 보니 자물쇠도 생각대로 걸리지는 않았다. 앞머리만 보는 규칙(F1), 아무것도 막지 않던 규칙(F2), 읽기 금지 폴더에 열린 쓰기(F5), 문지기를 세우는 자리가 곧 실행기를 심는 자리라는 것(F10). 설정을 믿지 말고 `touch` 한 번, 종료 코드 한 번으로 확인하는 편이 낫다. 그리고 다 뚫렸을 때 무엇이 남는지부터 정해 두자. 남는 것이 GitHub 서버의 거절 하나뿐이라면, 그 하나만큼은 확실히 걸어 두는 게 맞다.

---

## 참고 자료

- 설정·시험 기록: [midopa-dept/agent-workspace-hardening](https://github.com/midopa-dept/agent-workspace-hardening)
  - [`docs/FINDINGS.md`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/docs/FINDINGS.md) — 이 글의 F1–F10
  - [`hooks/`](https://github.com/midopa-dept/agent-workspace-hardening/tree/main/hooks) — git-guard 훅, 시험 스크립트, 시험 결과 표
  - [`managed-settings/`](https://github.com/midopa-dept/agent-workspace-hardening/tree/main/managed-settings) — 관리 설정 예시와 항목별 설명
  - [`docs/GITHUB-AGENT-AUTH.md`](https://github.com/midopa-dept/agent-workspace-hardening/blob/main/docs/GITHUB-AGENT-AUTH.md) — 사람·에이전트 GitHub 인증 분리
- Anthropic, *Claude Code Docs — Settings*, [code.claude.com/docs/en/settings](https://code.claude.com/docs/en/settings)
- Anthropic, *Claude Code Docs — Permissions*, [code.claude.com/docs/en/permissions](https://code.claude.com/docs/en/permissions)
- Anthropic, *Claude Code Docs — Sandboxing*, [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)
- Anthropic, *Claude Code Docs — Hooks Reference*, [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks)
- GitHub Docs, *About rulesets*, [docs.github.com — about rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- GitHub Docs, *Managing your personal access tokens*, [docs.github.com — personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

---

측정 재현 대조, 반례 제보, 공동 실험 논의는 [GitHub Discussions](https://github.com/midopa-dept/midopa-dept.github.io/discussions)에 열려 있다.
