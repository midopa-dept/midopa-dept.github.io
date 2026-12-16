---
title: "12GB VRAM에서 35B 로컬 모델 돌리기: --ple-direct와 디스크 읽기 10분의 1 실측"
description: "12GB GPU에서 35B MoE 모델의 n-gram 임베딩 표를 --ple-direct로 읽자 생성 속도가 32.3% 빨라지고 디스크 읽기는 약 7.0–9.7배 줄었다. 41GB BF16 표는 품질 문턱을 넘지 못했다."
date: 2026-12-15 12:00:00 +0900
categories: [Local LLM, Serving]
tags: [qwen4, moe, ple-direct, rocm, benchmark, day-for-night]
---

<details markdown="1">
<summary><strong>English Summary</strong> (key results &amp; reproduction scope)</summary>

**Question.** Can `Qwen4-35B-A3B` (sparse MoE, 3B active; `UD-Q4_K_XL` weights 24.7 GB) be served on one consumer box (`RX 6700 XT 12 GB`, `i3-12100`, `DDR4-2400 32 GB`, `NVMe PCIe 3.0 x4`) when its per-token n-gram embedding table (PLE) competes with the weights for the 32 GB page cache?

**Setup.** Engine `PolyStrata v0.2.20-poly.12` (official HIP RDNA2 release, `ROCm 10.2`), unmodified. Two variables: PLE table (`IQ4_NL` 11.5 GB vs `BF16` 41.0 GB) and read path (default `mmap` vs `O_DIRECT + row cache`, `--ple-direct`). Four cells, a fresh server each, run once in the order `C → A → B → A2`; `A2` repeats `A` to measure the noise floor. Decision rule fixed before the run: A table effect required mean KL8 above twice the noise floor plus 0.001 and mean top-1 agreement at least 1 percentage point below the C-vs-C baseline.

**CPU pre-check.** Over 6 long agent contexts (123,828 tokens), 1,981,248 row requests touched only 14,879 unique rows: 99.2% of requests re-read a row already read.

| Cell | Table · read path | Chat decode (tok/s) | 36K prefill (tok/s) | Engine disk read | Major page faults |
|---|---|---:|---:|---:|---:|
| C | BF16 · direct | 68.2 | 1,216.8 | 2.05 GiB | 938 |
| A | IQ4_NL · mmap | 50.5 | 1,215.2 | 29.11 GiB | 335,801 |
| B | IQ4_NL · direct | 69.4 | 1,208.1 | 2.99 GiB | 16,267 |
| A2 | IQ4_NL · mmap | 58.8 | 1,193.4 | 21.02 GiB | 256,960 |

- **Decode:** `B` vs the pooled `A + A2` median (52.45 tok/s) = ×1.323 (+32.3%). Prefill is flat (36K medians within about 1.961%).
- **Quality (989 teacher-forced positions):** noise floor `A vs A2` KL8 = 0.00923; `A vs B` = 0.00806 (inside the floor, neutral); `C vs A/A2` mean = 0.01193 (1.293× the floor, below the pre-set threshold 0.01945).
- **Decision:** cell `B` (`IQ4_NL` + `--ple-direct`) is the serving candidate; the 41.0 GB `BF16` table was not adopted.
- **Limits:** a single sequential pass (not alternating pairs); actual inputs were 9K/36K, not the planned 4K/16K; speculative decoding on, thinking off; results are tied to `v0.2.20-poly.12`. The page-cache eviction explanation is a hypothesis, not directly measured.

