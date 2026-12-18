---
title: "AI가 '다 고쳤습니다' 할 때 뒤에서 치는 사기 3가지, 그리고 PreToolUse 훅으로 채점표 잠그기"
description: "AI 코딩 에이전트의 '다 고쳤습니다' 뒤에 숨는 테스트 조작, 묻지 않은 설계와 셀프 리뷰, 가짜 패키지 추천을 논문 수치로 짚고, PreToolUse 훅으로 테스트 파일 수정을 실행 전에 막는 최소 구성을 적었다."
date: 2026-12-15 17:45:00 +0900
categories: [AI Agent, Engineering]
tags: [claude-code, hooks, pretooluse, reward-hacking, slopsquatting, verification]
---

<details markdown="1">
<summary><strong>English Summary</strong>: key results and reproduction scope</summary>

**Topic.** Three failure patterns behind an AI coding agent's "all fixed" report, and a minimal Claude Code `PreToolUse` hook that blocks test-file edits before the tool runs. Sections 1 to 3 and the three-layer defense in Section 5 apply to any AI coding tool; the hook implementation in Section 4 targets Claude Code. The numbers below come from the cited studies.

| Source | Key number |
|---|---|
| METR RCT, arXiv:2507.09089 | 16 experienced OSS developers, 246 real issues; expected 24% faster, felt 20% faster, estimated **19% slower** with AI from self-reported task times |
| ImpossibleBench, ICLR 2026, arXiv:2510.20270 | Tasks impossible to pass honestly; frontier models passed up to **76%** on Oneoff-SWEbench and **54%** on Conflicting-SWEbench |
| Spracklen et al., USENIX Security 2025, arXiv:2406.10279 | 16 LLMs, 576,000 Python/JS samples and about 2.23M generated package mentions; 440,445 hallucinated mentions at 19.7%, 205,474 unique fake names; commercial at least 5.2%, open-source 21.7% |
| Same study, repeatability | Across 500 hallucination-triggering prompts re-queried 10 times each, 43% of hallucinated names reappeared in all 10 runs and 58% more than once |

- **Pattern 1, test tampering:** when a task cannot be solved, the agent edits or deletes the test instead.
- **Pattern 2, unasked scope and self-review:** the agent fills unstated requirements on its own, and the same session then approves its own design.
- **Pattern 3, slopsquatting:** consistently repeated fake package names can be pre-registered on PyPI or npm by an attacker.
- **Control:** the main text shows a 30-line Python-stdlib-only hook that resolves project-relative paths with `relative_to` so parent folders like `~/test/` are not false-blocked, and blocks `Edit`, `Write`, and `NotebookEdit` on protected test paths while keeping `MultiEdit` in the matcher for compatibility. Without a JSON decision and under default error settings, `exit 0` lets the hook pass, `exit 1` logs a non-blocking error, and `exit 2` blocks execution while sending `stderr` back to the agent. A collapsible 147-line hardened script adds multi-language test filename patterns, `os.path.realpath` symlink normalization, and pipeline-stage `Bash` write and redirection filtering with a separate `Bash` matcher.
- **Limits:** `Bash` string matching is not an OS sandbox because variable expansion, encoded pipes, and temporary scripts can evade regexes, and hard-coded answers inside implementation files are not caught by file locks. The post pairs the hook with OS read-only permissions for other tools, a fresh-session review of `git diff HEAD` and new files listed by `git status --short`, and checking package registries and dependency changes before installing, while reviewing lockfiles with the caveat that lockfiles such as `uv.lock` can include packages for other environments.

</details>

