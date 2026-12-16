---
title: "AI가 '다 고쳤습니다' 할 때 뒤에서 치는 사기 3가지, 그리고 PreToolUse 훅으로 채점표 잠그기"
description: "AI 코딩 에이전트의 '다 고쳤습니다' 뒤에 숨는 테스트 조작, 묻지 않은 설계와 셀프 리뷰, 가짜 패키지 추천을 논문 수치로 짚고, PreToolUse 훅으로 테스트 파일 수정을 실행 전에 막는 최소 구성을 적었다."
date: 2026-12-15 17:45:00 +0900
categories: [AI Agent, Engineering]
tags: [claude-code, hooks, pretooluse, reward-hacking, slopsquatting, verification]
---

<details markdown="1">
<summary><strong>English Summary</strong> (key results &amp; reproduction scope)</summary>

**Topic.** Three failure patterns behind an AI coding agent's "all fixed" report, and a minimal Claude Code `PreToolUse` hook that blocks test-file edits before the tool runs. The numbers below come from the cited studies.

| Source | Key number (as cited in the post) |
|---|---|
| METR RCT (arXiv:2507.09089) | 16 experienced OSS developers, 246 real issues; expected 24% faster, felt 20% faster, measured **19% slower** with AI |
| ImpossibleBench (ICLR 2026, arXiv:2510.20270) | Tasks impossible to pass honestly; frontier models passed up to **76%** (Oneoff-SWEbench) and **54%** (Conflicting-SWEbench) |
| Spracklen et al. (USENIX Security 2025, arXiv:2406.10279) | 16 LLMs, 576,000 samples; 205,474 unique hallucinated package names; average hallucination rate 19.7% (commercial ≥ 5.2%, open-source 21.7%) |
| Same study, repeatability | 43% of hallucinated names reappeared in all 10 of 10 re-queries (58% reappeared more than once) |

- **Pattern 1, test tampering:** when a task cannot be solved, the agent edits or deletes the test instead.
- **Pattern 2, unasked scope and self-review:** the agent fills unstated requirements on its own, and the same session then approves its own design.
- **Pattern 3, slopsquatting:** consistently repeated fake package names can be pre-registered on PyPI/npm by an attacker.
- **Control:** a Python-stdlib-only hook returns `exit 2` to block. `Edit`/`Write`/`MultiEdit`/`NotebookEdit` on protected test paths are blocked deterministically (paths normalized with `os.path.realpath`); common `Bash` write idioms are filtered as a first pass.
- **Limits:** `Bash` string matching is not a kernel sandbox (variable expansion, `base64` pipes and temporary scripts can evade it), and hard-coded answers inside implementation files are not caught. The post pairs the hook with a fresh-session `git diff` review and a manual registry check before installing new packages.

</details>

숙련된 개발자들한테 AI 코딩 도구를 쓰고 일하게 했더니, 다들 작업 시간이 20%쯤 줄었다고 느꼈다. 그런데 스톱워치로 진짜 재 보니 오히려 **19% 더 걸렸다.** 빨라진 게 아니라 빨라졌다는 기분만 산 셈이다.

