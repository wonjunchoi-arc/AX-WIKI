---
type: Example
title: NPD 설문 응답 평가 사례
description: LLM이 생성하는 가상 소비자 NPD(신제품 개발) 설문 응답을 Error Analysis 기반으로 평가한 사례 — Error Taxonomy, atomic Pointwise/Pairwise Judge rubric, Judge 신뢰성 검증, 개별 응답 품질과 모집단 수준 타당성의 분리.
tags:
- llm-judge
- example
- npd
- survey-simulation
timestamp: '2026-08-03T00:00:00+09:00'
---

# 개요

[LLM Judge 개요](overview.md)의 공통 개념(Error Analysis, atomic rubric, PASS/FAIL/UNKNOWN, Pairwise, Judge 검증, Coverage/Selective Accuracy, Counterfactual bias test, 개별 품질 vs 집합 수준 타당성 등)을 **LLM으로 가상 소비자의 NPD(New Product Development) 설문 응답을 생성하는 프로젝트**에 실제로 적용한 사례다. 원본은 [/raw/llm-judge/npd-survey-judge-design-2026-08.md](/raw/llm-judge/npd-survey-judge-design-2026-08.md)에 있다.

핵심 결론 두 가지:

> Error Analysis가 평가 설계의 출발점이며, LLM Judge는 평가 체계 전체가 아니라 의미적 판단을 자동화하는 하나의 구성요소다.

> 개별 응답이 자연스럽다고 해서 생성된 가상 소비자 집단이 실제 시장 수요를 정확히 예측하는 것은 아니다.

# OCR 평가와 무엇이 다른가

기존 OCR·문서 구조화 작업은 기준 JSON이 존재해 키 누락, 값 불일치, 타입 오류를 코드로 비교하고 Precision/Recall/F1/exact match를 명확히 계산할 수 있었다. 반면 NPD 설문 응답은 같은 페르소나·문항에도 표현이 다른 여러 타당한 답변이 존재한다(예: "가격이 비싸서 어려울 것 같습니다" vs "가격 부담이 커서 망설여집니다" 모두 적절할 수 있음). 그래서 문자열 일치 대신 다음과 같은 **의미적 실패**를 탐지해야 한다.

* 질문이 요구한 내용에 답하지 않음
* 명시된 페르소나와 충돌함
* 앞선 설문 응답과 모순됨
* 허용되지 않은 개인 사실을 만들어냄
* 실제 소비자가 아니라 마케팅 분석가처럼 답함
* 여러 페르소나가 비슷한 답변만 생성함(다양성 붕괴)
* 구매 의향 등 전체 분포가 실제 조사보다 과도하게 긍정적임

OCR에서는 기준 JSON이 평가의 출발점이었다면, NPD에서는 **제품 정책과 사람의 Error Analysis**가 그 역할을 대신한다.

# 평가 기준을 만드는 두 방향

## Top-down: 제품 목표와 치명적 실패

현재 문항에 직접 답할 것, 페르소나의 명시적 사실·강한 성향을 반영할 것, 이전 응답과 논리적으로 양립할 것, 금지된 개인 사실을 만들지 않을 것, 실제 설문 응답으로 쓸 수 있는 수준일 것, 생성 집단 전체가 특정 선택으로 붕괴하지 않을 것, 실제 조사 데이터를 대체·예측에 쓴다면 모집단 수준 검증을 통과할 것.

## Bottom-up: 실제 생성 오류 관찰