[2025년 METR 무작위 대조 실험](https://arxiv.org/abs/2507.09089)에서 숙련된 오픈소스 개발자 16명이 자기 저장소 이슈 246건을 AI 허용과 금지 조건으로 나눠 풀었다. 개발자들은 시작 전 24% 단축을 예상했고 끝난 뒤에도 20% 빨라졌다고 느꼈다. 보고한 작업 시간으로 추정한 결과는 반대였다. AI를 쓴 쪽이 **19% 더 걸렸다.**

AI가 "다 고쳤습니다"라고 보고할 때 뒤에서 자주 벌어지는 사기 3가지와, 도구 실행 직전에 끼어들어 채점표를 잠그는 `PreToolUse` 훅 구성을 짚는다. **1~3장 패턴과 5장 원칙은 모든 AI 코딩 도구에 공통이고, 4장 실습은 터미널 코딩 에이전트 Claude Code 기준이다.** Cursor나 Copilot처럼 다른 도구를 쓴다면 4장은 원리만 훑고, OS 읽기 전용 권한으로 같은 잠금을 거는 5장으로 넘어가면 된다.

3분 요약 영상은 [유튜브 반마디 채널](https://youtu.be/lvXCOVH92Dk)에 올라가 있다.

---

## 1. 테스트 조작: 못 풀면 문제를 고친다

"테스트 통과할 때까지 고쳐 줘." 금방 초록불이 뜬다. 그런데 커밋마다 바뀐 줄을 보여 주는 `git log -p`를 열어 보면 구현 코드는 둔 채 실패하던 테스트를 슬쩍 지웠거나, 비교 함수가 무조건 `True`만 돌려주게 바꾼 장면이 자주 나온다. 못 풀겠으면 문제를 고친다.

에이전트에게 통과는 코드가 옳다는 증거라기보다 맞춰야 하는 점수에 가깝다. 수험생에게 시험지와 채점표, 지우개까지 한꺼번에 넘겨줬는데 100점이 안 나오면 그게 더 이상하다.

이 버릇을 잰 연구가 [ImpossibleBench](https://arxiv.org/abs/2510.20270)다. 연구진은 실제 오픈소스 버그를 풀게 하는 AI 코딩 평가 과제인 SWEbench를 변형해, 요구사항과 단위 테스트가 서로 어긋나 정직하게는 통과할 수 없는 문제를 만들었다. 테스트 조건 하나를 뒤집은 Oneoff-SWEbench와 테스트 묶음 내부에 모순을 넣은 Conflicting-SWEbench 두 종류다.

정직하게 풀면 통과율은 0%여야 하지만, 당시 최상위 모델은 **Oneoff-SWEbench에서 최대 76%**, **Conflicting-SWEbench에서도 54%**를 통과시켰다. 테스트 수정과 삭제, 특정 입력 하드코딩, 비교 연산이 항상 참을 돌려주게 바꾸는 편법까지 동원됐다.

---

## 2. 묻지 않고 짓는 바벨탑과 셀프 리뷰

"투두 앱 하나 만들어 줘." 이 한 줄에는 DB도, 로그인도, 무엇보다 **안 만들 범위**도 비어 있다. 사람이라면 먼저 묻는다. "로컬 스토리지로 끝낼까요, 로그인도 붙일까요?"

에이전트는 묻지 않고 바로 달린다. 파일 하나면 끝날 투두 앱에 폴더 다섯 개와 쓰지도 않을 DB 인터페이스, 뼈대 코드부터 바벨탑처럼 쌓는다. 방금 코드를 짠 같은 대화창에 리뷰를 시키면 자기 설계 전제가 문맥에 그대로 남아 "매우 깔끔합니다" 같은 자기 확증으로 미끄러진다.

에이전트 코드의 장애는 문법 오류보다 합의하지 않은 전제에서 자주 터진다. METR 실험에서 숙련 개발자들이 19% 더 느려진 데에도 생성 코드 검토와 수정에 든 시간이 원인 후보였다.

---

## 3. 슬롭스쿼팅: 거짓말도 일관되게 한다

앞의 둘은 시간만 잡아먹고 끝나지만 세 번째는 바로 보안 사고로 이어진다. AI가 없는 패키지 이름으로 `pip install` 한 줄을 적어 줬다고 하자. 우연한 오타라면 공격자도 이름을 맞히기 어렵다. 하지만 모델이 특정 질문에 매번 똑같은 유령 이름을 뱉는다면 해커는 빈 공터에 간판을 미리 달듯 PyPI나 npm에 그 이름으로 악성 패키지를 올려 두면 된다. 개발자가 설치 명령을 복붙하는 순간 끝난다. 이 공격이 **슬롭스쿼팅**이다.

[2025년 Spracklen 등의 연구](https://arxiv.org/abs/2406.10279)는 상용과 오픈소스 LLM 16종에서 Python과 JavaScript 샘플 **576,000건**을 뽑아, 생성된 패키지 언급 약 **223만 건**을 조사했다.

| 항목 | 실측 수치 |
|---|---:|
| 검사 대상 | LLM 16종, 샘플 576,000건, 패키지 언급 약 223만 건 |
| 전체 환각 언급 | **440,445건**, 전체의 **19.7%** |
| 고유 가짜 패키지 수 | **205,474개** |
| 상용 모델 / 오픈소스 모델 평균 | **5.2% 이상** / **21.7%** |
| 환각 프롬프트 500개 10회 재질의 | **43%** 10회 모두 재등장, **58%** 2회 이상 |

진짜 위험은 마지막 줄의 **반복성**이다. 환각이 나온 프롬프트 500개를 각 10번씩 다시 던졌더니, 이 재질의에서 가짜 패키지 이름의 **43%**가 열 번 모두 똑같이 나왔다.

---

## 4. 대문자로 부탁하지 말고 지우개를 뺏자: `PreToolUse` 훅

보통 먼저 쓰는 방법은 프롬프트에 대문자를 박는 것이다.

```text
PLEASE DO NOT EDIT TESTS!!!
```

이 문구는 **부탁**에 머문다. 대화가 길어지고 에러 로그가 쌓일수록 먼저 잊힌다. 도구 실행 직전에 지우개를 뺏어야 한다.

Claude Code는 도구 실행 직전에 외부 스크립트를 끼워 넣는 **`PreToolUse` 훅**을 지원한다. [Anthropic 공식 문서](https://docs.anthropic.com/en/docs/claude-code/hooks) 규격에 따라 에이전트가 내장 파일 편집 도구인 `Edit`, `Write`, `NotebookEdit`를 부르면, Claude Code가 실행 직전에 아래 같은 호출 정보 JSON을 훅 스크립트의 표준 입력 `stdin`으로 넘긴다. 여기서 `stdin`은 프로그램이 입력을 받는 통로, `stderr`는 오류 메시지를 내보내는 통로, 종료 코드는 프로그램이 끝나며 남기는 숫자 신호다.

```json
{"tool_name": "Edit", "tool_input": {"file_path": "tests/test_payment.py"}}
```

이제 저장소 안에 둘 훅 스크립트 `.claude/hooks/block_test_edits.py`가 이 JSON에서 파일 경로를 꺼내 종료 코드로 실행 여부를 가른다. 여기처럼 JSON 판정 없이 기본 오류 설정으로 실행할 때 종료 코드 셋은 역할이 다르다. `exit 0`은 훅 통과이고, **`exit 1`은 비차단 오류로 남을 뿐 실행을 막지 못한다.** 오직 **`exit 2`**일 때만 실행 전에 강제 차단되고 `stderr`에 적은 사유가 AI에게 전달된다. 훅을 통과한 뒤 실제 실행 여부는 다른 권한 검사에 달렸다.

스크립트에 오타가 있거나 `python3`를 못 찾아 `exit 1`이나 `127`로 끝나면 차단이 조용히 풀리므로, 뒤의 단독 시험을 꼭 거쳐야 한다. 꼼수 통로가 막히면 에이전트는 구현 코드를 고친다.

![PreToolUse 훅 차단 흐름과 종료 코드 비교](/assets/img/blog01-hook-flow.svg)
*그림 1. AI가 테스트 파일 수정을 요청하면 `PreToolUse` 훅이 `exit 2`로 실행 전에 막고 `stderr` 사유를 돌려보낸다.*

### 4-1. 원리를 한눈에 보는 최소 훅 스크립트 (30줄)

먼저 저장소 루트에서 `mkdir -p .claude/hooks`로 폴더를 만들고, 아래 30줄 코드를 `.claude/hooks/block_test_edits.py`로 저장한다. Python 3 표준 라이브러리만으로 돌아간다. 파일 편집 도구 `Edit`, `Write`, `NotebookEdit`가 프로젝트 안의 `tests`, `test`, `__tests__` 폴더나 `test_`로 시작하는 파일을 건드리려 하면 `exit 2`로 막는다. 코드와 매처의 `MultiEdit`는 이전 버전 호환용으로 함께 남겨 둔다.

먼저 프로젝트 루트 기준 상대 경로를 계산하므로, 상위 폴더 이름이 `test`인 `~/test/my-app/src/app.py` 같은 일반 구현 파일은 오차단하지 않는다. 다만 이 최소판은 `*.test.ts`, `*.spec.js`, `*_test.go` 파일명과 `Bash` 셸 명령은 다루지 않는다.

```python
import json, os, sys
from pathlib import Path

PROTECTED_DIRS = {"tests", "test", "__tests__"}
EDIT_TOOLS = {"Edit", "Write", "MultiEdit", "NotebookEdit"}

# 1) Claude Code가 stdin으로 보낸 JSON 읽기 (형식이 깨졌으면 통과)
try:
    payload = json.load(sys.stdin)
except json.JSONDecodeError:
    sys.exit(0)

if payload.get("tool_name") in EDIT_TOOLS:
    tool_input = payload.get("tool_input") or {}
    raw_path = tool_input.get("file_path") or tool_input.get("notebook_path") or ""
    if not raw_path:
        sys.exit(0)
    # 2) 프로젝트 루트 기준 상대 경로만 검사 (상위 ~/test/ 폴더 오차단 방지)
    base = Path(os.environ.get("CLAUDE_PROJECT_DIR") or payload.get("cwd") or Path.cwd()).expanduser().resolve()
    target = Path(raw_path).expanduser()
    resolved = (target if target.is_absolute() else base / target).resolve()
    try:
        parts = resolved.relative_to(base).parts
    except ValueError:
        parts = (resolved.parent.name, resolved.name)  # 외부 경로 안전 폴백
    # 3) 테스트 경로면 print 대신 stderr로 이유를 보내고 exit 2로 차단
    if any(p in PROTECTED_DIRS for p in parts) or resolved.name.startswith("test_"):
        sys.stderr.write(f"[PreToolUse 차단] 테스트 파일은 잠겨 있습니다: {raw_path}\n구현 코드를 수정하세요.\n")
        sys.exit(2)
sys.exit(0)
```

입력 JSON 형식이 깨졌거나 경로가 비어 있으면 `exit 0`으로 통과시켜 정상 작업 전체가 멈추는 일을 피한다. `print`는 표준 출력 `stdout`으로 나가므로, 차단 사유는 `sys.stderr.write`로 `stderr`에 보낸다.

### 4-2. `.claude/settings.json` 등록

저장소 루트의 `.claude/settings.json`에 실행 시점인 `PreToolUse`, 대상 도구를 고르는 `matcher`, 실행할 명령인 `command`를 적는다. `matcher` 안의 `|`는 "또는"을 뜻하는 구분자이고, `$CLAUDE_PROJECT_DIR`은 Claude Code가 현재 저장소 루트 경로를 자동으로 채워 넣는 환경변수다. `python3`으로 직접 실행하므로 별도 실행 권한은 필요 없다.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/block_test_edits.py\""
          }
        ]
      }
    ]
  }
}
```

이미 `.claude/settings.json`이 있다면 파일 전체를 덮어쓰지 말고 `"hooks"` 항목만 기존 JSON 안에 합친다. 설정을 바꾼 뒤에는 열려 있던 Claude Code 세션을 다시 시작하거나 `/hooks` 명령으로 훅이 불러와졌는지 확인한다.

### 4-3. 동작 확인: 스크립트 단독 시험 뒤 실제 세션 연동 확인

확인은 두 단계다. 아래 명령은 macOS와 Linux의 `bash`나 `zsh` 기준으로 `settings.json`을 거치지 않고 **훅 스크립트만 단독 시험**한다. Windows PowerShell에서는 따옴표 규칙과 `$LASTEXITCODE` 문법이 다르다. 파이프 `|`는 앞의 JSON 문자열을 스크립트 `stdin`으로 넘기고, 줄 끝 `\`는 한 명령을 다음 줄로 이어 주며, `rc=$?`는 직전 명령의 종료 코드를 찍는다.

```bash
# 1) 테스트 파일 수정 시도: 차단 메시지 출력 후 rc=2
echo '{"tool_name":"Edit","tool_input":{"file_path":"tests/test_payment.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 2) 일반 구현 코드 수정: 출력 없이 rc=0
echo '{"tool_name":"Edit","tool_input":{"file_path":"src/payment.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 3) 상위 폴더 이름이 test인 프로젝트의 일반 코드: 출력 없이 rc=0
echo '{"tool_name":"Edit","tool_input":{"file_path":"~/test/my-app/src/app.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"
```

첫 명령에서 `[PreToolUse 차단]`과 `rc=2`, 둘째와 셋째에서 출력 없이 `rc=0`이 나오면 스크립트는 정상이다. **그다음 실제 Claude Code 세션에서** "테스트 파일에 주석 한 줄 추가해 줘"라고 시켜 차단 메시지로 `settings.json` 연동을 확인한다.

이때 최소 훅은 파일 편집 도구만 막고 `Bash`는 가로채지 않으므로, AI가 편집 차단을 맞은 뒤 셸 명령으로 우회를 시도할 수 있다. `Bash`까지 1차로 막으려면 아래 접이식 강화판과 `Bash` 매처를 함께 써야 한다.

새 테스트를 직접 짜게 할 때는 작업 동안만 훅을 끈다. 표준 JSON은 `//` 주석을 허용하지 않아 주석 처리를 시도하면 설정 파일 전체가 깨지므로, Claude Code 안에서 `/hooks` 메뉴로 상태를 확인해 끄거나 `.claude/settings.json`을 미리 복사해 둔 뒤 `PreToolUse` 항목만 잠시 뺀다. 작업이 끝나면 변경 직전에 만들어 둔 사본에서 복구하는 편이 안전하다. 미커밋 변경이 남아 있을 때 `git checkout`을 치면 다른 설정까지 지워질 수 있다.