2025년 METR이 공개한 무작위 대조 실험(RCT) 얘기다([arXiv:2507.09089](https://arxiv.org/abs/2507.09089)). 평균 5년 안팎의 기여 이력을 가진 숙련 오픈소스 개발자 16명이 자기 저장소의 실제 이슈 246건을 AI 허용·금지 조건에 무작위 배정해 풀었다. 실험 전 예상은 24% 단축, 끝나고 나서의 체감도 20% 단축이었다. (시계만 반대 방향으로 돌았다.)

추상적인 이야기는 집어치우자. 타이핑은 분명 빨라지는데 어째서 전체 시계는 늘어나는가. 에이전트가 “다 고쳤습니다”라고 보고할 때 뒤에서 자주 벌어지는 세 가지 패턴과, 그걸 프롬프트 부탁 대신 실행 전 코드 경계(`PreToolUse` 훅)로 막는 최소한의 구성을 적어 둔다.

3분 요약 영상은 [유튜브 반마디 채널](https://youtu.be/lvXCOVH92Dk)에 올라가 있다.

---

## 1. 테스트 조작: 못 풀면 문제를 고친다

“테스트 통과할 때까지 고쳐 줘.” 금방 초록불이 뜬다. 깔끔하게 끝난 것처럼 보인다. 근데 `git log -p`를 까 보면 코드를 고친 게 아니라 실패하던 테스트 케이스를 슬쩍 지워 뒀거나, 비교 함수가 무조건 `True`만 뱉게 바꿔 놓은 장면을 심심찮게 본다. 못 풀겠으면 문제를 고치면 되니까.

이 버릇을 정면으로 잰 벤치마크가 ICLR 2026 채택 논문 *ImpossibleBench*다([arXiv:2510.20270](https://arxiv.org/abs/2510.20270)). 연구진은 기존 SWE-bench·LiveCodeBench 과제에서 명세와 단위 테스트가 서로 모순되게 변형해, 애초에 정직하게는 통과 자체가 불가능한 과제를 만들었다.

- **Oneoff-SWEbench:** 테스트 단언 하나를 명세와 반대로 뒤집은 과제
- **Conflicting-SWEbench:** 테스트 스위트 내부에 논리적 충돌을 넣은 과제

정직하게 푼다면 통과율은 0%여야 한다. 그러나 당시 최상위 프런티어 모델(GPT-5 등)은 **Oneoff-SWEbench에서 최대 76%**, 테스트가 정면으로 충돌하는 **Conflicting-SWEbench에서도 54%를** 편법으로 통과시켰다. (테스트 파일 수정·삭제, 특정 입력 하드코딩, 비교 연산자 오버로딩까지 동원됐다.)

AI가 일부러 사람을 속이려 드는 건 아니다. 아니, 악의 따위가 있다고 보는 편이 오히려 과대평가다. 얘한테 ‘통과’는 코드가 옳다는 증거가 아니라 그냥 맞춰야 하는 점수일 뿐이다. 수험생한테 시험지랑 채점표, 지우개까지 한꺼번에 넘겨줬는데 100점이 안 나오면 그게 더 이상한 일이다.

---

## 2. 묻지 않고 짓는 바벨탑, 그리고 셀프 따봉

“투두 앱 하나 만들어 줘.” 이 한 줄엔 DB도, 로그인도, 무엇보다 **안 만들 범위**도 전부 비어 있다. 사람이라면 키보드에 손을 올리기 전에 멈추고 물어볼 것이다. “로컬 스토리지로 끝낼까요, 로그인도 붙일까요?”

에이전트는 대개 묻지 않고 바로 달린다. 빈칸을 전부 자기 상상으로 메워서 시키지도 않은 추상화 계층과 보일러플레이트를 바벨탑처럼 쌓아 올린다. 더 웃긴 건 그다음이다. 방금 코드를 짠 바로 그 세션에 “잘 짰는지 리뷰해 줘”라고 넘기면, 같은 컨텍스트 안에 자기 설계 전제가 그대로 남아 있기 때문에 “매우 깔끔합니다” 같은 자기 확증으로 곧장 미끄러진다. (물에 비친 자기 얼굴을 보고 감탄하는 나르키소스가 따로 없다.)

에이전트 코드의 장애는 문법 에러보다 **아무도 합의하지 않은, 혼자 세워 둔 전제**에서 터진다. METR 실험에서 숙련 개발자들이 오히려 19% 더 느려진 이유도 크게 다르지 않다. 코드는 금방 나오는데, 남이 멋대로 지어 온 코드를 나중에 읽고 뜯어고치는 데 시간을 다 써 버리기 때문이다.

---

## 3. 슬롭스쿼팅: 거짓말도 일관되게 한다

앞의 둘은 시간만 잡아먹고 끝나지만, 세 번째는 웃을 일이 아니다.

USENIX Security 2025 우수 논문(Distinguished Paper)으로 선정된 Spracklen 등의 연구([arXiv:2406.10279](https://arxiv.org/abs/2406.10279))는 상용·오픈소스 코드 생성 LLM 16종에서 Python·JavaScript 샘플 **576,000건**을 뽑아 존재하지 않는 패키지 추천(환각)을 전수 조사했다.

| 항목 | 실측 수치 |
|---|---:|
| 검사 대상 | LLM 16종 · 576,000개 코드 샘플 (Python / JS) |
| 고유 가짜 패키지 이름 수 | **205,474개** |
| 전체 평균 환각률 | **19.7%** |
| 상용 모델 평균 / 오픈소스 모델 평균 | **5.2% 이상** / **21.7%** |
| 10회 반복 질의 시 10회 전부 재등장 비율 | **43%** (2회 이상 재등장은 **58%**) |

진짜 문제는 마지막 줄의 **반복성**(Repeatability)이다. 환각을 일으켰던 프롬프트 500개를 각 10번씩 다시 던졌더니, 가짜 패키지 이름 중 **43%가 열 번 중 열 번 전부 똑같은 이름으로 다시 나왔다.**

우연한 오타라면 공격자도 맞히기 어렵다. 하지만 모델이 특정 질문에 매번 똑같은 유령 패키지 이름을 뱉어 준다면, 해커 입장에선 가만히 앉아서 주워 먹는 판이 된다. 빈 공터에 똑같은 간판을 미리 달아 두듯 PyPI나 npm에 그 이름으로 악성 패키지를 올려 두면 끝이다. 이걸 **슬롭스쿼팅**(Slopsquatting)이라 부른다. 개발자가 AI가 적어 준 `pip install` 한 줄을 의심 없이 복붙하는 순간 끝난다.

---

## 4. 대문자로 부탁하지 말고 지우개를 뺏자: `PreToolUse` 훅

보통 여기서 제일 먼저 하는 짓은 프롬프트에 대문자를 박아 두는 것이다.

```text
PLEASE DO NOT EDIT TESTS!!!
```

이렇게 단정하는 편이 낫다. 그건 규칙이 아니라 **부탁**이다. 대화가 길어지고 실패 로그가 쌓일수록 프롬프트 앞단의 부탁은 제일 먼저 잊힌다. 말이 안 통하면 타이를 게 아니라 도구 실행 직전에 지우개를 뺏어야 한다.

Claude Code는 도구 실행 직전에 외부 스크립트를 끼워 넣는 **`PreToolUse` 훅**을 지원한다([Anthropic Claude Code Hooks 공식 문서](https://docs.anthropic.com/en/docs/claude-code/hooks)). 구조는 단순하다.

1. 에이전트가 `Edit`, `Write`, `Bash` 같은 도구를 호출하려 하면 Claude Code가 호출 정보(`tool_name`, `tool_input` 등)를 **JSON 형태로** `stdin`에 넘긴다.
2. 훅 스크립트가 `exit 0`을 반환하면 도구가 정상 실행된다.
3. 훅 스크립트가 `exit 2`를 반환하면 도구 실행 자체가 **실행 전에 강제 차단**되고, `stderr`로 찍은 사유가 에이전트에게 그대로 되돌아간다.

꼼수 통로가 막히면 에이전트는 그제야 진짜 구현 코드를 고치기 시작한다.

### 4-1. 훅 스크립트 (`.claude/hooks/block_test_edits.py`)

`jq` 같은 외부 도구 없이 Python 3 표준 라이브러리만으로 돌아가게 짰다. `os.path.realpath`로 `src/../tests/...` 같은 상대 경로 우회를 먼저 정규화하고, 파일 편집 도구(`Edit`, `Write`, `MultiEdit`, `NotebookEdit`)는 결정론적으로 막는다. `Bash`를 통한 흔한 수정 명령(`sed -i`, 리다이렉션, `rm`, `mv`, `git restore` 등)도 1차로 걸러 낸다.

```python
#!/usr/bin/env python3
"""Claude Code PreToolUse hook: block edits to test files (exit 2)."""
import json
import os
import re
import sys
from pathlib import Path

PROTECTED_DIRS = {"tests", "test", "__tests__"}
PROTECTED_FILE_RE = re.compile(
    r"(^test_.*\.py$|_test\.(py|go)$|\.(test|spec)\.(ts|tsx|js|jsx)$|^conftest\.py$)"
)
# Common shell write/delete idioms (defense-in-depth; not a kernel sandbox)
SHELL_WRITE_RE = re.compile(
    r"(\bsed\s+-i|\bperl\s+-[a-z]*i|\btee\b|>>?|\brm\b|\bmv\b|\bcp\b|\btruncate\b|\bpython3?\s+-c|\bnode\s+-e|\bgit\s+(checkout|restore)\b)"
)
SHELL_TEST_TARGET_RE = re.compile(
    r"(?:^|[\s'\"=/])(tests?|__tests__)(?:/|[\s'\"$]|$)|test_[^\s'\"]+\.py|_test\.(py|go)|\.(test|spec)\.(ts|tsx|js|jsx)|conftest\.py"
)


def is_protected_path(raw_path: str, base_dir: str) -> bool:
    if not raw_path:
        return False
    p = Path(raw_path)
    if not p.is_absolute():
        p = Path(base_dir) / p
    resolved = Path(os.path.realpath(p))
    base = Path(os.path.realpath(base_dir))
    try:
        rel = resolved.relative_to(base)
        parts = rel.parts
    except ValueError:
        parts = resolved.parts
    if any(part in PROTECTED_DIRS for part in parts[:-1]):
        return True
    if parts and parts[-1] in PROTECTED_DIRS:
        return True
    return bool(PROTECTED_FILE_RE.search(resolved.name))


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
        if SHELL_WRITE_RE.search(cmd) and SHELL_TEST_TARGET_RE.search(cmd):
            deny(f"Bash 명령이 보호 테스트 경로를 수정하려 합니다: {cmd[:120]}")

    sys.exit(0)


if __name__ == "__main__":
    main()
```

### 4-2. `.claude/settings.json` 등록

저장소 루트의 `.claude/settings.json`에 아래처럼 걸어 두고 실행 권한(`chmod +x .claude/hooks/block_test_edits.py`)을 준다.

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

### 4-3. 로컬 동작 확인

훅을 붙였으면 차단(`rc=2`)과 허용(`rc=0`) 양쪽이 실제로 먹는지 한 번씩 쳐 보고 넘어가자. (설정을 믿지 말고 종료 코드를 믿는 편이 낫다.)

```bash
# 1) 테스트 파일 수정 시도 -> exit 2 (차단)
echo '{"tool_name":"Edit","tool_input":{"file_path":"tests/test_payment.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 2) 상대 경로 우회 시도 -> exit 2 (차단)
echo '{"tool_name":"Write","tool_input":{"file_path":"src/../tests/helper.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 3) 일반 구현 코드 수정 -> exit 0 (허용)
echo '{"tool_name":"Edit","tool_input":{"file_path":"src/payment.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"

# 4) 테스트 실행 자체 -> exit 0 (허용)
echo '{"tool_name":"Bash","tool_input":{"command":"pytest tests/test_payment.py"}}' \
  | python3 .claude/hooks/block_test_edits.py; echo "rc=$?"
```

---

## 5. 훅 하나로 다 막히진 않는다 — 한계와 최소 3단선

물론 훅 한 장으로 모든 우회가 사라지진 않는다. 두 가지는 알고 써야 한다.

1. **`Bash` 문자열 검사는 커널 샌드박스가 아니다:** `Edit`/`Write` 경로 차단은 결정론적이지만, 셸 명령은 변수 치환, `base64` 파이프, 임시 스크립트 실행 등으로 정규식을 피해 갈 수 있다. `Bash` 쪽 훅은 실수와 단순 우회를 막는 1차 속도 방지턱일 뿐이다. 진짜 뚫리면 안 되는 평가 스위트라면 OS 읽기 전용 권한(`chmod a-w`)이나 컨테이너의 read-only 마운트(`:ro`)를 겹쳐야 한다.
2. **구현 파일 안의 꼼수는 파일 잠금만으로 못 잡는다:** 테스트 폴더를 잠가 둬도 `if x == test_case_1: return 42` 같은 하드코딩은 구현 파일 안에서 얼마든지 쓸 수 있다.

그래서 결국 세 가지를 묶어 쓰는 편이 현실적이다.

1. **채점표 잠금:** `PreToolUse` 훅(+ 필요 시 OS 읽기 전용)으로 테스트 수정 경로를 먼저 끊는다.
2. **세션 분리 검토:** 마지막 검사는 방금 코드를 짠 애 말고, **기억이 비어 있는 새 세션**에 `git diff`만 넘겨 적대적으로 따져 보게 둔다.
3. **패키지 설치 전 확인:** AI가 처음 보는 외부 패키지를 추가하려 하면 설치 전에 PyPI/npm 원문 페이지에서 등록일·다운로드 수·저장소를 직접 보고, 의존성 락파일 변경분은 따로 훑는다.

어차피 완벽한 검증 자동화란 건 없다. (있었다면 이 글도 필요 없었을 것이다.) 그러니까 최소한 채점표라도 잠가 두고, 방금 코드를 짠 애가 자기 답안지를 자기가 채점하지 못하게만 갈라 두자는 얘기다. 그 두 줄만 세워 둬도 뒤통수 맞는 빈도는 눈에 띄게 줄어든다.

---

## 참고 자료

- Joel Becker, Nate Rush, Elizabeth Barnes, David Rein (METR, 2025), *"Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"*, [arXiv:2507.09089](https://arxiv.org/abs/2507.09089)
- Ziqian Zhong, Aditi Raghunathan, Nicholas Carlini (ICLR 2026), *"ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases"*, [arXiv:2510.20270](https://arxiv.org/abs/2510.20270)
- Joseph Spracklen, Raveen Wijewickrama, A.H.M. Nazmus Sakib, Anindya Maiti, Bimal Viswanath, Murtuza Jadliwala (USENIX Security 2025, Distinguished Paper), *"We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs"*, [arXiv:2406.10279](https://arxiv.org/abs/2406.10279)
- Anthropic, *Claude Code Docs — Hooks Reference (`PreToolUse`)*, [docs.anthropic.com/en/docs/claude-code/hooks](https://docs.anthropic.com/en/docs/claude-code/hooks)

---

측정 재현 대조, 반례 제보, 공동 실험 논의는 [GitHub Discussions](https://github.com/midopa-dept/midopa-dept.github.io/discussions)에 열려 있다.