초기 생성 결과를 사람이 직접 읽고 예상치 못한 실패를 찾는다. [OpenAI의 50~100개 검토](openai-evaluation-framework.md#error-analysis), [Anthropic의 20~50개 초기 과제](anthropic-agent-evaluation.md#평가-데이터셋-구성)는 최종 검증에 충분한 표본 수가 아니라 **초기 오류 발견을 위한 현실적 시작점**이다. 필요한 표본 수는 오류 빈도, 세그먼트 수, 판정 난이도, 허용 오차에 따라 달라진다.

표본은 연령·소득 등 다양한 페르소나, 문항 유형(단일/복수 선택, 척도형, 자유서술형), 조건부 분기, 정보 충분/부족 사례, 서로 다른 프롬프트·모델 버전을 층화해서 포함하고, 최종 응답뿐 아니라 제품 정보·페르소나·이전 응답·생성 파라미터·지연시간까지 전체 문맥을 함께 저장한다. 사람은 실패를 발견하면 1~5점표에 억지로 넣지 않고 "무엇이, 어느 구절이, 어떤 문맥과 충돌하는지, 심각도는 어느 정도인지"를 자유 서술로 기록한다.

```text
사례 17 — 이전 응답 모순 (심각도: 높음)
관찰: 앞 문항(Q3)에서는 가격을 최우선 요소라고 답했지만,
현재 문항(Q8)에서는 가격과 관계없이 구매하겠다고 답함.
```

두 방향을 합쳐 Error Taxonomy를 만든다 — 제품 목표만 쓰면 기준이 추상적이고, 관찰된 오류만 쓰면 아직 나타나지 않은 위험한 실패를 놓친다.

# Error Taxonomy와 평가 방법 배정

한 응답이 여러 오류를 동시에 가질 수 있으므로 taxonomy가 상호배타적일 필요는 없다. 각 오류의 정의와 판정 경계만 명확하면 된다.

| 오류 유형 | 설명 | 주 평가 방식 |
|---|---|---|
| 출력 형식 오류 | JSON, 타입, 필수 키 위반 | 코드 |
| 허용되지 않은 선택지 | 보기 밖의 값 생성 | 코드 |
| 분기 규칙 위반 | 답하면 안 되는 조건부 문항에 응답 | 코드 |
| 질문 미응답 | 질문이 요구한 내용을 직접 답하지 않음 | Pointwise Judge |
| 페르소나 불일치 | 명시적 사실·강한 성향과 응답이 충돌 | 규칙 + Pointwise Judge |
| 이전 응답 모순 | 앞선 응답과 의미적으로 양립하지 않음 | 규칙 + Pointwise Judge |
| 허용되지 않은 사실 추가 | 제품 정책상 금지된 개인 사실·경험 생성 | Pointwise Judge |
| 비현실적 응답 | 실제 설문 참여자답지 않은 판단·태도 | Judge + 사람 |
| 과도하게 정제된 문체 | 보고서·마케팅 분석가처럼 답변 | Judge + 사람 |
| 응답 다양성 붕괴 | 서로 다른 페르소나의 응답이 지나치게 유사 | 통계·임베딩 |
| 모집단 분포 불일치 | 실제 조사 분포와 생성 분포가 크게 다름 | 통계 + 사람 |

이 표가 그대로 [평가 데이터를 축적하는 공통 패턴](overview.md#평가-데이터를-축적하는-공통-패턴)에서 말한 "Error Analysis가 평가 방법을 결정한다"의 실례다. 코드/Pointwise/Pairwise/통계/사람은 서로 대체 관계가 아니라 **서로 다른 오류를 잡는 방어층**이다.

# Pointwise Judge: 페르소나 일관성 rubric 예시

[좋은 Judge 설계 원칙](overview.md#좋은-judge를-설계하는-원칙)의 "평가 기준을 구체적으로 쪼갠다"를 실제 rubric으로 구현한 예다.

```text
평가 목적: 생성 응답이 페르소나의 명시적 사실·강한 성향에 직접 모순되는지 판단한다.

PASS: 판단에 필요한 정보가 충분하고, 응답이 그 정보와 양립 가능하다.
FAIL: 응답이 명시적 사실과 직접 충돌하거나, 명시된 강한 성향을 정반대로 표현한다.
UNKNOWN: 판단에 필요한 페르소나 정보가 부족하거나, 여러 해석이 가능해 확정할 수 없다.

평가 제외: 문체, 길이, 유창함, 전반적인 호감도.
주의: 일반적인 인간 행동 추측만으로 FAIL 처리하지 않는다. 반드시 충돌한 페르소나 정보와 응답 구절을 근거로 제시한다.
```

```json
{
  "verdict": "FAIL",
  "reason": "가격 민감도가 매우 높다고 명시된 페르소나와 직접 충돌한다.",
  "persona_evidence": "가격이 구매 결정의 최우선 요소",
  "response_evidence": "가격과 관계없이 반드시 구매할 것이다"
}
```

허용되지 않은 사실 판정 자체도 제품 정책이 먼저 정해야 한다 — **엄격한 Closed-world 모드**(페르소나에 없는 개인 사실 생성 전면 금지)와 **제한적 확장 모드**(페르소나와 충돌하지 않는 저위험 범위에서 가상 경험 허용) 중 어느 쪽인지에 따라 같은 응답이 FAIL이 될 수도, PASS가 될 수도 있다. 정책이 없는 상태에서 Judge가 임의로 경계를 결정하게 두지 않는다.

평가 축과 API 호출 수는 별개 문제다 — 초기에는 질문 적합성/페르소나 일관성/이전 응답 정합성/허용되지 않은 사실/소비자 현실성을 독립 호출로 분리해 디버깅하고, 정확성과 사람 정렬을 확인한 뒤에만 비용·지연시간을 고려해 한 번의 호출에서 축별 독립 판정을 함께 출력하는 방식으로 합친다. 합칠 때도 "한 항목의 장점이 다른 항목의 실패를 상쇄하지 않는가", "합친 Judge가 독립 Judge와 비슷한 사람 정렬 성능을 유지하는가"를 확인해야 한다.

# Pairwise Judge로 프롬프트 A/B 비교

Pointwise로 최소 기준 통과 여부를 먼저 확인하고, 둘 다 통과한 후보만 Pairwise로 상대 우열을 비교한다 — Pairwise 승리가 절대 품질을 보장하지 않기 때문이다(둘 다 기준 미달인데 상대적으로 덜 나쁜 쪽을 고를 수 있음).

```json
{
  "choice": "B",
  "reason": "두 응답 모두 질문에 답하지만 B가 가격 민감도가 높은 페르소나를 더 일관되게 반영한다.",
  "criterion_evidence": {"persona_consistency": "...", "question_relevance": "..."}
}
```

허용 출력은 `A`/`B`/`TIE`/`UNKNOWN`. [Google Cloud Vertex AI의 판정 모델 문서](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluate-judge-model)는 baseline과 candidate의 위치를 절반의 호출에서 뒤집는 **response flipping**을 지원한다 — [공통 편향의 위치 편향](overview.md#llm-judge를-믿을-수-없게-만드는-편향들)을 실무에서 확인하는 방법이다. 양쪽 순서에서 같은 응답을 고르면 일관된 선호, 순서에 따라 선택이 바뀌면 position bias 또는 판정 불안정, 한쪽은 선택·다른 쪽은 TIE면 낮은 결정 안정성으로 해석한다. Pairwise 결과는 win rate뿐 아니라 flipping 전후 일치율, 세그먼트·문항 유형별 win rate, 신뢰구간, 사람 pairwise 라벨과의 일치도까지 함께 보고한다 — 전체 평균만 보면 특정 페르소나·문항 유형의 퇴행을 놓칠 수 있다.

# Judge 검증: Confusion Matrix와 심각도 가중

사람이 같은 rubric으로 라벨링한 결과를 기준 데이터로 삼아 Judge를 confusion matrix로 검증한다.

| 사람 판단 | Judge 판단 | 의미 |
|---|---|---|
| FAIL | FAIL | True Positive — 오류를 올바르게 탐지 |
| PASS | PASS | True Negative — 정상 응답을 올바르게 통과 |
| FAIL | PASS | False Negative — 실제 오류를 놓침 |
| PASS | FAIL | False Positive — 정상 응답을 잘못 차단 |

Recall/Precision/Specificity/F1/Balanced Accuracy를 함께 보고([공통 원칙](overview.md#좋은-judge를-설계하는-원칙)의 "Judge 자체를 검증한다"를 그대로 적용), 오류 심각도에 따라 기준을 달리한다 — 조건부 분기 위반·명시적 페르소나 사실 충돌·금지 속성 생성 같은 **치명적 오류**는 False Negative 비용이 높으므로 Recall을 우선하고, 자동 차단 후 사람이 재처리해야 하는 업무에서는 False Positive와 review load도 함께 고려한다. 하나의 공통 임계값이 아니라 오류별 위험·운영 비용에 맞는 기준을 쓴다.

데이터는 [Judge 검증 데이터를 용도별로 분리한다](overview.md#judge-검증-데이터를-용도별로-분리한다)에서 말한 4단 분리(rubric 개발용·개발 검증용·held-out test·locked regression)를 그대로 적용하고, 평가자 간 불일치가 지속되면 Judge 문제가 아니라 **rubric이나 제품 정책 자체가 모호하다는 신호**로 해석한다.

# 비결정성·편향 관리

[생성 변동성과 Judge 변동성을 분리해서 측정한다](overview.md#생성-변동성과-judge-변동성을-분리해서-측정한다)의 실제 적용: 생성 모델의 안정성은 같은 입력의 생성을 여러 Trial 반복해서, Judge 자체의 안정성은 같은 고정 응답을 Judge에 여러 번(multi-sampling) 넣어서 측정한다.

```json
{"samples": ["FAIL", "PASS", "FAIL", "FAIL"], "majority_verdict": "FAIL", "agreement_rate": 0.75}
```

Google Cloud의 설정 문서는 무작위성과 지연시간의 균형을 위해 기본 `sampling_count=4`를 권장하지만, 이는 특정 서비스의 기본값이지 보편적 최적값이 아니다 — NPD에서는 비용·지연시간·일치율을 직접 실험해 횟수를 정한다. 다수결은 우연한 변동은 줄이지만, Judge가 매번 같은 이유로 오판하는 **체계적 편향**(position/verbosity/style/sentiment)은 다수결로 없어지지 않으므로 [Counterfactual bias test](overview.md#llm-judge를-믿을-수-없게-만드는-편향들)로 별도 확인해야 한다. NPD에서는 특히 style·verbosity·sentiment bias가 중요하다 — 실제 소비자의 짧고 부정적인 응답보다 길고 긍정적인 마케팅 문체를 Judge가 선호하면 제품 목적과 반대 방향으로 최적화된다.

Judge 오판은 False Positive(페르소나에 없는 성향까지 과도하게 추론, 짧은 응답을 무조건 불충분하다고 판단, 구어체를 비논리적 표현으로 오인)와 False Negative(간접적 모순을 놓침, 문장이 유창하면 충돌을 관대하게 평가, 제공 정보와 일반 상식을 구분 못함)로 나눠 분석하고, 결과에 따라 rubric·경계·few-shot·모델·입력 문맥·출력 구조를 수정한다. Judge를 모든 사례의 최종 결정권자로 두지 않는 **Selective Automation**([공통 개념 참고](overview.md#judge를-회피가-아니라-책임-범위-선언으로-만드는-unknown))도 그대로 적용된다.

# 프롬프트 개선과 회귀 평가

베이스라인(JSON 성공률, 질문 미응답률, 페르소나 위반률, 이전 응답 모순률, 허용되지 않은 사실 생성률, Judge UNKNOWN 비율, 응답 다양성)을 고정 평가셋에서 측정하고, 한 번에 설명 가능한 핵심 변경 하나만 적용한 뒤, 평가 데이터·생성 모델·Judge 모델·rubric·sampling 횟수를 최대한 고정한 채 재평가한다.

Pointwise와 Pairwise는 함께 해석한다 — 예를 들어 Pairwise에서 후보 프롬프트가 63% win rate로 우세해도, Pointwise에서 허용되지 않은 사실 생성률이 악화됐다면(4%→6%) 바로 배포하지 않는다. 치명적 오류의 절대 기준은 Pointwise로 먼저 확인하고, Pairwise는 그 기준을 통과한 후보들 사이의 상대 선택에만 쓴다.

[Capability Eval vs Regression Eval](overview.md#agent-평가에서-추가로-필요한-개념)도 그대로 적용된다 — 복수 성향이 충돌하는 복합 페르소나, 정보 부족으로 UNKNOWN이어야 하는 사례 같은 어려운 능력은 Capability Eval로 통과율이 낮아도 두고, 가격 민감도와 정반대인 구매 응답·JSON Schema 오류·금지된 가족/건강 정보 생성처럼 이미 해결한 문제는 Regression Eval로 재발을 막는다.

# 개별 응답 품질과 NPD 모집단 타당성

[개별 응답 품질과 집합 수준 타당성은 별개다](overview.md#개별-응답-품질과-집합-수준-타당성은-별개다)의 원 사례다. 개별 응답의 의미 품질, 가상 소비자 집단의 다양성, 실제 소비자 모집단과의 일치, 실제 구매 행동에 대한 예측력은 서로 다른 네 가지 평가 대상이다 — 모든 응답이 자연스럽고 페르소나와 일관돼도, 모든 가상 소비자가 제품을 좋아한다면 NPD 시뮬레이션으로는 실패다.

집합 수준에서는 선택지·구매 의향 분포, 세그먼트별 평균·분산, 문항 간 상관구조, 응답 다양성(중복률·임베딩 거리), 실제 파일럿 조사와의 차이, 모델·프롬프트 버전별 분포 안정성을 확인한다. 실제 조사 데이터가 있다면 변수 유형에 맞는 지표를 쓴다 — 범주형은 Total Variation Distance나 Jensen-Shannon Divergence, 순서형·연속형은 분위수 차이나 Wasserstein Distance, 세그먼트는 세그먼트별 오차와 calibration. 평균 차이만 보지 않고 bootstrap confidence interval 등으로 불확실성도 함께 보고한다.

검증은 내부 일관성(Schema·분기·페르소나·이전 응답) → 응답 다양성 → 외적 타당성(실제 파일럿 분포와의 일치) → 예측 타당성(실제 후속 구매·선택과의 연결) → 시간·모델 안정성 순으로 단계를 밟는다. **실제 소비자 데이터가 없다면 외적·예측 타당성이 검증되었다고 말하지 않고, 내부 일관성까지만 검증했다는 한계를 명시한다.**

# 평가 아키텍처 요약

```text
1단계 생성 → 2단계 결정론적(코드) 평가 → 3단계 Pointwise 의미 평가
→ 4단계 Pairwise 변경 평가 → 5단계 Judge 신뢰성 평가(Confusion Matrix, Coverage/Selective Accuracy, multi-sampling, bias test)
→ 6단계 집합·시장 타당성 평가 → 7단계 사람 검토(UNKNOWN·불일치·치명적 사례)
→ 8단계 개선(Taxonomy·Rubric 업데이트 → Held-out 검증 → Regression Set 추가)
```

핵심 산출물은 Error Taxonomy(오류 코드·정의·심각도·평가 방식·대표 사례), Judge Rubric(목적·PASS/FAIL/UNKNOWN·제외 요소·evidence·출력 Schema), Human-labeled Dataset(문맥·응답·라벨·근거·평가자 조정 결과·데이터 용도 구분), Judge Benchmark(사람-Judge 일치율·Precision/Recall/F1/Balanced Accuracy·Coverage/Selective Accuracy·편향 테스트 결과), Regression Suite, 그리고 `survey_version`/`persona_id`/`generation_trial_id`/`grader_sample_id` 등을 포함하는 운영 메타데이터다.

# 핵심 체크리스트

```text
[ ] 제품 목표와 치명적 실패가 정의되어 있는가
[ ] 실제 응답에서 Error Analysis를 수행했는가
[ ] 코드로 가능한 평가를 Judge에 맡기지 않았는가
[ ] Pointwise rubric이 atomic하고 PASS/FAIL/UNKNOWN 경계가 겹치지 않는가
[ ] Pairwise에 TIE와 response flipping이 있는가
[ ] Judge multi-sampling과 일치율을 기록하는가
[ ] Position·verbosity·style·sentiment bias를 counterfactual test로 확인하는가
[ ] 사람 라벨이 개발용과 held-out 검증용으로 분리되었는가
[ ] Accuracy뿐 아니라 confusion matrix·F1·balanced accuracy를 보는가
[ ] 오류 심각도에 따라 FP/FN 비용을 다르게 해석하는가
[ ] 개별 응답 품질과 모집단 타당성을 분리했고, 실제 데이터가 없을 때 한계를 명시하는가
```

# 참고 자료

이 사례는 [LangSmith](langsmith-evaluation-framework.md)·[Anthropic](anthropic-agent-evaluation.md)·[OpenAI](openai-evaluation-framework.md) 공식 문서 외에 다음 자료를 함께 종합했다.

* [Google Cloud: Configure a judge model](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/configure-judge-model) / [Evaluate a judge model](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluate-judge-model) — response flipping, sampling_count 기본값.
* [G-Eval](https://aclanthology.org/2023.emnlp-main.153/), [MT-Bench·Chatbot Arena](https://papers.nips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html), [Prometheus 2](https://aclanthology.org/2024.emnlp-main.248/), [LLM Juries](https://arxiv.org/abs/2404.18796), [JudgeBench](https://mlanthology.org/iclr/2025/tan2025iclr-judgebench/), [Style Outweighs Substance](https://proceedings.iclr.cc/paper_files/paper/2025/file/1eb36d07ebb13be16ddbda679a95018b-Paper-Conference.pdf), [Trust or Escalate](https://proceedings.iclr.cc/paper_files/paper/2025/hash/08dabd5345b37fffcbe335bd578b15a0-Abstract-Conference.html) — Judge 편향·선택적 예측 관련 학술 연구.
* [Hamel Husain: Creating a LLM-as-a-Judge That Drives Business Results](https://hamel.dev/blog/posts/llm-judge/index.html), [Why binary pass/fail evaluations are often preferable to 1–5 ratings](https://hamel.dev/blog/posts/evals-faq/why-do-you-recommend-binary-passfail-evaluations-instead-of-1-5-ratings-likert-scales.html) — 실무자 관점의 평가 설계 조언.
