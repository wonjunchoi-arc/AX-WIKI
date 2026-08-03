다시 확인해보니 **큰 방향은 맞았지만, 순위와 표현은 조금 수정해야 합니다.**

가장 중요한 점은 커뮤니티가 다음 두 가지를 명확히 구분한다는 것입니다.

> **훈련 과정을 공부하기 좋은 모델**과
> **실제로 실행했을 때 가장 성능 좋은 모델**은 다르다.

제가 앞서 추천한 목록은 첫 번째 기준이었습니다. 이 기준에서는 OLMo·SmolLM·LLM360의 평판이 실제 커뮤니티 평가와 대체로 일치합니다.

## 수정된 결론

### 1. 현재 첫 번째 추천은 OLMo 2가 아니라 **Olmo 3**

OLMo 2를 가장 먼저 추천한 방향 자체는 맞았습니다. Hacker News에서도 AI2를 두고 “경쟁력 있는 fully open 모델”, “연구자가 연구하기 가장 좋은 LLM”이라는 평가가 반복됩니다. OLMo 2 32B 공개 당시에도 학습 데이터와 코드를 모두 공개하는 가장 경쟁력 있는 완전 공개 모델이라는 반응이 나왔습니다. ([Hacker News][1])

하지만 **2025년 12월 Olmo 3가 이미 공개됐기 때문에**, 2026년 7월 현재 “최신 제작 과정 교과서”로는 Olmo 3가 더 적절합니다.

Olmo 3는 다음 전체 과정을 공개합니다.

```text
원천 데이터
→ 정제·중복 제거
→ Dolma 3 데이터 믹스
→ pretraining
→ mid-training
→ long-context 확장
→ SFT
→ DPO·RL
→ Instruct·Think·Tool-use 모델
```

논문은 이를 단순한 최종 모델 공개가 아니라 **entire model flow**, 즉 각 단계의 데이터, 체크포인트, 코드와 의존성을 포함한 전체 생애주기 공개라고 설명합니다. ([Hugging Face][2])

커뮤니티 반응도 OLMo 2보다 Olmo 3가 더 큽니다. Hacker News의 Olmo 3 공개 글은 약 390포인트와 125개의 댓글을 기록했고, “기업 모델을 견제할 수 있는 연구 플랫폼”, “AI2 공개가 과소평가되고 있다”는 반응이 나왔습니다. 다만 일부 사용자는 실제 모델 성능이 최상위 Qwen 계열보다 약간 뒤처진다는 점도 지적했습니다. OLMo 연구자도 fully open 연구 플랫폼으로서는 강하지만, 일반 open-weight 최고 모델과 비교하면 몇 포인트 뒤질 수 있다고 답했습니다. ([Hacker News][3])

따라서 현재 추천은 다음처럼 바뀝니다.

> **전체 LLM 제작 과정의 최신 교과서: Olmo 3**
> **OLMo 계열의 구조·안정화 발전을 이해하기 위한 전작: OLMo 2**

---

### 2. SmolLM3를 “가장 읽기 쉬운 실전 레시피”라고 한 평가는 맞음

이 평가는 커뮤니티 반응과 상당히 일치합니다.

SmolLM3 공개 글은 Hugging Face에서 약 783개의 추천을 받았고, 공식 모델은 약 76만 회 다운로드와 약 985개의 좋아요를 기록했습니다. 또한 GGUF, MLX, ONNX, Unsloth 등 다양한 형태로 빠르게 변환돼 실제 로컬 사용 생태계도 형성됐습니다. ([Hugging Face][4])

현재는 다음 자료까지 공개되어 있습니다.

* 정확한 사전학습 설정
* Nanotron 학습 코드
* 데이터 정제 코드
* 사전학습 데이터 컬렉션
* 중간 체크포인트
* post-training 설정
* 평가 코드

공식 저장소도 SmolLM3의 공개 범위를 모델 가중치뿐 아니라 공개 데이터 혼합, 학습 설정, 중간 체크포인트와 post-training 레시피까지 포함한다고 설명합니다. ([GitHub][5])

다만 표현을 이렇게 정제해야 합니다.

* **실제로 따라가며 배우기 쉬운 레시피:** SmolLM3
* **가장 완전하게 감사 가능한 연구 시스템:** Olmo 3
* **대규모 70B 훈련과 동일한 난도의 사례:** 아님

SmolLM3는 3B 모델이라 실험 설계와 데이터 커리큘럼을 배우기에는 매우 좋지만, 70B 모델의 분산학습 장애·스토리지·네트워크 문제까지 대신 보여주지는 않습니다.

---

### 3. LLM360 K2 평가는 맞지만, 커뮤니티 인지도는 OLMo보다 낮음

K2를 **대규모 모델의 실제 훈련 운영을 공부하기 좋은 자료**라고 한 것은 맞습니다.

K2는 65B 모델의 다음 정보를 공개합니다.