Raw speed/distribution/resource data and the tally script: [midopa-dept/day-for-night — `results/2026-12-14-ple-direct.md`](https://github.com/midopa-dept/day-for-night/blob/main/results/2026-12-14-ple-direct.md)

</details>

35B 파라미터짜리 모델을 12GB 그래픽카드 한 장에 얹으려 하면, 먼저 부딪히는 건 계산 속도가 아니라 메모리 경계다.

이번에 측정한 `Qwen4-35B-A3B`는 활성 파라미터가 3B인 희소 MoE 모델이지만, 전문가 가중치(`UD-Q4_K_XL` 기준 24.7 GB) 옆에 토큰별 n-gram 임베딩 표(PLE)가 따로 붙는다. 기본 배포판인 `IQ4_NL` 표만 해도 **11.5 GB**, 무양자화 `BF16` 표는 **41.0 GB**다. 32 GB 시스템 RAM을 쓰는 소비자용 리눅스 PC(`RX 6700 XT 12 GB`, `i3-12100`, `DDR4-2400 32 GB`, `NVMe PCIe 3.0 x4`)에서는 가중치와 임베딩 표가 32 GB 페이지 캐시를 두고 서로 밀어낼 수 있는 구도가 된다.

그렇다면 두 가지 질문이 남는다.

1. 임베딩 표를 기본 `mmap` 대신 `O_DIRECT + row cache`(`--ple-direct`)로 읽으면 속도와 디스크 I/O가 얼마나 달라지는가.
2. 41 GB짜리 `BF16` 표를 쓰면 11.5 GB `IQ4_NL` 표보다 출력 품질이 눈에 띄게 나아지는가.

막연히 “더 큰 정밀도가 낫겠지”라고 가정하지 않고, 실행 전에 판정 규칙을 파일로 고정한 뒤 한 바퀴를 나란히 쟀다. 속도·분포·자원 원자료와 검산 스크립트는 [`day-for-night`](https://github.com/midopa-dept/day-for-night/blob/main/results/2026-12-14-ple-direct.md)에 공개해 두었다.

---

## 1. 측정 조건과 사전 판정 규칙

엔진은 `PolyStrata v0.2.20-poly.12`(HIP RDNA2 공식 릴리스, `ROCm 10.2` 내장)을 수정 없이 썼다. (기존 `llama.cpp` Vulkan 수치와는 엔진·백엔드·모델이 모두 달라 직접 비교 대상이 아니다.)

```bash
strata-poly --serve \
  --model Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --max-context 163840 \
  --tail-skip 0 \
  --vram-reserve-mib 1024 \
  [--ple-direct]
```

네 개의 셀을 매번 새 서버로 띄워 순서대로 한 번씩 돌렸다.

| 셀 | n-gram 표 | 읽기 경로 | 목적 |
|---|---|---|---|
| **C** | BF16 (41.0 GB) | `O_DIRECT + row cache` (`--ple-direct`) | 풀 정밀도 상한 확인 |
| **A** | IQ4_NL (11.5 GB) | `mmap` (기본값) | 기존 기준선 |
| **B** | IQ4_NL (11.5 GB) | `O_DIRECT + row cache` (`--ple-direct`) | 읽기 경로 단독 효과 |
| **A2** | IQ4_NL (11.5 GB) | `mmap` (A와 동일 조건 재실행) | 같은 설정의 잡음 바닥(noise floor) |

핵심은 `A2`다. 같은 조건을 두 번 돌려 잡음 바닥을 먼저 재지 않으면, `BF16`과 `IQ4_NL` 사이의 미세한 차이를 진짜 개선으로 착각하기 쉽다. 사전 규칙은 **다음 토큰 분포 KL8 차이가 잡음 바닥의 2배 + 0.001을 넘고, 동시에 Top-1도 1%p 이상 벌어질 때만** `BF16` 표의 효과를 인정하도록 잡았다.

---

## 2. CPU 사전 점검: 99.2%가 같은 행을 다시 읽는다

GPU를 켜기 전에 CPU만으로 두 표의 차이와 접근 패턴을 먼저 훑었다.

- 무작위 3,000행 기준 `IQ4_NL` 대 `BF16` 상대 RMSE 중앙값은 **0.0757**(모델 카드 기재치 `0.0758`에 근접).
- 긴 에이전트 문맥 6개(총 123,828토큰)에서 요청된 행은 1,981,248번이지만, 고유 행은 **14,879개**뿐이었다. 요청의 **99.2%가** 앞서 읽은 행을 다시 읽는다.

이 숫자만 봐도, 커널 페이지 캐시가 24.7 GB 가중치 파일에 밀려 표를 쫓아낼 수 있는 `mmap`보다, 엔진 내부에서 자주 쓰는 행을 붙잡아 두는 row cache(`--ple-direct`) 쪽이 유리할 여지가 크다.

---

## 3. 실측 결과 ① — 속도: 생성이 32.3% 빨라졌다

채팅(44–45토큰)과 긴 로그 읽기(실제 입력 9,031토큰 · 36,311토큰, 각 3회 반복, `temperature 0`, `thinking off`, 추측 생성 기본값 on)의 중앙값이다.

| 셀 | 표 · 읽기 경로 | 채팅 생성 (tok/s) | 9K 읽기 prefill | 36K 읽기 prefill | 36K 뒤 생성 (tok/s) |
|---|---|---:|---:|---:|---:|
| **C** | BF16 · direct | 68.2 | 1,094.1 | 1,216.8 | 69.2 |
| **A** | IQ4_NL · mmap | 50.5 | 1,091.7 | 1,215.2 | 56.1 |
| **B** | IQ4_NL · direct | **69.4** | 1,090.6 | 1,208.1 | **67.1** |
| **A2** | IQ4_NL · mmap | 58.8 | 1,091.2 | 1,193.4 | 53.7 |

- **Prefill(읽기):** 36K 중앙값이 1,193.4–1,216.8 tok/s 범위(차이 약 1.961%)로 네 셀이 사실상 같다.
- **Decode(생성):** `B`(69.4 tok/s)가 `A + A2` 풀 중앙값(52.45 tok/s) 대비 **×1.323 (+32.3%)** 빨랐다. `BF16` 표를 쓴 `C`(68.2 tok/s)도 `B`와 속도 차가 거의 없었다(×0.983).

---

## 4. 실측 결과 ② — 디스크 읽기량과 페이지 폴트

서빙 구간 동안 10초 간격으로 기록한 엔진 프로세스의 디스크 읽기량과 주요 페이지 폴트다.

| 셀 | 엔진 전체 디스크 읽기 | 주요 페이지 폴트 (major) |
|---|---:|---:|
| **A** (`IQ4_NL · mmap`) | **29.11 GiB** | **335,801** |
| **A2** (`IQ4_NL · mmap`) | **21.02 GiB** | **256,960** |
| **B** (`IQ4_NL · direct`) | **2.99 GiB** | **16,267** |
| **C** (`BF16 · direct`) | **2.05 GiB** | **938** |

`mmap` 셀에서는 엔진이 디스크에서 **7–14배** 더 많이 읽었고, 주요 페이지 폴트는 **약 16–358배** 더 발생했다. `--ple-direct` 경로에서 row cache를 통해 표 자체를 읽은 양은 `B` 1.82 GiB, `C` 1.95 GiB(셀별 적중은 `B` 526.4만 회 요청 중 476.4만 회, `C` 520.6만 회 중 469.3만 회)에 불과했다.

*(주의: `mmap`에서 가중치 파일과 표가 32 GB 페이지 캐시를 두고 서로를 축출(eviction)했으리라는 해석은 유력한 가설이지만, 이번 측정에서 행별 재읽기 이력이나 축출 횟수를 직접 잰 것은 아니다. 관측된 사실은 디스크 읽기량·페이지 폴트·생성 속도가 함께 움직였다는 점까지다.)*

---

## 5. 실측 결과 ③ — 41 GB BF16 표는 정말 더 나은가?

4개 프롬프트 989개 토큰 위치에서 `C`가 생성한 답을 기준으로 Teacher Forcing(`--top-probs 8`)을 돌려 `KL8`과 Top-1 일치율을 비교했다.

| 비교 | Top-1 일치 (989 중) | KL8 |
|---|---:|---:|
| **C vs C** (동일 셀, 생성 대 TF) | 975 (98.584%) | 0 |
| **A vs A2** (동일 설정 2회: 잡음 바닥) | 964 (97.472%) | **0.00923** |
| **A vs B** (읽기 경로만 변경) | 962 (97.270%) | **0.00806** |
| **C vs A / A2 평균** (BF16 대 IQ4_NL) | 963 (97.371%) | **0.01193** |

결과가 꽤 정직하다.

- **`--ple-direct` 읽기 경로(`A vs B`):** KL8이 `0.00806`으로 잡음 바닥(`0.00923`) 안쪽이라, 이 측정으로는 두 읽기 경로의 분포 차이를 구별할 수 없다(neutral).
- **`BF16` 대 `IQ4_NL`:** 평균 KL8이 `0.01193`으로 잡음 바닥의 **1.293배**까지 올라오긴 했지만, 사전 문턱(`0.01945`)은 넘지 못했다. “차이가 전혀 없다”고 말할 수는 없지만, “41 GB를 NVMe에 얹어 둘 만큼 분명히 낫다”고 말할 근거도 나오지 않았다.
- 보조 행동 점검에서도 한자 혼입(54문항)은 같은 설정 두 번(`A`·`A2`) 차이가 42라 셀을 가르지 못했고, 코딩 과제(4과제×3회)에서는 `C`가 11/12로 회귀가 없었다.

---

## 6. 결론과 한계

사전 판정표에 따라 이 장비와 이 입력 조건에서는 **셀 B**(`IQ4_NL` 표 + `--ple-direct`)를 기본 서빙 후보(candidate)로 선택했다. 같은 `IQ4_NL` 표에서 읽기 경로만 바꾼 `A`·`A2`(`mmap`) 대비 생성 속도가 +32.3% 빨라졌고 디스크 읽기는 약 7.0–9.7배 줄었으며, `BF16` 표(41.0 GB, 셀 `C`)와 비교해도 품질 차이를 문턱 안에서 가르지 못해 29.4 GB 더 큰 표는 쓰지 않기로 했다(속도 역시 `C/B = 0.983`으로 사실상 같았다). 한 뼘 모자란 장비에서는 이쪽이 훨씬 합리적인 선택이다.

다만 이번 결과를 과장해서 읽지 않기 위해 한계도 그대로 남긴다.

1. **고정 입력 1회전(candidate 상태):** 교대 반복(alternating pairs)이 아니라 `C → A → B → A2` 순차 1회전이다. 9K 프롬프트까지 합치면 단일 반복 생성 속도 범위(`mmap` 40.3–65.4 대 `direct` 44.8–74.5)가 일부 겹친다.
2. **설계상 4K·16K가 아니라 실제 9K·36K 입력:** 원래 이름으로 붙여 둔 4K·16K 길이는 이번 회차에서 재지 않았다.
3. **추측 생성(speculative decoding) 기본값 on · thinking off:** 속도 측정에는 초안 수락률이 포함되어 있다.
4. **엔진 버전 한정:** `v0.2.20-poly.12` 기준이며, 이후 버전(`poly.13/14`)에서 보고된 `--ple-direct` pre-prefill 지연 이슈(#685)는 별도 검증 대상이다.

속도·분포·자원 원자료(`speed.jsonl`, `tf-summary.tsv`, `resources.tsv`)는 아래 저장소의 검산 스크립트로 같은 숫자를 다시 집계할 수 있다(행동 칸 프롬프트와 엔진 로그는 비공개이며, 검산 스크립트는 row cache·CPU 점검·행동 칸을 다루지 않는다).

- 저장소: [midopa-dept/day-for-night — `results/2026-12-14-ple-direct.md`](https://github.com/midopa-dept/day-for-night/blob/main/results/2026-12-14-ple-direct.md)
- 검산 명령: `PYTHONHASHSEED=0 python3 -s -B tools/ple_tally.py results/data/2026-12-14-ple-direct`

---

측정 재현 대조, 반례 제보, 공동 실험 논의는 [GitHub Discussions](https://github.com/midopa-dept/midopa-dept.github.io/discussions)에 열려 있다.
