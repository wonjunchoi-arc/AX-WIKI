# LangSmith의 LLM 평가 체계

> 이 문서는 LangSmith 공식 문서를 바탕으로, LLM 애플리케이션의 평가를 어떻게 설계하고 운영하는지 정리한 위키 문서다.
> 핵심은 **평가 데이터셋, 실행 결과, 자동 평가기, 사람 검토, 운영 모니터링을 하나의 반복 가능한 흐름으로 연결하는 것**이다.

---

## 1. LangSmith는 무엇인가

LangSmith는 LLM 애플리케이션을 개발하고 운영할 때 다음을 지원하는 플랫폼이다.

* LLM 호출과 Agent 실행 과정 추적
* 프롬프트·모델 버전별 실험
* 평가 데이터셋 관리
* 코드 기반 평가
* LLM-as-a-Judge 평가
* 두 버전 간 Pairwise 평가
* 사람 검토와 라벨링
* 배포 후 실제 요청에 대한 온라인 평가

LangSmith의 평가 기능은 특정 모델의 성능만 측정하는 벤치마크라기보다, **내가 만든 LLM 애플리케이션이 실제 제품 요구사항을 얼마나 잘 만족하는지 지속적으로 확인하기 위한 시스템**에 가깝다.

예를 들어 고객 문의에 답하는 AI를 운영한다고 하자.

```text
사용자 질문
→ 관련 문서 검색
→ LLM 답변 생성
→ 답변 반환
```

개발자는 다음을 알고 싶을 수 있다.

* 질문에 직접 답했는가
* 검색한 자료를 정확히 사용했는가
* 자료에 없는 내용을 만들지 않았는가
* 답변이 지나치게 길지 않은가
* 새로운 프롬프트가 기존 프롬프트보다 나은가
* 배포 후 특정 유형의 질문에서 품질이 떨어지고 있지 않은가

LangSmith는 이러한 질문을 데이터셋과 평가기로 구조화하고, 실험과 운영 결과를 연결해 관리한다.

---

# 2. LangSmith 평가의 기본 구성요소

LangSmith의 평가 구조는 크게 다음 네 가지로 이해할 수 있다.

```text
Dataset
→ Target
→ Evaluators
→ Experiment
```

## 2.1 Dataset

평가에 사용할 입력 사례들의 모음이다.

예를 들어 이메일 답장을 생성하는 AI라면 다음과 같은 사례를 데이터셋에 넣을 수 있다.

```text
사례 1: 회의 일정 변경 요청
사례 2: 견적서 재요청
사례 3: 제안 거절
사례 4: 불만 고객에게 사과
사례 5: 정보가 부족한 요청
```

각 사례에는 보통 다음 데이터가 들어간다.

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

`reference_outputs`는 반드시 완성된 정답 문장일 필요는 없다.

다음과 같은 형태도 가능하다.

* 기대되는 정답
* 포함해야 하는 핵심 정보
* 사용 가능한 근거 문서
* 올바른 분류 라벨
* 허용되는 행동
* 금지되는 행동

즉, 자연어 생성 작업에서도 하나의 정답 문장을 강제하지 않고 **평가에 필요한 기준 정보만 저장할 수 있다.**

### 데이터셋을 만드는 방법

LangSmith에서는 평가 데이터를 다음 출처에서 만들 수 있다.

* 사람이 직접 작성한 테스트 사례
* 실제 운영 중 저장된 trace
* 사용자가 낮은 평가를 남긴 사례
* 과거 장애 또는 실패 사례
* 합성 데이터
* 전문가가 라벨링한 사례

초기에는 소규모 데이터셋으로 시작하고, 실제 운영에서 새로운 실패가 발견될 때마다 추가하는 방식이 적합하다.

### 공식 문서

