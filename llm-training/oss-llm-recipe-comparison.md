---
type: Comparison
title: 오픈소스 LLM 제작 레시피 비교 (2026-07)
description: LLM 제작 전체 과정(사전학습→SFT→DPO/RL)을 공부하기 좋은 오픈소스 모델을 "제작 과정 공개 범위"와 "커뮤니티 검증 규모" 두 축으로 비교한 순위표. Olmo 3, SmolLM3, Apertus, LLM360 K2, YuLan-Mini, EuroLLM-22B, KORMo 대상.
tags:
- llm-training
- open-source
- pretraining
- comparison
timestamp: '2026-07-27T00:00:00+09:00'
---

# 개요

LLM을 처음 만드는 법을 오픈소스 모델로 공부하려 할 때, "훈련 과정을 공부하기 좋은 모델"과 "실행했을 때 가장 성능 좋은 모델"은 다른 기준이다. 이 페이지는 전자 — 데이터·코드·중간 체크포인트·학습 로그를 얼마나 투명하게 공개했는가 — 를 기준으로 오픈소스 LLM들을 비교한다. 순위는 (1) 제작 과정 공개 범위와 (2) Hacker News·Hugging Face 등에서 확인되는 커뮤니티 검증 규모, 두 축을 함께 반영한다.

# 최종 순위 (LLM 제작 전체 과정을 공부할 목적)

| 순위 | 모델/자료 | 평가 |
|---|---|---|
| 1 | **Olmo 3** | 가장 최신이고 완전한 end-to-end 공개. 원천 데이터→정제→Dolma 3 믹스→pretraining→mid-training→long-context 확장→SFT→DPO/RL→Instruct/Think/Tool-use까지 전 과정("entire model flow")을 데이터·체크포인트·코드·의존성 단위로 공개 |
| 2 | **SmolLM3** | 가장 읽기 쉽고 직접 재현하기 좋은 레시피. 3B 규모라 사전학습 설정, Nanotron 학습 코드, 데이터 정제 코드, 중간 체크포인트, post-training 설정을 개인이 따라가며 실험하기 적합 |
| 3 | **Apertus 1.0 + Apertus Engineering Journey** | 70B·다국어·데이터 거버넌스(robots.txt 준수, PII 필터링)·HPC 운영 사례 |
| 4 | **LLM360 K2-V2 / K2** | 65B 규모의 데이터 혼합 비율, 전체 학습 코드, 중간 체크포인트, W&B 로그, loss spike까지 공개한 대규모 훈련 운영 사례 |
| 5 | **YuLan-Mini** | 2~3B 규모, 적은 컴퓨팅으로 학습하는 데이터 커리큘럼·annealing 설계를 공부하기 좋은 소형 실험 자료 |
| 6 | **EuroLLM-22B** | 35개 언어 사전학습, 토크나이저 설계, 다국어 필터링 — 유럽 다국어·번역 특화 연구 |
| 특화 | **KORMo** | 한국어 학습 데이터의 68.74%를 합성 데이터로 구성한 실험. 한국어/합성 사전학습을 연구할 때만 순위가 올라감 |

# 모델별 근거

## 1. Olmo 3 — 현재 1순위 (이전엔 OLMo 2)
OLMo 2도 "학습 데이터와 코드를 모두 공개하는 가장 경쟁력 있는 완전 공개 모델"이라는 평가를 받았지만, 2025년 12월 Olmo 3가 공개되며 최신 교과서 자리를 넘겨받았다. Olmo 3는 최종 모델만이 아니라 각 단계의 데이터·체크포인트·코드·의존성을 포함한 전체 생애주기("entire model flow")를 공개한다. Hacker News 공개 글은 약 390포인트·125개 댓글로 OLMo 2보다 반응이 컸고, "기업 모델을 견제할 연구 플랫폼"이라는 평가와 함께 "최상위 Qwen 계열보다 실제 성능은 다소 뒤처진다"는 지적도 함께 나왔다 — 즉 "연구 플랫폼으로 강함"과 "최고 성능"은 별개 축임을 재확인하는 사례다.

## 2. SmolLM3 — 가장 따라 하기 쉬운 레시피
Hugging Face 공개 글이 약 783개 추천, 모델 자체는 약 76만 다운로드·985개 좋아요를 기록했고 GGUF/MLX/ONNX/Unsloth 등으로 빠르게 변환되며 로컬 사용 생태계가 형성됐다. 정확한 사전학습 설정, Nanotron 학습 코드, 데이터 정제 코드, 중간 체크포인트, post-training 설정, 평가 코드까지 공개되어 있다. 다만 3B 모델이므로 실험 설계·데이터 커리큘럼을 배우기엔 좋지만, 70B급 분산학습의 장애·스토리지·네트워크 이슈까지 대신 보여주진 않는다.

