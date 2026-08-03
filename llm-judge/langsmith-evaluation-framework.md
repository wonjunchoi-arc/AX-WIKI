---
type: Guide
title: LangSmith 평가 프레임워크
description: LangSmith의 Dataset·Target·Evaluator·Experiment 구조, Offline/Online 평가, Pairwise 평가, Annotation Queue, 사람 피드백으로 LLM Judge를 개선하는 루프를 정리한 가이드.
resource: https://docs.langchain.com/langsmith/evaluation
tags:
- llm-judge
- langsmith
- evaluation
- langchain
timestamp: '2026-08-03T00:00:00+09:00'
---

# 개요

[LLM Judge 개요](overview.md)에서 다룬 공통 개념(코드 vs LLM Judge vs Pairwise vs 사람 평가, 편향, 좋은 Judge 설계 원칙)을 LangSmith가 구체적으로 어떻게 도구화했는지 정리한다. 원본은 [/raw/llm-judge/langsmith-evaluation-2026-08.md](/raw/llm-judge/langsmith-evaluation-2026-08.md)에 있다.

LangSmith는 LLM 호출·Agent 실행 추적, 프롬프트·모델 버전별 실험, 평가 데이터셋 관리, 코드/LLM Judge/Pairwise/사람 평가, 배포 후 온라인 평가를 하나의 플랫폼으로 묶는다. 벤치마크라기보다 **내가 만든 LLM 애플리케이션이 실제 제품 요구사항을 얼마나 만족하는지 지속적으로 확인하는 시스템**에 가깝다.

# 기본 구성요소: Dataset → Target → Evaluator → Experiment

```text
Dataset
→ Target
→ Evaluators
→ Experiment
```

## Dataset

평가에 쓸 입력 사례들의 모음이다. 각 사례는 보통 `inputs`와 `reference_outputs`를 갖는다.

```json
{
  "inputs": {
    "email": "이번 주 금요일 회의를 다음 주로 변경할 수 있을까요?"
  },
  "reference_outputs": {
    "required_intent": "일정 변경 가능 여부를 답하고 가능한 시간을 요청"
  }
}
```

`reference_outputs`는 완성된 정답 문장일 필요가 없다 — 기대 정답, 포함해야 할 핵심 정보, 근거 문서, 분류 라벨, 허용/금지 행동 등 **평가에 필요한 기준 정보만** 담아도 된다.

데이터셋은 다음 출처에서 만든다: 사람이 작성한 테스트 사례, 실제 운영 trace, 낮은 평가를 받은 사례, 과거 장애/실패 사례, 합성 데이터, 전문가 라벨링. 소규모로 시작해 운영에서 새 실패가 발견될 때마다 추가하는 방식이 적합하다.

## Target

평가하려는 대상 — 프롬프트 하나, 단일 LLM 호출, RAG 파이프라인, Tool Calling Agent, 멀티에이전트 시스템, 전체 서비스 API까지 될 수 있다.

```python
def generate_reply(inputs: dict) -> dict:
    email = inputs["email"]
    response = llm.invoke(f"다음 이메일에 정중하게 답장하세요.\n\n이메일:\n{email}")
    return {"reply": response.content}
```

LangSmith는 이 함수를 데이터셋의 모든 사례에 실행하고 결과를 수집한다. RAG처럼 여러 단계로 구성된 Target은 최종 답변뿐 아니라 검색 결과·Tool 호출·중간 단계까지 trace로 남는다.

## Evaluator

Target의 결과를 채점하는 평가기. 코드 기반, LLM-as-a-Judge, 기준 답안 기반, Pairwise, 사람 평가를 한 애플리케이션에 여러 개 동시에 적용할 수 있다. 예를 들어 이메일 답장 서비스라면:

```text
Evaluator 1: 답장이 비어 있지 않은가?        (코드)
Evaluator 2: 300자를 넘지 않는가?             (코드)
Evaluator 3: 상대방 요청에 직접 답했는가?     (LLM Judge)
Evaluator 4: 원문에 없는 약속을 만들지 않았는가? (LLM Judge)
Evaluator 5: 업무 이메일에 적합한 문체인가?   (LLM Judge)
```

