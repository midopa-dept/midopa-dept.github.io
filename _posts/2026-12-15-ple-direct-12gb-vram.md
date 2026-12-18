---
title: "12GB 그래픽카드에서 35B 로컬 모델 돌리기: PolyStrata --ple-direct로 생성 32% 올리기"
description: "12GB 그래픽카드와 32GB 메인 램 리눅스 PC에서 전용 추론 엔진 PolyStrata의 --ple-direct 옵션으로 11.5GB 단어 보조표를 직접 읽자 채팅 생성이 32.3% 빨라지고 디스크 읽기량이 7.0~9.7배 줄었다. 41GB 표 비교에서 출력 분포 차이는 판정 문턱을 넘지 못했다."
date: 2026-12-15 12:00:00 +0900
categories: [Local LLM, Serving]
tags: [qwen4, moe, ple-direct, rocm, benchmark, day-for-night]
---

<details markdown="1">
<summary><strong>English Summary</strong> (key results and reproduction scope)</summary>

**Question.** On a consumer Linux box (`RX 6700 XT 12 GB`, `i3-12100`, `DDR4-2400 32 GB`, `NVMe PCIe 3.0 x4`), `Qwen4-35B-A3B` (`UD-Q4_K_XL` weights `24.72 GB`) ships with an `11.52 GB` per-token n-gram embedding table (PLE), totaling `36.24 GB` against `32 GB` of system RAM. Does reading that table directly from SSD with a small row cache (`--ple-direct`, specific to `PolyStrata` and absent from Ollama or standard `llama.cpp`) beat default OS page-cache `mmap`? And does swapping in the full-precision `40.96 GB` `BF16` table (`29.44 GB` larger) visibly improve output quality?

**Setup.** Unmodified `PolyStrata v0.2.20-poly.12` (official HIP RDNA2 release with bundled `ROCm 10.2`). Four fresh-server runs in one sequential pass: `41 GB full-precision direct`, `11.5 GB default mmap run 1`, `11.5 GB direct`, and `11.5 GB default mmap run 2`. Repeating the default setting establishes the same-config noise floor. Before running, a table distribution-difference rule was fixed as requiring both conditions together: mean `KL8` above twice the noise floor plus `0.001` (computed post-run as `0.01945`) and mean Top-1 agreement at least 1 percentage point below the self-comparison baseline (`98.584%`, threshold `97.584%`).

**CPU pre-check.** Across 6 long agent contexts (`123,828` tokens), `1,981,248` table row lookups (`16` per token) touched only `14,879` unique rows: `99.2%` of requests repeated a previously read row.

| Configuration | Chat decode (tok/s) | 36K prefill (tok/s) | Engine disk read | Major page faults |
|---|---:|---:|---:|---:|
| 41 GB full-precision direct | 68.2 | 1,216.8 | 2.05 GiB | 938 |
| 11.5 GB default mmap run 1 | 50.5 | 1,215.2 | 29.11 GiB | 335,801 |
| 11.5 GB direct | 69.4 | 1,208.1 | 2.99 GiB | 16,267 |
| 11.5 GB default mmap run 2 | 58.8 | 1,193.4 | 21.02 GiB | 256,960 |