## 3. Apertus — 70B 투명성 사례
데이터 공개, robots.txt 준수, PII 필터링, 다국어, 감사 가능성 면에서 높게 평가받는다. 다만 최초 Instruct 모델의 지시 수행·thinking 능력은 약하다는 커뮤니티 피드백이 있었고, Swiss AI 팀도 첫 공개 버전을 "thinking model"로 부르지 않는 게 좋다고 직접 답했다. 즉 Apertus의 가치는 "당장 가장 좋은 챗봇"이 아니라 "70B 모델을 어떤 데이터·절차로 투명하게 만들었는지 연구할 수 있는 기반"에 있다.

## 4. LLM360 K2 / K2-V2 — 대규모 훈련 운영 공부용, 단 커뮤니티 규모는 작음
K2는 65B 모델의 데이터 혼합 비율, 전체 학습 코드, 중간 체크포인트, W&B 로그, loss spike, 훈련 단계별 출력 예시까지 공개한다. "진짜로 열린 LLM"을 논할 때 Hacker News에서도 OLMo와 나란히 언급되고, Open Source Initiative의 초기 검증도 OLMo·LLM360(Amber, CrystalCoder)이 통과했다. 다만 실제 채택 규모는 작다 — 기존 K2는 Hugging Face 좋아요 약 99개·월 다운로드 약 176회, K2-V2 논문은 추천 2개 수준. 2025년 12월 공개된 K2-V2가 원래 K2보다 최신이며 전체 학습 이력과 데이터 구성을 계속 공개한다.

## 5. YuLan-Mini — 소형 모델 실험 자료
Hugging Face Paper of the Day 1위·추천 약 67개를 기록했고, 단계별 데이터 구성, 중간 체크포인트, annealing 전 optimizer state를 공개한다. 2024년 말 모델이라 "최신 전체 레시피"보다는 적은 컴퓨팅으로 학습하기·데이터 커리큘럼·annealing 데이터 선택·2~3B 규모 사전학습에 특화된 자료로 보는 것이 정확하다.

## 6. EuroLLM-22B — 다국어·번역 특화, 범용 교과서는 아님
35개 언어 학습, 토크나이저 설계, 다국어 웹 데이터 필터링, EuroBlocks instruction 데이터, 평가 코드를 공개한다. 다만 기술 보고서 추천 약 3개, 22B Instruct 모델 다운로드 약 4천 회 수준으로 커뮤니티 관심은 제한적이다. 다국어 데이터 균형·토크나이저·번역 모델 연구에는 강하지만, LLM 전체 제작법을 처음 공부할 때 Olmo 3보다 먼저 볼 이유는 적다.

## 특화: KORMo — 한국어/합성 사전학습 연구용
Hugging Face에서 약 87개 추천으로 Paper of the Day 3위에 올랐고, 한국어 학습 데이터의 68.74%를 합성 데이터로 구성한 실험이 연구적으로 흥미롭다. 다만 실제 모델 다운로드는 수백~1천여 회 수준으로 아직 광범위한 커뮤니티 검증을 받았다고 보기는 이르다. 한국어 모델을 직접 만들 목적이라면 순위가 급상승하지만, 일반적인 LLM 제작법 학습이라면 Olmo 3·SmolLM3·Apertus·K2 뒤에 두는 것이 타당하다.

# Citations
- 원문(사용자 제공 리서치 결과): [/raw/llm-training/oss-llm-recipe-comparison-2026-07.md](/raw/llm-training/oss-llm-recipe-comparison-2026-07.md)
- Hacker News, "OLMo 2 32B": https://news.ycombinator.com/item?id=43355914
- Hugging Face Papers, "Olmo 3": https://huggingface.co/papers/2512.13961
- Hacker News, "Olmo 3: Charting a path through the model flow": https://news.ycombinator.com/item?id=46001889
- Hugging Face Blog, "SmolLM3": https://huggingface.co/blog/smollm3
- GitHub, huggingface/smollm README: https://github.com/huggingface/smollm/blob/main/text/README.md
- Hugging Face, LLM360/K2: https://huggingface.co/LLM360/K2
- Hacker News, "Qwen2 LLM Released" (OLMo/LLM360 언급): https://news.ycombinator.com/item?id=40599018
- arXiv, "K2-V2: A 360-Open, Reasoning-Enhanced LLM": https://arxiv.org/abs/2512.06201
- arXiv, "EuroLLM-22B: Technical Report": https://arxiv.org/abs/2602.05879
- Hugging Face Discussions, EuroLLM-22B-Instruct-2512: https://huggingface.co/utter-project/EuroLLM-22B-Instruct-2512/discussions
- Hugging Face Papers, "KORMo": https://huggingface.co/papers/2510.09426
- Hugging Face, KORMo-Team: https://huggingface.co/KORMo-Team
- Hugging Face Papers, "YuLan-Mini": https://huggingface.co/papers/2412.17743
- Hugging Face Discussions, Apertus-70B-Instruct-2509: https://huggingface.co/swiss-ai/Apertus-70B-Instruct-2509/discussions/18