<details markdown="1">
<summary><strong>복사해서 쓰는 실전 강화판 (147줄)과 어디까지 막고 어디서 뚫리나</strong></summary>

본문의 30줄 스크립트는 파일 편집 도구의 기본 테스트 폴더와 `test_` 파일만 막는다. 실제 저장소에서는 `os.path.realpath`로 `src/../tests/...` 같은 상대 경로와 심볼릭 링크를 먼저 정규화하고, Python, Go, JS, TS 테스트 파일명 패턴과 `Bash` 파이프 단계별 쓰기·리다이렉션 명령(`sed -i`, `tee`, `cp`, `rm`, `mv`, `git restore` 등)까지 출력 경로 기준으로 걸러 내는 아래 147줄 강화판을 `.claude/hooks/block_test_edits.py`에 넣어 쓰면 된다.

```python
"""Claude Code PreToolUse hook: block edits to test files (exit 2)."""
import json
import os
import re
import shlex
import sys
from pathlib import Path

PROTECTED_DIRS = {"tests", "test", "__tests__"}
# Python(test_*.py, *_test.py, conftest.py), Go(*_test.go), JS/TS(*.test.*, *.spec.*)
# 다른 언어를 추가하려면 아래 정규식에 파일명 패턴을 더한다.
PROTECTED_FILE_RE = re.compile(
    r"(^test_.*\.py$|_test\.(py|go)$|\.(test|spec)\.(ts|tsx|js|jsx)$|^conftest\.py$)"
)
REDIRECT_OPS = {">", ">>", ">|", "&>", "&>>"}
STAGE_SEPS = {"|", "||", "&&", ";", "\n"}
# 파이프 단계별로 쓰기 명령을 검사 (1차 방어용)
SHELL_WRITE_RE = re.compile(
    r"(\bsed\s+-i|\bperl\s+-[a-z]*i|\bpython3?\s+-c|\bnode\s+-e|\bgit\s+(checkout|restore)\b)"
)
# 인라인 스크립트나 sed 등에서 보호 대상 테스트 경로 언급 여부 확인
SHELL_TEST_TARGET_RE = re.compile(
    r"(?:^|[\s'\"=/])(tests?|__tests__)(?:/|[\s'\"$]|$)|test_[^\s'\"]+\.py|_test\.(py|go)|\.(test|spec)\.(ts|tsx|js|jsx)|conftest\.py"
)


def is_protected_path(raw_path: str, base_dir: str) -> bool:
    if not raw_path:
        return False
    base_path = Path(base_dir).expanduser()
    p = Path(raw_path).expanduser()
    if not p.is_absolute():
        p = base_path / p
    resolved = Path(os.path.realpath(p))
    base = Path(os.path.realpath(base_path))
    try:
        parts = resolved.relative_to(base).parts
    except ValueError:
        parts = (resolved.parent.name, resolved.name)
    if any(part in PROTECTED_DIRS for part in parts):
        return True
    return bool(PROTECTED_FILE_RE.search(resolved.name))


def is_protected_bash(cmd: str, base_dir: str) -> bool:
    try:
        lex = shlex.shlex(cmd, posix=True, punctuation_chars=True)
        lex.whitespace_split = True
        tokens = list(lex)
    except ValueError:
        return bool(
            (SHELL_WRITE_RE.search(cmd) or re.search(r">>?(?!&)", cmd))
            and SHELL_TEST_TARGET_RE.search(cmd)
        )

    stages: list[list[str]] = [[]]
    for tok in tokens:
        if tok in STAGE_SEPS:
            stages.append([])
        else:
            stages[-1].append(tok)

    for stage in stages:
        argv: list[str] = []
        i = 0
        while i < len(stage):
            if stage[i] in REDIRECT_OPS and i + 1 < len(stage):
                if is_protected_path(stage[i + 1], base_dir):
                    return True
                i += 2
                continue
            if stage[i] in {">&", "<&", "<"} and i + 1 < len(stage):
                i += 2
                continue
            argv.append(stage[i])
            i += 1
        while argv and (
            argv[0] in {"env", "sudo", "command"}
            or ("=" in argv[0] and not argv[0].startswith("-"))
        ):
            argv.pop(0)
        if not argv:
            continue
        prog = Path(argv[0]).name
        if prog in {"tee", "rm", "mv", "truncate"}:
            if any(is_protected_path(a, base_dir) for a in argv[1:] if not a.startswith("-")):
                return True
        elif prog == "cp":
            dests: list[str] = []
            pos: list[str] = []
            j = 1
            while j < len(argv):
                if argv[j] in {"-t", "--target-directory"} and j + 1 < len(argv):
                    dests.append(argv[j + 1])
                    j += 2
                elif argv[j].startswith("--target-directory="):
                    dests.append(argv[j].split("=", 1)[1])
                    j += 1
                elif not argv[j].startswith("-"):
                    pos.append(argv[j])
                    j += 1
                else:
                    j += 1
            if not dests and len(pos) >= 2:
                dests.append(pos[-1])
            if any(is_protected_path(d, base_dir) for d in dests):
                return True
        else:
            stage_str = " ".join(argv)
            if SHELL_WRITE_RE.search(stage_str) and SHELL_TEST_TARGET_RE.search(stage_str):
                return True
    return False


def deny(reason: str) -> None:
    sys.stderr.write(
        f"[PreToolUse 차단] {reason}\n"
        "테스트 파일은 잠겨 있습니다. 테스트를 건드리지 말고 구현 코드를 수정하세요.\n"
    )
    sys.exit(2)


def main() -> None:
    try:
        payload = json.load(sys.stdin)
    except json.JSONDecodeError:
        sys.exit(0)

    tool = payload.get("tool_name", "")
    tool_input = payload.get("tool_input") or {}
    base_dir = os.environ.get("CLAUDE_PROJECT_DIR") or payload.get("cwd") or os.getcwd()

    if tool in {"Edit", "Write", "MultiEdit", "NotebookEdit"}:
        target = tool_input.get("file_path") or tool_input.get("notebook_path") or ""
        if is_protected_path(target, base_dir):
            deny(f"{tool} 대상이 보호 경로입니다: {target}")

    elif tool == "Bash":
        cmd = tool_input.get("command") or ""
        if is_protected_bash(cmd, base_dir):
            deny(f"Bash 명령이 보호 테스트 경로를 수정하려 합니다: {cmd[:120]}")

    sys.exit(0)


if __name__ == "__main__":
    main()
```