* LangSmith Evaluation 개요
  [https://docs.langchain.com/langsmith/evaluation](https://docs.langchain.com/langsmith/evaluation)

* Evaluation Quickstart
  [https://docs.langchain.com/langsmith/evaluation-quickstart](https://docs.langchain.com/langsmith/evaluation-quickstart)

---

## 2.2 Target

Target은 평가하려는 대상이다.

다음과 같은 것이 Target이 될 수 있다.

* 하나의 프롬프트
* 단일 LLM 호출
* RAG 파이프라인
* Tool Calling Agent
* 멀티에이전트 시스템
* 전체 서비스 API

간단한 예시는 다음과 같다.

```python
def generate_reply(inputs: dict) -> dict:
    email = inputs["email"]

    response = llm.invoke(
        f"""
        다음 이메일에 정중하게 답장하세요.

        이메일:
        {email}
        """
    )

    return {"reply": response.content}
```

LangSmith는 이 함수를 평가 데이터셋의 모든 사례에 실행하고 결과를 수집한다.

RAG 시스템이라면 Target 내부에 다음 전체 과정이 포함될 수 있다.

```text
질문 입력
→ 검색 쿼리 생성
→ 문서 검색
→ 컨텍스트 조립
→ 답변 생성
```

따라서 최종 답변뿐 아니라 검색 결과, Tool 호출, 중간 단계까지 trace로 확인할 수 있다.

---

## 2.3 Evaluator

Evaluator는 Target의 결과를 채점하는 평가기다.

LangSmith에서는 평가 방식을 대체로 다음과 같이 나눌 수 있다.

* 코드 기반 평가
* LLM-as-a-Judge
* 기준 답안 기반 평가
* Pairwise 평가
* 사람 평가

한 애플리케이션에 여러 Evaluator를 동시에 적용할 수 있다.

예를 들어 이메일 답장 서비스에는 다음 평가기를 둘 수 있다.

```text
Evaluator 1
답장이 비어 있지 않은가?

Evaluator 2
300자를 넘지 않는가?

Evaluator 3
상대방의 요청에 직접 답했는가?

Evaluator 4
원문에 없는 일정이나 약속을 만들지 않았는가?

Evaluator 5
업무 이메일에 적합한 문체인가?
```

구조와 길이는 코드로 확인하고, 의미적 적절성은 LLM Judge로 판단할 수 있다.

---

## 2.4 Experiment

Experiment는 하나의 Target을 특정 데이터셋 전체에 실행한 결과다.

예를 들면 다음과 같다.

```text
Experiment A
- prompt_v1
- model_A
- temperature 0.2

Experiment B
- prompt_v2
- model_A
- temperature 0.2
```

같은 데이터셋에 두 버전을 실행하면 다음을 비교할 수 있다.

* 평가 항목별 평균 점수
* 실패한 사례
* 버전별 비용
* 응답 시간
* 토큰 사용량
* 특정 데이터 유형에서의 성능
* 기존보다 좋아진 사례와 나빠진 사례

중요한 점은 평균 점수만 비교하는 것이 아니다.

예를 들어 전체 평균은 높아졌지만 일정 변경 요청에서 오류가 증가할 수 있다. LangSmith에서는 개별 사례와 trace를 열어 어떤 조건에서 회귀가 생겼는지 확인할 수 있다.

---

# 3. Offline Evaluation

Offline Evaluation은 배포 전에 고정된 데이터셋으로 수행하는 평가다.

주요 목적은 다음과 같다.

* 프롬프트 버전 비교
* 모델 비교
* RAG 검색 방식 비교
* Agent 로직 변경 검증
* 회귀 테스트
* 배포 전 품질 게이트

예를 들어 요약 AI를 개선한다고 하자.

## 기존 프롬프트

```text
다음 글을 요약하세요.
```

## 변경 프롬프트

```text
다음 글을 세 문장 이내로 요약하세요.
핵심 숫자와 결론을 유지하고,
원문에 없는 내용을 추가하지 마세요.
```

두 프롬프트를 같은 기사 100개에 실행한다.

```text
Dataset: 기사 100개

Experiment A: 기존 프롬프트
Experiment B: 변경 프롬프트
```

다음 Evaluator를 적용한다.

* 세 문장 이하인지
* 핵심 내용을 포함했는지
* 숫자가 정확한지
* 원문에 없는 내용을 만들지 않았는지
* 표현이 자연스러운지

그 결과를 보고 새 버전의 배포 여부를 결정한다.

## Offline 평가에서 고정해야 할 조건

프롬프트의 효과만 비교하려면 가급적 다음 조건을 고정해야 한다.

* 평가 데이터셋
* 모델
* 모델 버전
* temperature
* 기타 생성 파라미터
* Evaluator
* Judge 모델
* Judge 프롬프트

프롬프트와 모델을 동시에 변경하면 무엇 때문에 결과가 달라졌는지 구분하기 어렵다.

### 공식 문서

[https://docs.langchain.com/langsmith/evaluation](https://docs.langchain.com/langsmith/evaluation)

---

# 4. 코드 기반 Evaluator

명확한 규칙으로 판단 가능한 항목은 LLM Judge보다 코드 평가가 적합하다.

예를 들어 고객 문의 분류 시스템이 다음 JSON을 반환해야 한다고 하자.

```json
{
  "category": "refund",
  "priority": "high"
}
```

코드로 다음을 검사할 수 있다.

* JSON 파싱이 가능한가
* 필수 키가 존재하는가
* 허용된 category인가
* priority 값이 지정된 enum 안에 있는가

```python
ALLOWED_CATEGORIES = {
    "refund",
    "exchange",
    "delivery",
    "account"
}

ALLOWED_PRIORITIES = {
    "low",
    "medium",
    "high"
}


def validate_output(outputs: dict) -> dict:
    category = outputs.get("category")
    priority = outputs.get("priority")

    passed = (
        category in ALLOWED_CATEGORIES
        and priority in ALLOWED_PRIORITIES
    )

    return {
        "key": "schema_validity",
        "score": int(passed)
    }
```

코드 평가의 장점은 다음과 같다.

* 실행 비용이 낮음
* 빠름
* 같은 입력에 항상 같은 결과
* 판단 근거가 명확함
* 회귀 테스트에 적합함

따라서 JSON 구조, 길이, 필수값, 타입, 값 범위처럼 코드로 정확히 정의할 수 있는 항목을 LLM Judge에게 맡길 필요는 없다.

---

# 5. LLM-as-a-Judge

LLM-as-a-Judge는 다른 LLM을 이용해 애플리케이션의 출력을 평가하는 방식이다.

다음처럼 코드로 판단하기 어려운 문제에 적합하다.

* 질문에 제대로 답했는가
* 답변이 근거 문서와 일치하는가
* 불필요하게 장황하지 않은가
* 사용자의 요청을 정확히 반영했는가
* 문체가 상황에 적절한가
* 두 답변 중 어느 것이 더 좋은가

---

## 5.1 쉬운 예시

사용자의 요청:

```text
회의는 참석할 수 있지만 오후 3시 이후만 가능하다고 답장해줘.
```

AI 답변:

```text
안녕하세요.

회의 참석 가능합니다.
오후 3시 이후 가능한 시간으로 조율해 주시면 감사하겠습니다.

감사합니다.
```

Judge에게 다음을 제공한다.

```text
사용자 요청
AI 답변
평가 기준
```

평가 기준:

```text
PASS:
- 회의 참석이 가능하다고 답한다.
- 오후 3시 이후라는 제한을 포함한다.
- 사용자가 말하지 않은 날짜나 시간을 임의로 확정하지 않는다.

FAIL:
- 참석 여부를 잘못 표현한다.
- 오후 3시 이후라는 조건을 누락한다.
- 특정 시간을 임의로 확정한다.
```

Judge 출력:

```json
{
  "verdict": "PASS",
  "reason": "회의 참석 가능 여부와 오후 3시 이후라는 제한을 모두 반영했다."
}
```

---

## 5.2 Reference-free 평가

정답 답변이 없어도 입력과 출력만으로 평가할 수 있다.

예:

```text
입력:
사용자의 이메일

출력:
AI가 생성한 답장

평가:
사용자의 요청에 직접 답했는가?
```

이는 여러 표현이 모두 정답일 수 있는 생성 작업에 적합하다.

---

## 5.3 Reference-based 평가

사람이 작성한 정답이나 기대 기준을 함께 제공한다.

```text
입력:
고객의 질문

AI 출력:
생성된 답변

Reference:
환불은 상품 수령 후 7일 이내에 가능하며,
사용한 상품은 환불할 수 없음
```

Judge는 AI 답변이 Reference의 핵심 정책을 정확히 반영했는지 평가한다.

RAG에서는 Reference 대신 검색된 문서를 근거로 제공할 수도 있다.

---

## 5.4 좋은 Judge 기준

다음과 같은 Judge는 너무 모호하다.

```text
이 답변이 좋은지 1~5점으로 평가하세요.
```

평가 결과가 낮아도 무엇이 문제인지 알기 어렵다.

더 좋은 방식은 평가 축을 구체적으로 나누는 것이다.

```text
- 사용자의 요청에 직접 답했는가
- 입력에 없는 정보를 만들지 않았는가
- 필요한 다음 행동을 안내했는가
- 문체가 정중한가
```

또한 평가기마다 하나의 분명한 목적을 부여하는 것이 좋다.

```text
Evaluator 1: 요청 충족
Evaluator 2: 근거 준수
Evaluator 3: 문체 적합성
Evaluator 4: 간결성
```

물리적으로 LLM을 네 번 호출할 필요는 없지만, 출력 결과에서는 각 평가 축이 독립적으로 구분되어야 한다.

### 공식 문서

* LLM-as-a-Judge
  [https://docs.langchain.com/langsmith/llm-as-judge](https://docs.langchain.com/langsmith/llm-as-judge)

* SDK를 이용한 LLM-as-a-Judge
  [https://docs.langchain.com/langsmith/llm-as-judge-sdk](https://docs.langchain.com/langsmith/llm-as-judge-sdk)

---

# 6. Pairwise Evaluation

Pairwise Evaluation은 두 결과를 직접 비교하는 평가 방식이다.

각 답변에 절대적인 점수를 주기 어려운 경우 유용하다.

예를 들어 같은 이메일에 대해 두 프롬프트가 다음 답변을 만들었다고 하자.

## 답변 A

```text
월요일에 가능합니다.
```

## 답변 B

```text
안녕하세요.

일정 변경 요청 확인했습니다.
다음 주 월요일 참석 가능합니다.
가능한 시간대를 알려주시면 일정에 맞추겠습니다.

감사합니다.
```

Judge에게 다음을 묻는다.

```text
사용자의 요청을 더 정확하고 정중하게 처리한 답변을 선택하세요.

A
B
TIE
```

결과:

```json
{
  "preference": "B",
  "reason": "일정 변경을 확인했고 다음 행동인 시간대 조율까지 안내했다."
}
```

---

## 6.1 Pairwise 평가가 유용한 이유

절대평가에서는 다음 차이가 모호할 수 있다.

```text
답변 A: 4.0점
답변 B: 4.2점
```

반면 Pairwise 결과는 해석하기 쉽다.

```text
총 100개 사례

기존 프롬프트 우세: 21개
신규 프롬프트 우세: 62개
동점: 17개
```

프롬프트 A/B 비교, 모델 비교, 검색 방식 비교에 유용하다.

---

## 6.2 위치 편향

Judge는 첫 번째 또는 두 번째에 배치된 답변을 더 선호할 수 있다.

이를 줄이기 위해 A와 B의 순서를 무작위화해야 한다.

```text
일부 사례:
A = 기존
B = 신규

다른 사례:
A = 신규
B = 기존
```

LangSmith는 Pairwise 평가에서 이러한 순서 무작위화를 지원한다.

### 공식 문서

[https://docs.langchain.com/langsmith/evaluate-pairwise](https://docs.langchain.com/langsmith/evaluate-pairwise)

---

# 7. 사람 평가와 Annotation Queue

LLM Judge가 모든 사례를 신뢰성 있게 평가하는 것은 아니다.

다음 사례는 사람이 직접 검토할 필요가 있다.

* Judge 점수가 기준선 근처인 사례
* Judge가 `UNKNOWN`을 반환한 사례
* 여러 Evaluator의 판정이 충돌한 사례
* 기존 버전과 신규 버전의 차이가 작은 사례
* 중요한 고객이나 위험도가 높은 사례
* 사용자에게 부정적인 피드백을 받은 사례
* 기존에 없던 새로운 오류 유형

LangSmith의 Annotation Queue는 이러한 실행 결과를 사람에게 전달해 검토할 수 있도록 한다.

---

## 7.1 Single-run Annotation Queue

하나의 실행 결과를 평가한다.

예:

```text
입력:
고객 문의

출력:
AI 답변

평가 항목:
- 사용 가능
- 수정 필요
- 사용 불가
```

---

## 7.2 Pairwise Annotation Queue

두 결과를 사람이 직접 비교한다.

```text
프롬프트 A 결과
vs
프롬프트 B 결과
```

검토자는 다음 중 하나를 선택한다.

```text
A가 더 좋음
B가 더 좋음
차이 없음
```

---

## 7.3 사람 라벨의 활용

사람이 작성한 평가 결과는 다음에 사용된다.

* LLM Judge 성능 측정
* Judge 프롬프트 개선
* few-shot 예시 생성
* 평가 기준의 모호한 부분 수정
* 회귀 평가셋 구축
* 새로운 실패 taxonomy 발견

### 공식 문서

[https://docs.langchain.com/langsmith/annotation-queues](https://docs.langchain.com/langsmith/annotation-queues)

---

# 8. 사람 피드백으로 Judge 개선하기

LLM Judge도 하나의 LLM 애플리케이션이다.

따라서 Judge 자체도 평가하고 개선해야 한다.

전체 흐름은 다음과 같다.

```text
사람이 평가한 데이터
→ Judge가 같은 데이터를 평가
→ 사람과 Judge 결과 비교
→ 불일치 사례 분석
→ Judge 프롬프트 수정
→ 다시 평가
```

---

## 8.1 예시

사용자의 요청:

```text
면접 참석이 가능하지만 금요일 오후만 가능하다고 답장해줘.
```

AI 답변:

```text
금요일 오전 10시에 참석하겠습니다.
```

사람 평가:

```text
FAIL

이유:
오후라는 조건을 위반했고 오전 10시를 임의로 확정했다.
```

Judge 평가:

```text
PASS

이유:
면접 참석 의사를 분명히 전달했다.
```

이 경우 Judge는 사용자의 시간 조건보다 참석 의사를 더 중요하게 본 것이다.

Judge 프롬프트를 다음과 같이 수정할 수 있다.

```text
사용자가 명시한 날짜와 시간 조건을 위반한 경우,
다른 표현이 자연스럽더라도 반드시 FAIL로 평가한다.
```

또는 이 사례를 few-shot 예제로 추가한다.

---

## 8.2 Judge 검증 지표

PASS/FAIL 평가기라면 다음을 확인할 수 있다.

* Accuracy
* Precision
* Recall
* F1
* Specificity
* Balanced Accuracy
* Confusion Matrix

실패 사례가 적은 데이터에서는 Accuracy만 보면 안 된다.

예를 들어 실제 실패율이 10%인데 Judge가 모든 응답을 PASS 처리하면 정확도는 90%지만 실패 탐지 능력은 전혀 없다.

따라서 실제 실패 중 얼마나 발견했는지를 나타내는 Recall과, Judge가 실패라고 한 결과가 얼마나 정확한지를 나타내는 Precision을 함께 봐야 한다.

---

## 8.3 평가 데이터 구성

Judge 검증 데이터는 다음 조건을 만족하는 것이 좋다.

* PASS와 FAIL이 어느 정도 균형을 이룸
* 쉬운 사례와 경계 사례가 모두 포함됨
* 하나의 오류 유형에 치우치지 않음
* Judge가 자주 틀리는 사례가 포함됨
* Judge 수정에 사용하지 않은 held-out 데이터가 존재함

LangSmith 공식 문서는 사람 라벨을 바탕으로 Judge를 개선하는 초기 단계에서 다양하고 균형 잡힌 사례로 시작하도록 안내한다.

### 공식 문서

* 사람 피드백으로 Judge 개선
  [https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback](https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback)

* Evaluator 점수 감사
  [https://docs.langchain.com/langsmith/audit-evaluator-scores](https://docs.langchain.com/langsmith/audit-evaluator-scores)

* Few-shot Evaluator 생성
  [https://docs.langchain.com/langsmith/create-few-shot-evaluators](https://docs.langchain.com/langsmith/create-few-shot-evaluators)

---

# 9. Online Evaluation

Offline Evaluation은 배포 전 고정된 데이터셋으로 수행한다.

그러나 실제 사용자는 평가 데이터셋에 없던 요청을 입력한다. 따라서 배포 후에도 실제 운영 결과를 평가해야 한다.

LangSmith의 Online Evaluation은 실제 서비스 trace에 평가기를 적용하는 방식이다.

```text
실제 사용자 요청
→ LLM 애플리케이션 실행
→ Trace 저장
→ Online Evaluator 실행
→ 낮은 점수 또는 특정 오류 탐지
→ 사람 검토
```

---

## 9.1 쉬운 예시

고객 문의 AI를 운영하고 있다고 하자.

운영 중 다음 trace가 저장된다.

```text
질문:
해외에서 구매한 상품도 국내 매장에서 환불할 수 있나요?

AI 답변:
구매 후 7일 이내라면 국내 어느 매장에서나 환불할 수 있습니다.
```

Online Judge가 다음과 같이 평가한다.

```json
{
  "groundedness": "FAIL",
  "reason": "제공된 정책 문서에 해외 구매 상품의 국내 환불 가능 여부가 없다."
}
```

해당 사례는 사람 검토 대상으로 보내고, 실제 정책을 확인한다.

새로운 오류라면 데이터셋에 추가한다.

```text
운영 실패
→ 사람 검토
→ 기준 답안 작성
→ Offline Dataset 추가
→ 다음 프롬프트 버전의 회귀 테스트
```

---

## 9.2 모든 요청을 평가해야 하는가

LLM Judge를 모든 운영 요청에 실행하면 비용과 지연시간이 증가할 수 있다.

따라서 다음 전략을 사용할 수 있다.

* 전체 요청 중 일부만 샘플링
* 중요한 고객 요청만 평가
* 특정 문항이나 기능만 평가
* 규칙 기반 필터를 통과하지 못한 trace만 평가
* 사용자 불만이 발생한 요청만 평가
* 배포 직후 일정 기간 평가 비율을 높임

---

## 9.3 Online 평가의 역할

Online Evaluation의 목적은 전체 품질을 완벽하게 증명하는 것이 아니다.

주요 목적은 다음과 같다.

* 새로운 실패 유형 발견
* 특정 입력 유형에서의 품질 저하 탐지
* 모델 또는 프롬프트 변경 후 이상 징후 확인
* 실제 사용자 분포 변화 발견
* Offline Dataset에 추가할 사례 수집

### 공식 문서

[https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)

---

# 10. Trace와 평가의 연결

LangSmith의 중요한 특징은 최종 답변만 평가하는 것이 아니라 실행 trace와 평가 결과를 연결할 수 있다는 점이다.

RAG 시스템에서 잘못된 답변이 생성되었다고 하자.

원인은 여러 가지일 수 있다.

```text
검색 쿼리가 잘못됨
검색 문서가 관련 없음
올바른 문서를 찾았지만 프롬프트에 누락됨
LLM이 문서를 무시함
후처리 과정에서 답변이 손상됨
```

최종 답변만 보면 원인을 구분하기 어렵다.

Trace를 확인하면 다음 전체 흐름을 볼 수 있다.

```text
사용자 질문
→ 생성된 검색 쿼리
→ 검색 결과
→ 선택된 컨텍스트
→ LLM 입력
→ LLM 출력
→ 후처리 결과
```

따라서 다음과 같이 단계별 Evaluator를 구성할 수 있다.

```text
Retriever relevance evaluator
→ 검색 문서가 질문과 관련 있는가

Context sufficiency evaluator
→ 검색 문서만으로 질문에 답할 수 있는가

Groundedness evaluator
→ 답변이 검색 문서에 근거하는가

Answer relevance evaluator
→ 최종 답변이 질문에 직접 답하는가
```

이러한 구조는 최종 점수를 확인하는 데서 끝나지 않고, **시스템의 어느 단계에서 실패했는지 찾는 데 유용하다.**

---

# 11. LangSmith의 전체 평가 프로세스

LangSmith를 이용한 현실적인 평가 흐름은 다음과 같다.

## 1단계: 실제 성공 조건 정의

```text
사용자 요청을 충족해야 함
근거 없는 내용을 만들면 안 됨
출력 형식을 지켜야 함
응답 시간이 일정 기준을 넘으면 안 됨
```

## 2단계: 평가 데이터셋 구성

```text
일반 사례
경계 사례
과거 실패 사례
중요 고객 시나리오
정보가 부족한 사례
```

## 3단계: 평가 대상 실행

```text
기존 프롬프트
신규 프롬프트
서로 다른 모델
서로 다른 RAG 설정
```

## 4단계: 여러 Evaluator 적용

```text
코드 기반 평가
LLM Judge
기준 답안 평가
Pairwise 평가
```

## 5단계: Experiment 비교

```text
전체 평균
평가 항목별 점수
실패 사례
비용
지연시간
토큰 사용량
```

## 6단계: 사람 검토

```text
Judge 경계 사례
Judge 오판 가능 사례
중요한 실패
A/B 결과가 비슷한 사례
```

## 7단계: Judge 검증 및 개선

```text
사람 라벨과 Judge 비교
→ False Positive·False Negative 분석
→ Rubric·few-shot 수정
→ 재검증
```

## 8단계: 배포 후 Online Evaluation

```text
실제 trace 수집
→ 자동 평가
→ 새로운 실패 탐지
→ Dataset 추가
```

전체 루프는 다음과 같다.

```text
Dataset
→ Experiment
→ Evaluators
→ 사람 검토
→ 프롬프트·모델 개선
→ 배포
→ Online Evaluation
→ 신규 실패를 Dataset에 추가
```

---

# 12. LangSmith의 핵심 장점

## 평가 데이터를 체계적으로 관리할 수 있다

운영 실패, 사람이 작성한 테스트, 합성 데이터와 기준 답안을 하나의 Dataset으로 관리할 수 있다.

## 프롬프트와 모델 버전을 비교할 수 있다

동일한 데이터셋에서 여러 Experiment를 실행하고 결과를 비교할 수 있다.

## 자동 평가와 사람 평가를 연결할 수 있다

LLM Judge가 애매하거나 잘못 판단한 사례를 사람이 검토하고, 사람 피드백으로 Judge를 개선할 수 있다.

## 배포 전과 배포 후 평가를 연결할 수 있다

Offline Evaluation에서 발견하지 못한 운영 실패를 Online Evaluation으로 찾고 다시 평가셋에 추가할 수 있다.

## Trace를 통해 실패 원인을 추적할 수 있다

최종 답변뿐 아니라 검색·도구 호출·중간 LLM 호출까지 확인할 수 있다.

---

# 13. 주의할 점

LangSmith를 사용한다고 좋은 평가 기준이 자동으로 만들어지는 것은 아니다.

LangSmith는 평가 체계를 실행하고 관리하는 도구다. 다음은 여전히 개발팀이 직접 정의해야 한다.

* 제품에서 좋은 결과가 무엇인지
* 어떤 오류가 치명적인지
* 평가 데이터가 실제 사용자를 대표하는지
* 어떤 항목을 코드로 평가할지
* 어떤 항목에 LLM Judge가 필요한지
* 사람 검토가 필요한 기준
* Judge를 어느 정도 신뢰할 수 있는지

또한 LLM Judge에는 다음 문제가 있을 수 있다.

* 위치 편향
* 긴 답변 선호
* 문체가 좋은 답변 선호
* 자기 모델 계열의 답변 선호
* 평가 프롬프트에 따른 점수 변화
* 같은 입력에 대한 판정 변동
* 근거가 부족한데도 강제로 판정

따라서 다음 원칙이 필요하다.

```text
명확한 Rubric 사용
평가 축 분리
PASS·FAIL·UNKNOWN 기준 정의
사람 라벨과 비교
Pairwise 순서 무작위화
Held-out 평가셋 사용
Judge 버전 관리
정기적인 사람 감사
```

---

# 14. 핵심 요약

LangSmith의 평가 체계는 다음 한 문장으로 정리할 수 있다.

> **평가 데이터셋에 LLM 애플리케이션의 여러 버전을 실행하고, 코드·LLM Judge·Pairwise·사람 평가를 적용해 비교한 뒤, 배포 후 실제 trace에서 발견한 실패를 다시 평가 데이터셋과 개선 과정에 반영하는 플랫폼이다.**

핵심 구성은 다음과 같다.

```text
Dataset
평가할 대표 입력과 기준 정보

Target
평가하려는 프롬프트 또는 LLM 애플리케이션

Evaluator
코드, LLM Judge, Pairwise, 사람 평가

Experiment
특정 버전을 데이터셋 전체에 실행한 결과

Annotation Queue
사람이 결과와 Judge 판정을 검토하는 공간

Online Evaluation
실제 운영 trace의 품질을 지속적으로 평가
```

가장 중요한 점은 LangSmith가 단순히 LLM Judge를 실행하는 도구가 아니라는 것이다.

```text
배포 전 평가
→ 버전 비교
→ 사람 검증
→ 배포
→ 운영 평가
→ 실패 사례 수집
→ 데이터셋 확장
→ 다음 버전 평가
```

이 전체 반복 과정을 관리하는 것이 LangSmith의 핵심이다.

---

# 원본 공식 링크

## 평가 개요

* Evaluation
  [https://docs.langchain.com/langsmith/evaluation](https://docs.langchain.com/langsmith/evaluation)

* Evaluation Quickstart
  [https://docs.langchain.com/langsmith/evaluation-quickstart](https://docs.langchain.com/langsmith/evaluation-quickstart)

## LLM-as-a-Judge

* LLM-as-a-Judge
  [https://docs.langchain.com/langsmith/llm-as-judge](https://docs.langchain.com/langsmith/llm-as-judge)

* LLM-as-a-Judge SDK
  [https://docs.langchain.com/langsmith/llm-as-judge-sdk](https://docs.langchain.com/langsmith/llm-as-judge-sdk)

## 버전 비교

* Pairwise Evaluation
  [https://docs.langchain.com/langsmith/evaluate-pairwise](https://docs.langchain.com/langsmith/evaluate-pairwise)

## 사람 평가

* Annotation Queues
  [https://docs.langchain.com/langsmith/annotation-queues](https://docs.langchain.com/langsmith/annotation-queues)

## Judge 검증과 개선

* Improve LLM-as-a-Judge Evaluators Using Human Feedback
  [https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback](https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback)

* Audit Evaluator Scores
  [https://docs.langchain.com/langsmith/audit-evaluator-scores](https://docs.langchain.com/langsmith/audit-evaluator-scores)

* Create Few-shot Evaluators
  [https://docs.langchain.com/langsmith/create-few-shot-evaluators](https://docs.langchain.com/langsmith/create-few-shot-evaluators)

## 운영 평가

* Online Evaluations with LLM-as-a-Judge
  [https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge](https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge)

참고로 공식 페이지를 다시 열어 최신 문구를 대조하려 했으나 현재 웹 조회가 일시적으로 실패했다. 위 링크와 정리는 이번 대화에서 확인한 LangSmith 공식 문서 구조를 기준으로 작성했으며, 위키에 저장할 때 각 링크의 최종 업데이트 날짜를 한 번 확인하는 것이 안전하다.