- **Speed and disk I/O:** Pooling the 6 default-mmap chat runs (`40.3`, `49.7`, `50.5`, `54.4`, `58.8`, `60.1 tok/s`) gives a median of `52.45 tok/s` (midpoint of `50.5` and `54.4`). `11.5 GB direct` (`69.4 tok/s`) ran **32.3% faster** (`×1.323`) and cut total engine disk reads **7.0 to 9.7x** (`21.02~29.11 GiB` down to `2.99 GiB`). Long-prompt prefill stayed within 2% across all runs. Row-cache hit rates were `90.5%` (`11.5 GB direct`) and `90.2%` (`41 GB full-precision`).
- **Quality (989 teacher-forced positions):** Self-comparison of live generation against teacher-forced scoring on the 41 GB setup scored `975/989` (`98.584%`, `KL8 = 0`; the cause of the 14 mismatches was not investigated). Same-setting noise floor `KL8` was `0.00923` (Top-1 `97.472%`, 25 mismatches). Switching only the read path to `--ple-direct` scored `0.00806` (inside the floor, meaning no distribution difference was separated in this run). Comparing `41 GB direct` against `11.5 GB default mmap` runs 1 and 2 (both table and read path differed) averaged `KL8 = 0.01193` (`1.293×` the floor, below `0.01945`) and Top-1 `97.371%` (mean 26 mismatches from 27 and 25, crossing the `-1%p` line but 1 position from the rerun floor). Because both conditions were required, no table distribution difference was established.
- **Decision:** Keep the shipped 11.5 GB table and enable `--ple-direct`. The 41.0 GB table was not adopted.
- **Limits:** Single sequential pass without alternating pairs; actual long inputs were `9,031~9,032` and `36,311~36,312` tokens; speculative decoding on, thinking off; specific to `v0.2.20-poly.12`. Page-cache eviction is a plausible hypothesis, not directly instrumented.