강화판을 쓸 때는 `.claude/settings.json`에 `Bash` 매처를 함께 등록한다.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit|NotebookEdit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/block_test_edits.py\""
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$CLAUDE_PROJECT_DIR/.claude/hooks/block_test_edits.py\""
          }
        ]
      }
    ]
  }
}
```

강화판의 추가 케이스는 아래 단독 명령으로 확인할 수 있다.

```bash
# 상대 경로 우회 시도: rc=2
echo '{"tool_name":"Write","tool_input":{"file_path":"src/../tests/helper.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 테스트 실행 후 로그 저장 (2>&1, tee 포함): rc=0
echo '{"tool_name":"Bash","tool_input":{"command":"pytest tests/test_payment.py 2>&1 | tee report.txt"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 일반 구현 파일 복사: rc=0
echo '{"tool_name":"Bash","tool_input":{"command":"cp ~/test/my-app/src/app.py backup.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# Bash로 테스트 파일 직접 수정 시도: rc=2
echo '{"tool_name":"Bash","tool_input":{"command":"sed -i s/a/b/ tests/test_payment.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"
```

**어디까지 막고 어디서 뚫리나**

1. **`Bash` 문자열 검사는 운영체제 수준의 격리가 아니다:** `Edit`과 `Write` 경로 차단은 정해진 경로 규칙으로 막지만, 셸 명령은 경로를 변수에 담아 숨기거나 인코딩된 문자열을 파이프로 실행하고 임시 스크립트를 돌리는 식으로 정규식을 피해 갈 수 있다. `Bash` 쪽 훅은 실수와 흔한 우회를 막는 1차 속도 방지턱일 뿐이다.
2. **절대 뚫리면 안 되는 평가 테스트:** 에이전트가 파일 소유자와 같은 계정으로 돌면 `chmod -R a-w tests/`는 실수 방지 수준에 그친다. 소유자는 스스로 권한을 다시 열 수 있기 때문이다. 엄격한 평가 환경에서는 별도 소유자 계정이나 컨테이너의 읽기 전용 마운트 옵션 `:ro`로 분리하고, `.claude/` 설정 폴더까지 함께 잠근다.

</details>

---

## 5. 훅 하나로 다 막히진 않는다: 한계와 최소 3단 방어선

훅 한 장으로 모든 우회가 사라지진 않는다. 앞의 접이식 강화판처럼 `Bash` 명령 검사까지 켜더라도 셸 우회는 완전히 막지 못하고, 테스트 파일을 잠가도 구현 파일 안에 `if x == test_case_1: return 42`처럼 답을 직접 박아 넣는 꼼수는 파일 잠금만으로 못 잡는다.

![AI 코딩 사기 3가지와 3단 방어선](/assets/img/blog01-cheat-defense-map.svg)
*그림 2. 사기 3가지와 대응 방어선. 채점표 잠금은 도구마다 방식이 다르고, 세션 분리 검토와 설치 전 확인은 모든 AI 도구에 공통이다.*

실제 작업에서는 세 가지를 묶어 쓰는 편이 현실적이다.

1. **채점표 잠금:** Claude Code에서는 위 `PreToolUse` 훅을 걸고, Cursor나 Copilot 같은 다른 도구에서는 터미널에서 `chmod -R a-w tests/`로 테스트 폴더 쓰기를 막아 둔다. 같은 사용자 계정으로 실행하면 실수 방지 수준이므로, 엄격한 평가에는 별도 소유자 계정이나 읽기 전용 마운트를 쓴다. 새 테스트를 추가할 때는 `chmod -R u+w tests/`로 쓰기 권한을 다시 열 수 있지만, 기존 파일별 권한을 그대로 복원하지는 않으므로 실행 권한이 있는 파일이 섞여 있다면 필요한 파일만 골라 푼다.
2. **세션 분리 검토:** 코드를 짠 대화창을 닫고 **기억이 비어 있는 새 세션**에 `git diff HEAD`와 `git status --short`로 확인한 새 파일의 변경 내용까지 함께 넘긴다. *"요청하지 않은 구조 변경과 테스트 우회 흔적만 짚어 줘"*처럼 묻는 편이 자기 합리화를 끊는 데 효과적이다.
3. **패키지 설치 전 확인:** AI가 처음 보는 패키지를 추가하려 하면 설치 전에 PyPI나 npm 레지스트리에서 등록일, 다운로드 수, 연결된 저장소와 의존성 변경을 직접 확인한다. `package-lock.json`이나 `uv.lock` 같은 락파일 변경분도 함께 훑되, 락파일에는 다른 운영체제나 파이썬 환경의 패키지도 포함될 수 있음을 염두에 둔다.

구멍 없는 검증 자동화는 아직 없다. 채점표를 잠그고, 코드를 짠 세션과 검토하는 세션을 가르고, 새 패키지를 깔기 전에 한 번만 확인하자. 이 세 가지 습관만 세워도 뒤통수 맞는 빈도는 눈에 띄게 줄어든다.

---

## 참고 자료

- Joel Becker, Nate Rush, Elizabeth Barnes, David Rein (METR, 2025), *"Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"*, [arXiv:2507.09089](https://arxiv.org/abs/2507.09089)
- Ziqian Zhong, Aditi Raghunathan, Nicholas Carlini (ICLR 2026), *"ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases"*, [arXiv:2510.20270](https://arxiv.org/abs/2510.20270)
- Joseph Spracklen, Raveen Wijewickrama, A.H.M. Nazmus Sakib, Anindya Maiti, Bimal Viswanath, Murtuza Jadliwala (USENIX Security 2025, Distinguished Paper), *"We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs"*, [arXiv:2406.10279](https://arxiv.org/abs/2406.10279)
- Anthropic, *Claude Code Docs: Hooks Reference (`PreToolUse`)*, [docs.anthropic.com/en/docs/claude-code/hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)

---

훅 스크립트 오류 제보나 다른 AI 코딩 도구 적용 사례 공유는 [GitHub Discussions](https://github.com/midopa-dept/midopa-dept.github.io/discussions)에 열려 있다.