구조·길이처럼 규칙이 명확한 항목은 코드로, 의미적 적절성은 LLM Judge로 나누는 것이 [공통 원칙](overview.md#평가-방식의-기본-축)에서 말한 "코드 우선, LLM Judge는 보완" 원칙의 실제 적용이다.

## Experiment

하나의 Target을 데이터셋 전체에 실행한 결과. 같은 데이터셋에 여러 버전(다른 프롬프트·모델·temperature)을 실행해 평가 항목별 평균 점수, 실패 사례, 비용, 응답 시간, 토큰 사용량을 비교한다. **평균 점수만 보면 안 된다** — 전체 평균은 올라갔지만 특정 유형(예: 일정 변경 요청)에서 오류가 늘어날 수 있으므로, 개별 사례와 trace를 열어 회귀 조건을 확인해야 한다.

# Offline Evaluation

배포 전, 고정된 데이터셋으로 수행하는 평가. 프롬프트 버전 비교, 모델 비교, RAG 검색 방식 비교, Agent 로직 변경 검증, 회귀 테스트, 배포 전 품질 게이트에 쓴다.

예: 기존 프롬프트("다음 글을 요약하세요")와 변경 프롬프트("세 문장 이내로, 핵심 숫자와 결론 유지, 원문에 없는 내용 추가 금지")를 같은 기사 100개에 실행하고, "세 문장 이하인지 / 핵심 내용 포함했는지 / 숫자가 정확한지 / 없는 내용을 만들지 않았는지 / 표현이 자연스러운지"를 평가한다.

## 고정해야 할 조건

프롬프트의 효과만 비교하려면 평가 데이터셋, 모델, 모델 버전, temperature, 기타 생성 파라미터, Evaluator, **Judge 모델**, **Judge 프롬프트**를 고정해야 한다. 프롬프트와 모델을 동시에 바꾸면 무엇 때문에 결과가 달라졌는지 구분할 수 없다.

# 코드 기반 Evaluator

명확한 규칙으로 판단 가능한 항목(JSON 파싱 가능 여부, 필수 키 존재, 허용된 enum 값 등)은 LLM Judge보다 코드 평가가 낫다.

```python
ALLOWED_CATEGORIES = {"refund", "exchange", "delivery", "account"}
ALLOWED_PRIORITIES = {"low", "medium", "high"}

def validate_output(outputs: dict) -> dict:
    category = outputs.get("category")
    priority = outputs.get("priority")
    passed = category in ALLOWED_CATEGORIES and priority in ALLOWED_PRIORITIES
    return {"key": "schema_validity", "score": int(passed)}
```

코드 평가는 실행 비용이 낮고 빠르며, 같은 입력에 항상 같은 결과를 주고, 판단 근거가 명확해 회귀 테스트에 적합하다. JSON 구조·길이·필수값·타입·값 범위처럼 코드로 정확히 정의 가능한 항목을 LLM Judge에 맡길 필요는 없다.

# LLM-as-a-Judge

코드로 판단하기 어려운 항목(질문에 제대로 답했는가, 근거 문서와 일치하는가, 장황하지 않은가, 문체가 적절한가, 두 답변 중 무엇이 나은가)에 다른 LLM을 평가자로 쓴다.

## 절대평가 예시

```text
사용자 요청: 회의는 참석할 수 있지만 오후 3시 이후만 가능하다고 답장해줘.
AI 답변: "회의 참석 가능합니다. 오후 3시 이후 가능한 시간으로 조율해 주시면 감사하겠습니다."
```

Judge에게 사용자 요청·AI 답변·평가 기준(PASS/FAIL 조건)을 제공하면 다음과 같이 판정한다.

```json
{"verdict": "PASS", "reason": "회의 참석 가능 여부와 오후 3시 이후라는 제한을 모두 반영했다."}
```

## Reference-free vs Reference-based

* **Reference-free** — 정답 없이 입력·출력만으로 평가("사용자 요청에 직접 답했는가?"). 여러 표현이 모두 정답일 수 있는 생성 작업에 적합.
* **Reference-based** — 사람이 작성한 정답/기대 기준(또는 RAG라면 검색된 근거 문서)을 함께 제공해, 핵심 정책을 정확히 반영했는지 평가.

## Rubric 설계

"이 답변이 좋은지 1~5점으로 평가하세요"처럼 모호한 Judge는 점수가 낮아도 무엇이 문제인지 알 수 없다. [공통 원칙](overview.md#좋은-judge를-설계하는-원칙)대로 평가 축을 "요청에 직접 답했는가 / 없는 정보를 만들지 않았는가 / 다음 행동을 안내했는가 / 문체가 정중한가"처럼 쪼개고, Evaluator마다 하나의 목적(요청 충족, 근거 준수, 문체 적합성, 간결성)만 준다. 물리적으로 LLM을 여러 번 호출할 필요는 없어도, 출력 결과에서 각 축이 독립적으로 구분되어야 한다.

# Pairwise Evaluation

두 결과를 직접 비교하는 방식. 절대 점수를 매기기 애매한 경우(예: "4.0점 vs 4.2점"은 해석이 모호하지만 "100개 중 신규 프롬프트 우세 62개, 기존 우세 21개, 동점 17개"는 해석하기 쉽다) 유용하며, 프롬프트 A/B 비교·모델 비교·검색 방식 비교에 적합하다.

```json
{"preference": "B", "reason": "일정 변경을 확인했고 다음 행동인 시간대 조율까지 안내했다."}
```

[공통 원칙에서 말한 위치 편향](overview.md#llm-judge를-믿을-수-없게-만드는-편향들)을 줄이기 위해 LangSmith는 Pairwise 평가에서 A/B 순서 무작위화를 지원한다 — 일부 사례는 A=기존/B=신규, 다른 사례는 A=신규/B=기존으로 배치한다.

# 사람 평가와 Annotation Queue

LLM Judge가 모든 사례를 신뢰성 있게 평가하지는 못한다. 다음 사례는 사람이 직접 검토해야 한다: Judge 점수가 기준선 근처인 사례, Judge가 `UNKNOWN`을 반환한 사례, 여러 Evaluator 판정이 충돌한 사례, 신구 버전 차이가 작은 사례, 중요 고객/고위험 사례, 부정적 피드백을 받은 사례, 새로운 오류 유형.

* **Single-run Annotation Queue** — 실행 결과 하나를 "사용 가능 / 수정 필요 / 사용 불가"처럼 검토.
* **Pairwise Annotation Queue** — 두 결과를 사람이 "A가 더 좋음 / B가 더 좋음 / 차이 없음"으로 직접 비교.

사람 라벨은 이후 LLM Judge 성능 측정, Judge 프롬프트 개선, few-shot 예시 생성, 평가 기준의 모호한 부분 수정, 회귀 평가셋 구축, 새로운 실패 taxonomy 발견에 쓰인다.

# 사람 피드백으로 Judge 개선하기

LLM Judge도 하나의 LLM 애플리케이션이므로 그 자체를 평가·개선해야 한다.

```text
사람이 평가한 데이터
→ Judge가 같은 데이터를 평가
→ 사람과 Judge 결과 비교
→ 불일치 사례 분석
→ Judge 프롬프트 수정
→ 다시 평가
```

## 불일치 사례 예시

```text
사용자 요청: 면접 참석이 가능하지만 금요일 오후만 가능하다고 답장해줘.
AI 답변: 금요일 오전 10시에 참석하겠습니다.

사람 평가: FAIL (오후 조건 위반, 오전 10시를 임의로 확정)
Judge 평가: PASS (참석 의사를 분명히 전달했다는 이유)
```

Judge가 사용자의 시간 조건보다 참석 의사를 더 중요하게 본 경우다. Judge 프롬프트에 "사용자가 명시한 날짜·시간 조건을 위반한 경우, 다른 표현이 자연스럽더라도 반드시 FAIL로 평가한다"를 추가하거나, 이 사례를 few-shot 예제로 넣어 교정한다.

## Judge 검증 지표

PASS/FAIL 평가기는 Accuracy, Precision, Recall, F1, Specificity, Balanced Accuracy, Confusion Matrix로 검증한다. 실패 사례가 적은 데이터에서는 **Accuracy만 보면 안 된다** — 실제 실패율이 10%인데 Judge가 전부 PASS 처리하면 정확도는 90%지만 실패 탐지 능력은 0이다. 실제 실패 중 얼마나 발견했는지(Recall)와 Judge가 실패라 한 것이 얼마나 정확한지(Precision)를 함께 봐야 한다.

Judge 검증 데이터는 PASS/FAIL 균형, 쉬운 사례와 경계 사례 혼합, 특정 오류 유형 편중 방지, Judge가 자주 틀리는 사례 포함, 그리고 [공통 원칙의 held-out 평가셋](overview.md#좋은-judge를-설계하는-원칙) 원칙대로 Judge 수정에 쓰지 않은 데이터를 확보하는 것이 좋다.

# Online Evaluation

Offline Evaluation은 배포 전 고정 데이터셋으로만 검증하지만, 실제 사용자는 데이터셋에 없던 요청을 입력한다. Online Evaluation은 실제 서비스 trace에 평가기를 적용한다.

```text
실제 사용자 요청 → LLM 애플리케이션 실행 → Trace 저장
→ Online Evaluator 실행 → 낮은 점수/특정 오류 탐지 → 사람 검토
```

발견된 새 오류는 다음 루프로 Offline Dataset에 반영된다.

```text
운영 실패 → 사람 검토 → 기준 답안 작성 → Offline Dataset 추가 → 다음 버전의 회귀 테스트
```

모든 운영 요청에 LLM Judge를 실행하면 비용·지연시간이 늘어나므로, 전체 중 일부 샘플링, 중요 고객 요청만, 특정 기능만, 규칙 기반 필터를 통과 못한 trace만, 사용자 불만 요청만, 배포 직후 일정 기간만 비율을 높이는 식으로 샘플링 전략을 쓴다. Online Evaluation의 목적은 품질을 완벽히 증명하는 것이 아니라 **새로운 실패 유형 발견, 품질 저하 탐지, 변경 후 이상 징후 확인, 사용자 분포 변화 발견, Offline Dataset에 추가할 사례 수집**이다.

# Trace와 평가의 연결

LangSmith는 최종 답변뿐 아니라 실행 trace 전체와 평가 결과를 연결할 수 있다. RAG 시스템의 잘못된 답변은 검색 쿼리 오류, 관련 없는 검색 문서, 프롬프트 누락, LLM의 문서 무시, 후처리 손상 등 여러 원인이 있을 수 있어 최종 답변만으로는 원인을 구분하기 어렵다. 그래서 단계별 Evaluator를 둘 수 있다.

```text
Retriever relevance evaluator   → 검색 문서가 질문과 관련 있는가
Context sufficiency evaluator   → 검색 문서만으로 답할 수 있는가
Groundedness evaluator          → 답변이 검색 문서에 근거하는가
Answer relevance evaluator      → 최종 답변이 질문에 직접 답하는가
```

이 구조는 최종 점수 확인에 그치지 않고 **시스템의 어느 단계에서 실패했는지** 찾는 데 유용하다.

# 전체 평가 프로세스 (8단계)

```text
1. 실제 성공 조건 정의 (요청 충족, 근거 유지, 형식 준수, 응답시간 기준)
2. 평가 데이터셋 구성 (일반/경계/과거 실패/중요 고객/정보 부족 사례)
3. 평가 대상 실행 (기존/신규 프롬프트, 모델, RAG 설정)
4. 여러 Evaluator 적용 (코드, LLM Judge, 기준 답안, Pairwise)
5. Experiment 비교 (평균, 항목별 점수, 실패 사례, 비용, 지연시간, 토큰)
6. 사람 검토 (Judge 경계/오판 가능 사례, 중요 실패, A/B 유사 사례)
7. Judge 검증 및 개선 (사람 라벨과 비교 → FP/FN 분석 → Rubric·few-shot 수정 → 재검증)
8. 배포 후 Online Evaluation (실제 trace → 자동 평가 → 신규 실패 탐지 → Dataset 추가)
```

전체 루프:

```text
Dataset → Experiment → Evaluators → 사람 검토 → 프롬프트·모델 개선
→ 배포 → Online Evaluation → 신규 실패를 Dataset에 추가 → (반복)
```

# 핵심 요약

LangSmith는 단순히 LLM Judge를 실행하는 도구가 아니라, **평가 데이터셋에 여러 버전을 실행하고 코드·LLM Judge·Pairwise·사람 평가를 적용해 비교한 뒤, 배포 후 실제 trace에서 발견한 실패를 다시 평가 데이터셋과 개선 과정에 반영하는 플랫폼**이다. 핵심 구성요소는 Dataset, Target, Evaluator, Experiment, Annotation Queue, Online Evaluation 여섯 가지다.

다만 LangSmith 자체가 좋은 평가 기준을 자동으로 만들어주지는 않는다 — 무엇이 좋은 결과인지, 어떤 오류가 치명적인지, 평가 데이터가 실제 사용자를 대표하는지, 무엇을 코드로/무엇을 LLM Judge로 평가할지, Judge를 얼마나 신뢰할지는 여전히 개발팀이 직접 정의해야 한다. [공통 원칙](overview.md#llm-judge를-믿을-수-없게-만드는-편향들)에서 다룬 위치 편향·길이 편향·자기 계열 선호 같은 Judge의 한계도 그대로 적용된다.

# 원본 공식 링크

* [Evaluation 개요](https://docs.langchain.com/langsmith/evaluation)
* [Evaluation Quickstart](https://docs.langchain.com/langsmith/evaluation-quickstart)
* [LLM-as-a-Judge](https://docs.langchain.com/langsmith/llm-as-judge)
* [LLM-as-a-Judge SDK](https://docs.langchain.com/langsmith/llm-as-judge-sdk)
* [Pairwise Evaluation](https://docs.langchain.com/langsmith/evaluate-pairwise)
* [Annotation Queues](https://docs.langchain.com/langsmith/annotation-queues)
* [Improve LLM-as-a-Judge Evaluators Using Human Feedback](https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback)
* [Audit Evaluator Scores](https://docs.langchain.com/langsmith/audit-evaluator-scores)
* [Create Few-shot Evaluators](https://docs.langchain.com/langsmith/create-few-shot-evaluators)
* [Online Evaluations with LLM-as-a-Judge](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)

원본 문서 작성 시점(2026-08)에 웹 조회로 공식 페이지 최신 문구를 재대조하지 못했다는 메모가 있었다 — 링크가 가리키는 내용이 실제 공식 문서와 다르면 갱신이 필요하다.