* 데이터 혼합 비율
* 전체 학습 코드
* 중간 체크포인트
* W&B 로그
* loss spike
* 학습 중 성능 변화
* 각 훈련 단계의 출력 예시

모델 카드에는 1.3조 토큰 데이터의 데이터셋별 비중까지 나와 있고, 훈련 도중 모델이 어떻게 변하는지 볼 수 있는 체크포인트 갤러리도 제공됩니다. ([Hugging Face][6])

“진짜로 열린 LLM”의 예를 논의할 때 Hacker News에서도 OLMo와 LLM360 K2가 대표적인 사례로 함께 언급됩니다. Open Source Initiative의 초기 검증에서도 OLMo와 LLM360의 Amber·CrystalCoder 계열이 통과했습니다. ([Hacker News][7])

다만 실제 커뮤니티 규모는 OLMo나 SmolLM보다 작습니다.

* 기존 K2: Hugging Face 좋아요 약 99개, 최근 월 다운로드 약 176회
* K2-V2 논문: Hugging Face Paper 추천 2개
* K2-V2 모델: 다운로드가 수백∼수천 회 수준

이는 논문 품질이 낮다는 뜻은 아니지만, **외부 사용자가 많이 재현하고 검증한 모델이라고 보기는 어렵다**는 뜻입니다. ([Hugging Face][6])

현재는 원래 K2보다 **2025년 12월의 K2-V2**가 더 최신입니다. K2-V2도 전체 학습 이력과 데이터 구성을 공개한다고 보고합니다. ([arXiv][8])

따라서 정확한 평가는 다음입니다.

> **70B급 훈련 운영 사례로는 매우 가치가 크지만, OLMo만큼 커뮤니티 검증과 채택이 넓지는 않다.**

---

### 4. EuroLLM-22B는 좋은 자료지만 “상위 종합 교과서”는 아님

EuroLLM-22B를 추천한 것은 틀리지 않았지만, 커뮤니티 반응을 보면 **일반 LLM 제작 교과서보다는 유럽 다국어 특화 연구**로 평가하는 게 더 정확합니다.

기술 보고서와 프로젝트는 다음을 공개합니다.

* 35개 언어 학습
* 토크나이저 설계
* 다국어 웹 데이터
* 필터링
* pretraining 코드
* EuroBlocks instruction 데이터
* 평가 코드

([arXiv][9])

하지만 커뮤니티 관심은 상대적으로 제한적입니다.

* 기술 보고서 Hugging Face 추천: 약 3개
* 22B Instruct 모델: 약 4천 회 다운로드, 70여 개 좋아요
* Reddit·Hacker News에서 대규모 논의는 거의 확인되지 않음

반면 실제 사용자 피드백에서는 “처음으로 슬로바키아어로 제대로 대화되는 로컬 모델”, 산업용 PLC 문서 번역에 사용했다는 긍정적 사례가 있습니다. ([Hugging Face][10])

따라서:

> **다국어 데이터 균형·토크나이저·번역 모델을 연구할 때는 강한 자료지만, LLM 전체 제작법을 처음 공부할 때 OLMo보다 먼저 볼 이유는 적다.**

---

### 5. KORMo는 한국어 사례로는 강하지만, 광범위한 커뮤니티 합의는 아직 없음

이 부분은 제가 앞서 조금 강하게 추천했습니다.

KORMo 논문은 Hugging Face에서 약 87개의 추천을 받아 Paper of the Day 3위에 올랐습니다. 데이터·코드·레시피·로그를 공개하고, 한국어 학습 데이터의 68.74%를 합성 데이터로 구성한 실험은 분명히 연구적으로 흥미롭습니다. ([Hugging Face][11])

하지만 실제 모델 사용량은 아직 많지 않습니다.

* Base 모델: 다운로드 수백∼1천여 회
* SFT 모델: 수백 회
* 커뮤니티 토론: 주로 vLLM 지원이나 설정 수정 등 소수의 기술 질문

([Hugging Face][12])

따라서 커뮤니티 평가를 반영하면:

> **한국어 합성 사전학습을 연구하려면 매우 중요한 사례지만, OLMo 다음으로 모두에게 추천할 범용 교과서라고 보기는 아직 이르다.**

한국어 모델을 만들 목적이라면 추천 순위가 급상승하는 것이고, 일반적인 LLM 제작법 학습이라면 Olmo 3·SmolLM3·Apertus·K2 뒤에 두는 게 타당합니다.

---

### 6. YuLan-Mini는 여전히 좋은 소규모 실험 자료

YuLan-Mini는 Hugging Face Paper of the Day 1위와 약 67개의 추천을 기록했으며, 단계별 데이터 구성, 중간 체크포인트와 annealing 전 optimizer state를 공개했습니다. ([Hugging Face][13])