Raw data and tally script: [midopa-dept/day-for-night (`results/2026-12-14-ple-direct.md`)](https://github.com/midopa-dept/day-for-night/blob/main/results/2026-12-14-ple-direct.md)

</details>

12GB 그래픽카드와 32GB 메인 램 PC에서 350억 개짜리 로컬 모델 `Qwen4-35B-A3B`를 돌리면, 답변 속도가 출렁이고 디스크 읽기량이 크게 불어나는 병목이 관측된다. 4비트 본체 **24.7GB**에 더해, 모델 앞쪽 층에서 단어별 맞춤 힌트를 보태는 **11.5GB짜리 단어 보조표**가 따로 붙어 합계 **36.2GB**가 메인 램 32GB를 넘어, 기본 읽기에서 두 파일이 캐시 자리를 두고 경쟁했을 가능성이 있다.

이 글에서 시험한 `--ple-direct`는 Ollama나 일반 `llama.cpp`에는 없는 오픈소스 전용 추론 엔진 `PolyStrata`의 옵션이다. 리눅스 PC와 AMD 12GB 그래픽카드 환경에서 눈대중 판단을 피하려고 실험 전에 판정 공식을 먼저 고정한 뒤 두 가지를 쟀다.

- **속도와 디스크:** 11.5GB 단어 보조표를 SSD에서 직접 읽는 `--ple-direct`를 켜니 채팅 생성이 기본 읽기 6회 중앙값 **52.45**에서 **69.4 tok/s**로 **32.3%** 빨라졌고, 엔진 디스크 읽기량은 **21.02~29.11 GiB**에서 **2.99 GiB**로 **7.0~9.7배** 줄었다.
- **더 큰 표의 차이:** 11.5GB 기본 표보다 **29.4GB** 더 큰 **41GB 원본급 표**로 바꿔도 출력 확률 차이는 사전 공식으로 정한 문턱을 넘지 못했다.
- **결론:** 이번 12GB 그래픽카드와 32GB 메인 램 PC에서는 기본 11.5GB 표에 `--ple-direct`만 켜는 편이 가장 알맞다.

---

## 1. 36.2GB 모델이 32GB 메인 램에서 밀리는 이유

36.2GB 모델이 12GB 그래픽카드에서 돌아가는 비결은 3단 배치다. `Qwen4-35B-A3B`는 전체 35B 가운데 토큰 하나마다 약 3B만 깨우는 전문가 혼합(MoE) 구조다. 여기서 토큰은 영어 단어 한 개나 한글 한두 글자 크기 조각을 뜻한다. `PolyStrata`는 핵심 부품과 자주 불리는 인기 전문가는 **작업대인 12GB VRAM**에, 나머지 대기 전문가는 **옆 서랍인 32GB 메인 램**에, 11.5GB 단어 보조표는 **큰 사전인 SSD**에 나눠 둔다. 40개 층을 한 번에 통과하는 모델 내부 구조는 [Qwen4-35B 40칸 기차 해부 글](/posts/qwen4-35b-40-layer-train/)에서 따로 풀었다.

이제 질문을 보내 답변 토큰을 하나씩 뽑는 장면을 떠올려 보자. 32GB 옆 서랍에는 이미 GPU 작업대에 다 올리지 못한 모델 본체와 대기 전문가들이 크게 자리를 잡고 있다. 그런데 **기본 읽기** 방식은 SSD 큰 사전인 단어 보조표를 운영체제가 파일을 미리 올려 두는 램 공간인 페이지 캐시에 통째로 맡긴다.

본체 24.7GB와 보조표 11.5GB 합계 36.2GB는 32GB 서랍 용량을 4.2GB 넘긴다. 기본 읽기에서는 토큰을 뽑아 낼 때마다 새 보조표 조각이 페이지 캐시에 쌓이면서 서랍 속 모델 본체 조각을 밀어내고, 밀려난 본체 조각이 다시 필요해지면 SSD에서 도로 꺼내 오는 악순환이 생길 수 있다. 실제로 램에서 조각이 몇 번 쫓겨났는지 직접 잰 것은 아니므로 이 밀어내기 해석은 관측에 바탕을 둔 가설로 남겨 둔다.

**직접 읽기** 옵션인 `--ple-direct`는 단어 보조표를 운영체제 페이지 캐시에 얹지 않고 SSD에서 필요한 줄만 바로 읽어 온 뒤, 엔진이 관리하는 작은 **즐겨찾기 캐시**에 자주 쓰는 줄만 따로 붙여 둔다. 이렇게 바꾸면 보조표가 페이지 캐시를 거치지 않으므로, 32GB 옆 서랍을 두고 본체 파일과 자리를 다툴 여지가 줄어든다.

긴 에이전트 문맥 6개, 총 123,828토큰을 CPU로 미리 훑어 보니 이유가 선명했다. 보조표는 16개 묶음으로 나뉘어 있어 토큰 하나를 처리할 때마다 16줄씩 총 1,981,248번을 찾았지만, 실제로 건드린 서로 다른 줄은 **14,879개**뿐이었다. 전체 요청의 **99.2%**가 이미 한 번 읽은 줄을 다시 찾는다.

이 구조 차이가 실제 속도 측정에서 어떻게 나타났는지 아래 그림에 함께 정리했다.

![기본 읽기(mmap)와 직접 읽기(--ple-direct)의 메모리 사용과 속도 비교](/assets/img/blog02-mmap-vs-direct.svg)
*도해 1. 32GB 메인 램에서 기본 읽기와 직접 읽기의 메모리 흐름과 실측 결과 비교. 밀어내기 해석은 관측에 바탕을 둔 가설이다.*

---

## 2. 실측: 생성 32.3% 빨라지고 디스크 읽기량 7.0~9.7배 줄었다

`PolyStrata`로 매번 새 서버를 띄워 **41GB 원본급, 11.5GB 기본 읽기 1차, 11.5GB 직접 읽기, 11.5GB 기본 읽기 2차** 순서로 한 바퀴를 쟀다. 짧은 질문 두 줄 분량인 44~45토큰 채팅과, 긴 서비스 로그 두 종인 약 9천 토큰과 A4 수십 장 분량인 약 3만 6천 토큰 입력을 각각 세 번씩 돌려 중앙값을 구했다. 파일과 램 크기는 제조사 표기인 GB, 리눅스 커널이 기록한 엔진 디스크 읽기량은 원값 단위인 GiB로 적었다.

| 설정 | 채팅 생성 (tok/s) | 36K 입력 처리 (tok/s) | 디스크 읽기량 | 페이지 폴트 |
|---|---:|---:|---:|---:|
| 11.5GB 기본 읽기 1차 | 50.5 | 1,215.2 | 29.11 GiB | 335,801회 |
| 11.5GB 기본 읽기 2차 | 58.8 | 1,193.4 | 21.02 GiB | 256,960회 |
| **11.5GB 직접 읽기** | **69.4** | **1,208.1** | **2.99 GiB** | **16,267회** |
| 41GB 원본급 | 68.2 | 1,216.8 | 2.05 GiB | 938회 |

기본 읽기는 같은 설정인데도 1차 50.5와 2차 58.8 tok/s로 흔들렸다. 1차 세 번의 기록인 40.3, 50.5, 54.4와 2차 세 번의 기록인 49.7, 58.8, 60.1을 크기순으로 줄 세우면 가운데 두 값 50.5와 54.4의 평균인 **52.45 tok/s**가 전체 중앙값이 된다. 11.5GB 직접 읽기 중앙값 **69.4 tok/s**는 이 기준선보다 **32.3%** 빠르다.

3만 6천 토큰 긴 로그를 읽힌 뒤 이어지는 생성 속도 역시 기본 읽기 53.7~56.1에서 직접 읽기 67.1 tok/s로 같은 흐름을 보였다. 35B 모델이 초당 69토큰 넘게 나오는 배경은 토큰마다 3B만 깨우는 구조에 더해, 작은 보조 층이 다음 토큰 몇 개를 미리 제안하고 본체가 검산하는 **미리 짐작 가속**이 기본으로 켜져 있기 때문이다.

반면 긴 입력을 한꺼번에 읽고 정리하는 처리 속도는 네 설정이 2% 이내로 거의 같았다. 9천 토큰은 1,090.6~1,094.1 tok/s, 3만 6천 토큰은 1,193.4~1,216.8 tok/s 구간에 모였다. 긴 문맥을 묶어 GPU가 한꺼번에 병렬 계산하는 단계라, 토큰을 하나씩 뽑으며 보조표를 찾는 생성 단계보다 디스크 지연 영향을 덜 받았을 가능성이 크다.

디스크 부담 차이는 속도보다 더 선명하다. 같은 11.5GB 보조표에서 `--ple-direct`만 켜자 엔진 디스크 읽기량이 21.02~29.11 GiB에서 **2.99 GiB**로 **7.0~9.7배** 줄었다. 측정 결과의 페이지 폴트는 필요한 조각이 메인 램에 없어 SSD에서 급히 불러온 횟수를 뜻하는데, 이 수치도 25만~33만 회에서 16,267회로 크게 떨어졌다. 엔진 즐겨찾기 캐시 적중률은 11.5GB 직접 읽기가 90.5%, 41GB 원본급이 90.2%였다.

위 측정 결과에서 41GB 원본급의 프로세스 전체 디스크 읽기량이 2.05 GiB로 11.5GB 직접 읽기 2.99 GiB보다 적은 점은 눈에 띈다. 그러나 보조표만 따로 잰 읽기량은 41GB 쪽이 1.95 GiB로 11.5GB 쪽 1.82 GiB보다 정상적으로 더 많았고, 전체 읽기에서 표 읽기를 뺀 표 외 읽기 추정량에서 차이가 벌어졌다. 서버를 새로 띄워도 리눅스 메인 램의 파일 캐시는 남을 수 있어, 29.11 GiB를 읽은 기본 읽기 1차 바로 뒤에 11.5GB 직접 읽기가 실행된 순서 영향이라는 가설이 가능하지만 원인은 직접 확인하지 않았다.

---

## 3. 41GB 원본급 표는 정말 더 똑똑한가

속도는 41GB 원본급 68.2 tok/s와 11.5GB 직접 읽기 69.4 tok/s가 사실상 같다. 남은 질문은 기본 표보다 **29.4GB** 더 큰 41GB 보조표가 그만큼 더 똑똑한 답을 내놓느냐다. 이를 확인하려고 해시맵 충돌 설명, 데이터베이스 이전 주간 보고, 파이썬 날짜 변환 함수와 테스트 작성, C언어 반복문 오류 검토까지 네 가지 실무 질문을 골랐다.

무작위성을 끈 `temperature 0` 설정에서도 같은 모델을 두 번 돌리면 출력이 미세하게 갈릴 수 있다. 각 설정에 자유롭게 답을 쓰게 두면 앞 문장이 조금만 달라져도 뒷문장 전체가 벌어져 공정한 비교가 어렵다. 대신 41GB 원본급이 먼저 써 둔 네 질문 답안 총 **989개 토큰**을 고정 답안지로 두고, 자리마다 각 설정이 다음 토큰으로 무엇을 1등으로 꼽는지와 상위 8개 후보 확률을 나란히 쟀다.

이때 41GB 원본급 자신에게 직접 쓴 답안을 한꺼번에 다시 읽혀 채점해도 989자리 중 14자리가 엇갈려 1등 일치율이 **98.6%**로 나왔다. 이 14자리 불일치의 원인은 따로 조사하지 않았으며, 이 **98.6%**를 이번 채점의 자기 비교 기준값으로 삼았다. 같은 채점 실행의 확률표끼리 비교한 확률 거리 점수는 당연히 0이다.

확률 차이를 재는 **KL8**은 다음 토큰 후보 8개의 확률표가 두 설정 사이에 얼마나 다르게 기울었는지 나타내는 거리 점수로, 0에 가까울수록 두 설정의 판단이 같다. 같은 11.5GB 기본 읽기를 1차와 2차로 두 번 돌려 잰 재실행 오차, 곧 **잡음 바닥**만 해도 KL8이 **0.0092**였고 1등 토큰은 989자리 중 **25자리**가 갈려 일치율 97.5%를 기록했다.

재실행 오차를 표 차이로 착각하지 않으려고, 측정 전에 두 조건을 **모두** 넘겨야 41GB 보조표의 분포 차이를 인정하기로 공식을 고정했다. 첫째, 41GB 직접 읽기와 11.5GB 기본 읽기 두 회를 비교한 평균 KL8이 잡음 바닥의 2배에 0.001을 더한 값을 넘어야 한다. 둘째, 1등 일치율도 자기 비교 기준값보다 1%p 이상 떨어져야 한다. 실측된 잡음 바닥과 기준값으로 계산한 문턱 숫자는 각각 **0.0195**와 **97.6% 이하**다. 이 비교는 41GB 직접 읽기와 11.5GB 기본 읽기를 대조한 것이라 보조표 크기와 읽기 경로가 함께 달랐으며, 이 기준은 분포 차이 검출용으로 품질 개선 방향을 검정하지는 않는다.

![읽기 방식 변경과 41GB 표 비교의 출력 확률 차이(KL8) 게이지](/assets/img/blog02-kl8-gauge.svg)
*도해 2. 같은 설정 재실행 잡음 바닥 0.0092, 읽기 방식 변경 0.0081, 41GB 직접 읽기 대 11.5GB 기본 읽기 평균 0.0119와 문턱 0.0195 비교.*

결과는 분명했다. 같은 11.5GB 보조표에서 읽기 방식만 바꾼 비교는 KL8이 **0.0081**로 잡음 바닥 0.0092 안쪽에 머물러, 이 측정에서는 읽기 방식에 따른 분포 차이를 가리지 못했다. 41GB 직접 읽기와 11.5GB 기본 읽기 1차와 2차를 비교하면 1등 일치율은 97.4%로 98.6% 자기 비교 기준값보다 1%p 넘게 떨어졌지만, 갈린 자리는 989곳 중 각각 27자리와 25자리로 평균 **26자리**에 그쳐 재실행 차이 25자리와 한 자리 차이다. 무엇보다 평균 KL8이 **0.0119**로 잡음 바닥의 1.29배에 머물러 문턱 **0.0195**를 넘지 못했으므로, 두 조건을 함께 충족해야 하는 사전 분포 차이 기준을 통과하지 못했다.

실제 답변 품질을 훑는 보조 점검에서도 흐름은 같았다. 중국계 로컬 모델은 한국어 문장에 한자를 엉뚱하게 섞어 쓰는 버릇이 있어 54문항 답변에 나온 한자 글자 수를 세어 보았다. 41GB 원본급은 41자였는데, 같은 11.5GB 기본 읽기 설정도 1차 70자, 2차 28자로 자기끼리만 42자나 흔들렸고 11.5GB 직접 읽기는 33자라 표 크기에 따른 차이를 가릴 수 없었다. 네 가지 과제를 세 번씩 총 12회 돌린 코딩 테스트에서도 11.5GB 설정들이 9~10회, 41GB 원본급이 11회 통과해 점수가 떨어지거나 뚜렷이 벌어지지 않았다. SSD 공간 **29.4GB**를 더 들여 41GB 표를 쓸 근거는 나오지 않았다.

---

## 4. 결론과 내 PC 적용 기준

이 장비와 이 입력 조건에서는 기본 11.5GB 단어 보조표에 `--ple-direct`를 켠 **11.5GB 직접 읽기**가 속도와 저장 공간 양쪽에서 가장 알맞다.

- **지원 엔진:** `--ple-direct`는 `PolyStrata` 전용 옵션이다. Ollama나 일반 `llama.cpp`에서는 쓸 수 없다.
- **관측된 사양 조건:** 이번 속도 이득은 VRAM 12GB와 메인 램 32GB 조합처럼 모델 본체와 단어 보조표 합계가 메인 램을 넘기는 이 PC에서 관측한 결과다.
- **적용 전 확인:** 이 결과는 `PolyStrata v0.2.20-poly.12`와 고정 입력 순차 1회전 기준이다. 다른 엔진 버전이나 아주 긴 문맥을 주로 쓴다면 먼저 짧은 채팅 속도를 직접 재 보고 켜는 편이 안전하다.

원자료와 검산 스크립트는 [`day-for-night`](https://github.com/midopa-dept/day-for-night/blob/main/results/2026-12-14-ple-direct.md) 저장소에 공개했다.

---

<details markdown="1">
<summary><strong>실험 상세 명세, 원자료 표, 한계와 검산 명령</strong> (장비, 엔진, CLI, 원자료 대조, 전체 수치)</summary>

### 1. 장비, 엔진, 파일 크기와 실행 명령

- **하드웨어:** 소비자용 리눅스 PC로 `RX 6700 XT 12 GB`, `i3-12100`, `DDR4-2400 32 GB`, `NVMe PCIe 3.0 x4` 조합이다.
- **엔진:** `PolyStrata v0.2.20-poly.12` HIP RDNA2 공식 릴리스에 `ROCm 10.2`가 내장된 원본을 수정 없이 썼다. 기존 `llama.cpp` Vulkan 측정치와는 엔진, 백엔드, 모델이 모두 달라 직접 비교 대상에서 제외한다.
- **모델과 표 파일 정확한 바이트 크기:**
  - `Qwen4-35B-A3B` 가중치 본체 `UD-Q4_K_XL`: `24,719,106,144 B` (`24.72 GB`, `23.02 GiB`)
  - 기본 층별 단어 보조표 `IQ4_NL`: `11,520,258,240 B` (`11.52 GB`, `10.73 GiB`)
  - 무양자화 원본급 표 `BF16`: `40,960,917,696 B` (`40.96 GB`, `38.15 GiB`)
  - 두 표의 정확한 크기 차이: `29,440,659,456 B` (`29.44 GB`, `27.42 GiB`). 반올림한 `41.0`과 `11.5`를 뺀 `29.5 GB`가 아닌 실제 바이트 차이 기준 `29.4 GB`로 표기했다.
- **서버 실행 예시 (`11.5GB 직접 읽기` 기준):** 기본 읽기(`mmap`)로 돌릴 때는 마지막 줄의 `--ple-direct`를 빼고 실행한다. `41.0 GB` `BF16` 표 교체 절차는 `day-for-night` 저장소 문서를 따른다.

```bash
strata-poly --serve \
  --model Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf \
  --max-context 163840 \
  --tail-skip 0 \
  --vram-reserve-mib 1024 \
  --ple-direct
```

### 2. 본문 명칭과 원자료 파일 대조표

원자료 파일 `speed.jsonl`, `tf-summary.tsv`, `resources.tsv`에는 아래 약식 셀 이름이 들어 있다. 매번 새 서버를 띄워 위에서 아래 순서로 1회씩 측정했다.

| 본문 명칭 | 원자료 파일 셀 | n-gram 표 (PLE) | 읽기 경로 | 역할 |
|---|---|---|---|---|
| 41GB 원본급 | `C` | `BF16`, 40.96 GB | `O_DIRECT + row cache` (`--ple-direct`) | 풀 정밀도 상한 확인 |
| 11.5GB 기본 읽기 1차 | `A` | `IQ4_NL`, 11.52 GB | `mmap` 기본값 | 기존 기준선 |
| 11.5GB 직접 읽기 | `B` | `IQ4_NL`, 11.52 GB | `O_DIRECT + row cache` (`--ple-direct`) | 읽기 경로 단독 효과 |
| 11.5GB 기본 읽기 2차 | `A2` | `IQ4_NL`, 11.52 GB | `mmap` 재실행 | 같은 설정 잡음 바닥 |

### 3. CPU 사전 점검 상세

- 무작위 `3,000`행 기준 `IQ4_NL` 대 `BF16` 상대 RMSE 중앙값은 `0.0757`로 모델 카드 기재치 `0.0758`에 근접했다.
- 긴 에이전트 문맥 `6`개 총 `123,828`토큰에서 요청된 행은 `1,981,248`번으로 토큰당 16회였고, 고유 행은 `14,879`개로 `99.2%`가 이미 읽은 행을 다시 읽었다.

### 4. 속도 및 디스크 I/O 전체 원자료

채팅 입력은 `44~45`토큰, 긴 로그 입력은 `9,031~9,032`토큰과 `36,311~36,312`토큰이며 각 `3`회 반복했다. `temperature 0`, `thinking off`, 추측 생성 기본값 on 조건의 중앙값과 서빙 구간 10초 간격 프로세스 측정치다.

| 원자료 셀 | 본문 명칭 | 채팅 생성 (tok/s) | 9K 입력 처리 | 36K 입력 처리 | 36K 뒤 생성 (tok/s) | 엔진 디스크 읽기 | 주요 페이지 폴트 |
|---|---|---:|---:|---:|---:|---:|---:|
| `C` | 41GB 원본급 | 68.2 | 1,094.1 | 1,216.8 | 69.2 | 2.05 GiB | 938 |
| `A` | 11.5GB 기본 읽기 1차 | 50.5 | 1,091.7 | 1,215.2 | 56.1 | 29.11 GiB | 335,801 |
| `B` | 11.5GB 직접 읽기 | 69.4 | 1,090.6 | 1,208.1 | 67.1 | 2.99 GiB | 16,267 |
| `A2` | 11.5GB 기본 읽기 2차 | 58.8 | 1,091.2 | 1,193.4 | 53.7 | 21.02 GiB | 256,960 |

- **채팅 6회 통합 중앙값 계산:** `A` 3회(`40.3`, `50.5`, `54.4`)와 `A2` 3회(`49.7`, `58.8`, `60.1`)를 정렬한 가운데 두 값 `50.5`와 `54.4`의 평균이 `52.45 tok/s`다. `B` `69.4 tok/s`는 이 대비 `×1.323`, 곧 `+32.3%`다. `C` 대 `B`는 `×0.983`이다.
- **긴 입력 처리 범위:** 36K 입력 처리 중앙값은 `1,193.4~1,216.8 tok/s`로 차이 약 `1.961%`다.
- **row cache 표 단독 통계:** `--ple-direct` 경로에서 표 자체만 읽은 양은 `B`가 `1.82 GiB`(`526.4만` 회 요청 중 `476.4만` 회 적중, `90.5%`), `C`가 `1.95 GiB`(`520.6만` 회 요청 중 `469.3만` 회 적중, `90.2%`)였다. 프로세스 전체 디스크 읽기에서 표 읽기를 뺀 표 외 읽기 추정량은 `C` 약 `0.10 GiB`, `B` 약 `1.17 GiB`다.
- **가설 한계:** `mmap`에서 가중치 파일과 표가 `32 GB` 페이지 캐시를 두고 서로를 축출했으리라는 해석은 관측에 바탕을 둔 가설이지만, 이번 측정에서 행별 재읽기 이력이나 축출 횟수를 직접 계측하지는 않았다.

### 5. 품질 비교 (Teacher Forcing, 989토큰 위치) 및 보조 점검

4개 프롬프트 `989`개 토큰 위치에서 `C`가 생성한 답을 고정 답안지로 두고 Teacher Forcing(`--top-probs 8`)을 돌려 `KL8`과 Top-1 일치율을 비교했다.

| 비교 | Top-1 일치 (989 중) | KL8 | 판정 |
|---|---:|---:|---|
| `C vs C` (동일 셀, 생성 대 TF) | 975 (98.584%) | 0 | 기준선 |
| `A vs A2` (동일 설정 2회) | 964 (97.472%) | 0.00923 | 잡음 바닥 |
| `A vs B` (읽기 경로만 변경) | 962 (97.270%) | 0.00806 | 잡음 바닥 안쪽, neutral |
| `C vs A / A2` 평균 (`41GB 직접` 대 `11.5GB 기본`) | 963 (97.371%, 불일치 27과 25의 평균 26) | 0.01193 | 바닥의 1.293배, 문턱 `0.01945` 미달 |

- **사전 판정 규칙:** 공식(`KL8`이 잡음 바닥의 2배에 `0.001`을 더한 값 초과, 동시에 Top-1 일치율이 `C vs C` 자기 비교 기준값에서 `1%p` 이상 하락)은 측정 전에 고정했고, 문턱 숫자(`0.01945`, `97.584%`)는 실측 뒤 계산했다. 이 기준은 분포 차이 검출용이며 품질 개선 방향을 검정하지 않는다. `A vs B`의 중립 판정은 이 측정에서 읽기 방식에 따른 분포 차이를 가리지 못했다는 뜻이며, `C vs A / A2`는 Top-1 조건만 해당하고 `KL8`이 문턱 아래라 표 차이를 인정하지 않았다.
- **보조 점검 상세:**
  - 한국어 54문항 한자 혼입 총 글자 수: `C` 41자, `A` 70자, `B` 33자, `A2` 28자. 같은 설정 2회 차이가 42자라 표 크기를 가를 수 없었다.
  - 코딩 과제 4종 × 3회 통과 수: `C` `11/12`, `A` `10/12`, `B` `10/12`, `A2` `9/12`.

### 6. 실험 한계와 검산

1. **고정 입력 순차 1회전:** 교대 반복 없이 `C`, `A`, `B`, `A2` 순서로 한 번씩 쟀다. 9K 프롬프트까지 합치면 단일 반복 생성 속도 범위는 `mmap` `40.3~65.4`, `direct` `44.8~74.5 tok/s`로 일부 겹친다.
2. **측정한 긴 입력 길이:** 이번 회차에서 잰 긴 입력은 `9,031~9,032`토큰과 `36,311~36,312`토큰 두 종뿐이며, `4K`나 `16K` 구간은 측정하지 않았다.
3. **추측 생성 기본값 on, `thinking off`:** 속도 측정에는 초안 수락률이 포함되어 있다.
4. **엔진 버전 한정:** `v0.2.20-poly.12` 기준이며, 이후 버전인 `poly.13`과 `poly.14`에서 업스트림에 보고된 `--ple-direct` pre-prefill 지연 이슈 `#685`는 별도 검증 대상이다.

속도, 분포, 자원 원자료인 `speed.jsonl`, `tf-summary.tsv`, `resources.tsv`는 아래 명령으로 다시 집계할 수 있다. 보조 점검 프롬프트와 엔진 로그는 비공개이며, 검산 스크립트는 row cache, CPU 사전 점검, 보조 점검을 다루지 않는다.

- 저장소: [midopa-dept/day-for-night (`results/2026-12-14-ple-direct.md`)](https://github.com/midopa-dept/day-for-night/blob/main/results/2026-12-14-ple-direct.md)
- 검산 명령: `PYTHONHASHSEED=0 python3 -s -B tools/ple_tally.py results/data/2026-12-14-ple-direct`

</details>

---

측정 재현 대조, 반례 제보, 공동 실험 논의는 [GitHub Discussions](https://github.com/midopa-dept/midopa-dept.github.io/discussions)에 열려 있다.