다만 2024년 말 모델이고, 이후 SmolLM3와 Olmo 3가 나왔기 때문에 “최신 전체 레시피”보다는 다음 주제에 특화됩니다.

* 적은 컴퓨팅으로 학습하기
* 데이터 커리큘럼 설계
* annealing 데이터 선택
* 2∼3B 규모 모델 사전학습

즉, 제가 말한 **직접 재현하기 좋은 작은 모델**이라는 평가는 유지할 수 있습니다.

---

## 커뮤니티 평가를 반영한 최종 순위

### LLM 제작 전체 과정을 공부할 목적

|     순위 | 자료                                            | 현재 평가                      |
| -----: | --------------------------------------------- | -------------------------- |
|  **1** | **Olmo 3**                                    | 가장 최신이고 완전한 end-to-end 공개  |
|  **2** | **SmolLM3**                                   | 가장 읽기 쉽고 직접 실험하기 좋은 레시피    |
|  **3** | **Apertus 1.0 + Apertus Engineering Journey** | 70B·다국어·데이터 거버넌스·HPC 운영    |
|  **4** | **LLM360 K2-V2 / K2**                         | 대규모 체크포인트·로그·loss spike 분석 |
|  **5** | **YuLan-Mini**                                | 소형 모델의 효율적 사전학습            |
|  **6** | **EuroLLM-22B**                               | 유럽 다국어·번역 특화               |
| **특화** | **KORMo**                                     | 한국어와 합성 사전학습에 한해 우선순위 높음   |

## Apertus에 대한 커뮤니티 시각도 구분해야 함

Apertus는 **데이터 공개·robots.txt·PII·다국어·감사 가능성** 측면에서는 높게 평가받지만, 최초 Instruct 모델의 실제 지시 수행과 thinking 능력은 약하다는 피드백이 있었습니다. Swiss AI 팀도 첫 공개 버전은 thinking model이라고 부르지 않는 것이 좋다고 직접 답변했습니다. ([Hugging Face][14])

따라서 Apertus의 핵심 가치는 현재까지는:

> “당장 가장 좋은 챗봇”보다는
> **“70B 모델을 어떤 데이터와 절차로 투명하게 만들었는지 연구할 수 있는 기반”**

에 더 가깝습니다.

결론적으로, 제가 말한 **OLMo 계열·SmolLM3·K2의 역할 구분은 커뮤니티 평가와 대체로 일치**합니다. 다만 최신 기준에서는 **OLMo 2를 Olmo 3로 교체해야 하고**, KORMo와 EuroLLM의 범용 추천 순위는 낮춰야 합니다.

[1]: https://news.ycombinator.com/item?id=43355914&utm_source=chatgpt.com "OLMo 2 32B: First fully open model to outperform GPT 3.5 and GPT 4o mini | Hacker News"
[2]: https://huggingface.co/papers/2512.13961?utm_source=chatgpt.com "Paper page - Olmo 3"
[3]: https://news.ycombinator.com/item?id=46001889&utm_source=chatgpt.com "Olmo 3: Charting a path through the model flow to lead open-source AI | Hacker News"
[4]: https://huggingface.co/blog/smollm3?utm_source=chatgpt.com "SmolLM3: smol, multilingual, long-context reasoner"
[5]: https://github.com/huggingface/smollm/blob/main/text/README.md?utm_source=chatgpt.com "smollm/text/README.md at main · huggingface/smollm · GitHub"
[6]: https://huggingface.co/LLM360/K2?utm_source=chatgpt.com "LLM360/K2 · Hugging Face"
[7]: https://news.ycombinator.com/item?id=40599018&utm_source=chatgpt.com "Qwen2 LLM Released | Hacker News"
[8]: https://arxiv.org/abs/2512.06201?utm_source=chatgpt.com "K2-V2: A 360-Open, Reasoning-Enhanced LLM"
[9]: https://arxiv.org/abs/2602.05879?utm_source=chatgpt.com "EuroLLM-22B: Technical Report"
[10]: https://huggingface.co/utter-project/EuroLLM-22B-Instruct-2512/discussions?utm_source=chatgpt.com "utter-project/EuroLLM-22B-Instruct-2512 · Discussions"
[11]: https://huggingface.co/papers/2510.09426?utm_source=chatgpt.com "Paper page - KORMo: Korean Open Reasoning Model for Everyone"
[12]: https://huggingface.co/KORMo-Team?utm_source=chatgpt.com "KORMo-Team (KORMo)"
[13]: https://huggingface.co/papers/2412.17743?utm_source=chatgpt.com "Paper page - YuLan-Mini: An Open Data-efficient Language Model"
[14]: https://huggingface.co/swiss-ai/Apertus-70B-Instruct-2509/discussions/18?utm_source=chatgpt.com "swiss-ai/Apertus-70B-Instruct-2509 · Are <|inner_prefix|>...<|inner_suffix|> thoughts generated by released Instruct checkpoints?"
