# LLM Judge 평가 체계 설계

## Error Analysis 기반 NPD 설문 응답 평가 방법

## 1. 문서의 목적과 핵심 결론

이 문서는 LLM으로 가상 소비자의 NPD(New Product Development) 설문 응답을 생성하고, 프롬프트·모델·컨텍스트 변경 전후의 품질을 검증하기 위한 평가 체계를 설명한다.

NPD 설문 응답처럼 하나의 정답 문장이 존재하지 않는 생성 작업에서는 처음부터 다음과 같은 종합 점수만 만드는 것으로는 부족하다.

```text
전반적인 응답 품질을 1~5점으로 평가한다.
- 관련성
- 자연스러움
- 논리성
- 유용성
```

이 방식은 요약 점수는 만들 수 있지만, 실제 실패 원인과 프롬프트의 수정 방향을 찾기 어렵다. 더 실무적인 출발점은 다음과 같다.

> **제품 목표와 치명적 실패를 먼저 정의하고, 실제 생성 결과를 사람이 검토해 반복되는 실패를 발견한 뒤, 그 실패를 평가 가능한 기준으로 바꾼다.**

LLM Judge의 역할도 이 관점에서 정의해야 한다.

> **LLM Judge는 사람이 정의한 품질 기준에 따라 의미적 오류의 분류, 응답의 채점 또는 후보 간 선호 판단을 확률적으로 자동화하는 평가기이며, 그 신뢰성은 별도의 사람 라벨로 검증해야 한다.**

전체 평가 흐름은 다음과 같다.

```text
제품 목표와 치명적 실패 정의
→ 실제 생성 응답 수집
→ 사람이 Error Analysis 수행
→ 반복 오류를 Error Taxonomy로 분류
→ 오류별 atomic rubric 작성
→ 코드·Pointwise Judge·Pairwise Judge·통계·사람 평가로 구현
→ 별도 사람 라벨로 Judge 검증
→ Judge의 오판·편향·비결정성 분석
→ 생성 프롬프트 개선 및 회귀 평가
→ 실제 조사 데이터로 모집단 수준의 타당성 검증
→ 운영 중 신규 오류와 분포 변화를 평가셋에 반영
```

가장 중요한 원칙은 다음 두 문장으로 요약된다.

> **Error Analysis가 평가 설계의 출발점이며, LLM Judge는 평가 체계 전체가 아니라 의미적 판단을 자동화하는 하나의 구성요소다.**

> **개별 응답이 자연스럽다고 해서 생성된 가상 소비자 집단이 실제 시장 수요를 정확히 예측하는 것은 아니다.**

---

## 2. OCR 프로젝트와 NPD 평가의 차이

### 2.1 OCR·문서 구조화 평가

현재 OCR 프로젝트는 기준 JSON을 만들 수 있는 작업이다.

```json
{
  "patient_age": 42,
  "drug_name": "Aspirin",
  "event_term": "Headache"
}
```

모델 출력과 기준 JSON을 비교하면 다음 항목을 코드로 판별할 수 있다.

- 키 누락과 불필요한 키
- 값 불일치
- 타입·범위 오류
- JSON 구조 오류
- 잘못된 필드 매핑

따라서 Precision, Recall, F1, exact match와 같은 지표를 비교적 명확하게 계산할 수 있다.

### 2.2 NPD 설문 응답 평가

NPD 설문에서는 같은 페르소나와 문항에도 여러 개의 타당한 답변이 존재할 수 있다.

```text
질문: 이 제품을 구매하지 않을 가장 큰 이유는 무엇입니까?

응답 A: 가격이 비싸서 구매하기 어려울 것 같습니다.
응답 B: 기존 제품보다 가격 부담이 커서 망설여집니다.
```

두 응답은 표현이 다르지만 모두 적절할 수 있다. 따라서 정답 문장과의 문자열 일치만으로는 품질을 측정할 수 없다. 대신 다음과 같은 실패를 탐지해야 한다.

- 질문이 요구한 내용에 답하지 않음
- 명시된 페르소나와 충돌함
- 앞선 설문 응답과 모순됨
- 허용되지 않은 개인 사실을 만들어냄
- 실제 소비자가 아니라 마케팅 분석가처럼 답함
- 여러 페르소나가 비슷한 답변만 생성함
- 구매 의향 등 전체 분포가 실제 조사보다 과도하게 긍정적임

OCR에서는 기준 JSON이 평가의 출발점이었다면, NPD에서는 **제품 정책과 사람의 Error Analysis가 의미 품질의 기준 데이터를 만드는 출발점**이 된다.

---

## 3. 평가 설계의 출발점: Top-down 목표와 Bottom-up Error Analysis

평가 기준은 두 방향에서 함께 만들어야 한다.

### 3.1 Top-down: 제품 목표와 치명적 실패

제품 관점에서 반드시 지켜야 할 조건을 먼저 정의한다.

- 현재 설문 문항에 직접 답해야 한다.
- 소비자 페르소나의 명시적 사실과 강한 성향을 반영해야 한다.
- 관련 이전 응답과 논리적으로 양립해야 한다.
- 제품 정책상 금지된 개인 사실을 만들면 안 된다.
- 실제 설문 응답으로 사용할 수 있는 수준이어야 한다.
- 생성된 전체 소비자 집단이 특정 선택으로 붕괴하면 안 된다.
- 실제 조사 데이터를 대체하거나 예측에 사용할 경우 모집단 수준의 검증을 통과해야 한다.

### 3.2 Bottom-up: 실제 생성 오류 관찰

초기 생성 결과를 사람이 직접 읽고 예상하지 못한 실패를 찾는다. OpenAI는 초기 시스템의 출력 약 50~100개를 검토하여 실패 유형과 빈도를 파악하고 error taxonomy를 만드는 접근을 설명한다. Anthropic은 초기에는 실제 실패와 수동 테스트에서 가져온 20~50개의 과제로 시작하고, 시스템이 성숙할수록 평가셋을 확장할 수 있다고 설명한다.

이 숫자는 최종 Judge 검증에 충분한 고정 표본 수가 아니라 **초기 오류 발견을 위한 현실적인 시작점**이다. 필요한 표본 수는 오류 빈도, 세그먼트 수, 판정 난이도와 허용 오차에 따라 달라진다.

### 3.3 대표 응답 수집

표본은 단순 무작위 추출만 하지 않고 실제 사용 범위를 층화해 포함한다.

- 연령·소득·가구 구성 등 다양한 페르소나
- 가격 민감도·브랜드 선호·혁신 수용도가 다른 페르소나
- 단일 선택·복수 선택·척도형·자유서술형 문항
- 이전 응답을 참조해야 하는 문항
- 조건부 분기 문항
- 정보가 충분한 사례와 부족한 사례
- 정상 사례와 경계 사례
- 주요 고객·제품 시나리오
- 서로 다른 프롬프트·모델 버전의 결과

최종 응답만 저장하지 않고 다음 문맥을 함께 보관한다.

```text
제품 정보와 시장 컨텍스트
소비자 페르소나
현재 설문 문항과 선택 가능한 보기
관련 이전 질문과 응답
설문·프롬프트·모델 버전
temperature 등 생성 파라미터
최종 생성 응답
지연시간·토큰 사용량·재시도 정보
```

### 3.4 사람이 실패 이유를 기록

초기에는 결과를 미리 만든 1~5점 점수표에 억지로 넣지 않는다. 다음을 자유롭게 기록한다.

- 무엇이 잘못되었는가
- 어느 구절이 문제인가
- 어떤 입력 문맥 또는 이전 응답과 충돌하는가
- 제품에 어떤 영향을 미치는가
- 심각도는 어느 정도인가

```text
사례 17

관찰:
앞 문항에서는 가격을 구매 결정의 최우선 요소라고 답했지만,
현재 문항에서는 가격과 관계없이 구매하겠다고 답했다.

실패 유형:
이전 응답 모순

심각도:
높음

근거:
Q3 응답과 Q8 응답
```

Anthropic이 강조하듯 자동 점수만 보는 것이 아니라 실제 응답과 판정 기록을 읽어야 모델의 실패, 평가 데이터의 오류, grader의 오류를 구분할 수 있다.

### 3.5 두 접근을 결합

```text
1. 제품적으로 발생하면 안 되는 오류를 먼저 정의한다.
2. 실제 응답에서 예상하지 못한 오류를 발견한다.
3. 두 결과를 합쳐 Error Taxonomy를 만든다.
```

제품 목표만 사용하면 기준이 추상적일 수 있고, 관찰된 오류만 사용하면 아직 나타나지 않았지만 위험한 실패를 놓칠 수 있다.

---

## 4. Error Taxonomy와 평가 방법 선택

한 응답은 여러 오류를 동시에 가질 수 있으므로 taxonomy는 반드시 상호배타적일 필요가 없다. 대신 각 오류의 정의와 판정 경계가 명확해야 한다.

| 오류 유형 | 설명 | 주 평가 방식 |
|---|---|---|
| 출력 형식 오류 | JSON, 타입, 필수 키 위반 | 코드 |
| 허용되지 않은 선택지 | 보기 밖의 값 생성 | 코드 |
| 분기 규칙 위반 | 답하면 안 되는 조건부 문항에 응답 | 코드 |
| 질문 미응답 | 질문이 요구한 내용을 직접 답하지 않음 | Pointwise Judge |
| 페르소나 불일치 | 명시적 사실·강한 성향과 응답이 충돌 | 규칙 + Pointwise Judge |
| 이전 응답 모순 | 앞선 응답과 의미적으로 양립하지 않음 | 규칙 + Pointwise Judge |
| 허용되지 않은 사실 추가 | 제품 정책상 만들면 안 되는 개인 사실·경험 생성 | Pointwise Judge |
| 비현실적 응답 | 실제 설문 참여자답지 않은 판단이나 태도 | Judge + 사람 |
| 과도하게 정제된 문체 | 보고서·마케팅 분석가처럼 답변 | Judge + 사람 |
| 응답 다양성 붕괴 | 서로 다른 페르소나의 응답이 지나치게 유사 | 통계·임베딩 |
| 모집단 분포 불일치 | 실제 조사 분포와 생성 분포가 크게 다름 | 통계 + 사람 |

### 4.1 코드 기반 평가

결정론적으로 판정할 수 있는 조건에 사용한다.

```text
JSON 파싱과 Schema
필수 필드
타입과 값 범위
허용 선택지
문항·설문 버전
조건부 분기
명시적인 수치 충돌
```

코드 기반 평가는 빠르고 저렴하며 재현 가능하므로, 가능한 항목을 굳이 LLM Judge에 맡기지 않는다.

### 4.2 Pointwise Judge

응답 하나가 미리 정의한 절대 기준을 통과하는지 평가한다.

```text
질문에 직접 답했는가
페르소나와 모순되는가
이전 자유서술 응답과 충돌하는가
허용되지 않은 사실을 만들었는가
실제 설문 응답으로 사용할 수 있는가
```

### 4.3 Pairwise Judge

동일한 입력에서 생성한 두 후보 중 어느 쪽이 기준에 더 부합하는지 비교한다.

```text
프롬프트 A와 B 비교
모델 버전 비교
few-shot 적용 전후 비교
응답 형식·톤 변경 전후 비교
```

### 4.4 통계 평가

응답 하나가 아니라 생성된 응답 집합을 평가한다.

```text
선택지·구매 의향 분포
세그먼트별 평균과 분산
문항 간 상관관계
중복 응답률과 임베딩 다양성
실제 조사 데이터와의 거리
모델·프롬프트 버전별 분포 안정성
```

### 4.5 사람 평가

다음 영역에 사용한다.

- 제품적으로 중요한 주관 판단
- 새롭거나 모호한 경계 사례
- Judge 검증과 정기적인 재보정
- 특정 도메인에서의 심각한 편향
- 실제 소비자 데이터로 사용할 수 있는지에 대한 최종 판단

> **Error Analysis가 평가 방법을 결정하며, 각 평가 방식은 서로 대체하는 관계가 아니라 서로 다른 오류를 잡는 방어층이다.**

---

## 5. Pointwise Judge 설계

### 5.1 하나의 포괄적 점수보다 atomic criteria를 사용

다음과 같은 Judge는 만들기 쉽지만 실패 원인을 숨긴다.

```text
응답의 품질을 1~5점으로 평가한다.
- 관련성
- 자연스러움
- 페르소나 일관성
- 논리성
- 유용성
```

3점의 원인이 질문 미응답인지, 페르소나 충돌인지, 허구 정보인지 알 수 없다. 자연스러운 문체가 중요한 페르소나 충돌을 상쇄할 수도 있다.

따라서 다음처럼 평가 축을 분리한다.

```text
질문 적합성
페르소나 일관성
이전 응답 정합성
근거·입력 준수
소비자 응답 현실성
```

종합 점수는 경영·운영 요약용으로 만들 수 있지만, 프롬프트 개선은 오류 유형별 지표를 기준으로 수행한다.

### 5.2 Rubric 구성 요소

각 rubric에는 최소한 다음이 포함되어야 한다.

```text
평가 목적
PASS 기준
FAIL 기준
UNKNOWN 기준
평가에서 제외할 요소
필수 판단 근거
대표 정상·실패·경계 사례
출력 Schema
Rubric 버전
```

### 5.3 페르소나 일관성 Judge 예시

```text
평가 목적

생성 응답이 제공된 페르소나의 명시적 사실과 강한 성향에
직접적으로 모순되는지 판단한다.

PASS

- 판단에 필요한 페르소나 정보가 충분하다.
- 응답이 해당 정보와 양립 가능하다.

FAIL

- 응답이 페르소나의 명시적 사실과 직접 충돌한다.
- 응답이 명시된 강한 성향을 정반대로 표현한다.

UNKNOWN

- 판단에 필요한 페르소나 정보가 부족하다.
- 여러 해석이 가능해 PASS와 FAIL을 확정할 수 없다.

평가 제외

- 문체, 길이, 유창함, 전반적인 호감도는 평가하지 않는다.

주의 사항

- 일반적인 인간 행동에 대한 추측만으로 FAIL 처리하지 않는다.
- 반드시 충돌한 페르소나 정보와 응답 구절을 제시한다.
```

```json
{
  "verdict": "FAIL",
  "reason": "가격 민감도가 매우 높다고 명시된 페르소나와 직접 충돌한다.",
  "persona_evidence": "가격이 구매 결정의 최우선 요소",
  "response_evidence": "가격과 관계없이 반드시 구매할 것이다"
}
```

### 5.4 `UNKNOWN`을 사용하는 이유

정보가 부족한 사례를 PASS 또는 FAIL로 강제하면 Judge가 입력에 없는 기준을 만들어낼 수 있다. `UNKNOWN`은 판단 회피가 아니라 **자동화가 책임질 수 있는 범위를 명시하는 abstention**이다.

UNKNOWN을 운영한다면 다음 지표를 함께 본다.

- Coverage: 전체 사례 중 확정 판정을 반환한 비율
- Selective accuracy: 확정 판정 사례에서 사람과 일치한 비율
- UNKNOWN 반환율
- 사람이 UNKNOWN으로 본 사례를 올바르게 보류한 비율
- 치명적 오류에 대한 UNKNOWN 비율

### 5.5 자기 보고 confidence의 한계

Judge가 출력한 `confidence: 0.91`은 실제 91% 정확도를 보장하는 calibrated probability가 아니다. 사람 라벨을 통한 별도 calibration 없이 운영 임계값으로 사용하지 않는다.

가능하면 다음처럼 판정과 관찰 가능한 안정성을 분리한다.

```json
{
  "majority_verdict": "FAIL",
  "judge_samples": ["FAIL", "PASS", "FAIL", "FAIL"],
  "judge_agreement_rate": 0.75
}
```

Judge의 자기 보고 확신도는 보조 진단값으로만 사용한다.

### 5.6 평가 축과 API 호출 수는 별개

초기에는 평가 축별 독립 호출이 디버깅에 유리하다.

```text
Judge 1 → 질문 적합성
Judge 2 → 페르소나 일관성
Judge 3 → 이전 응답 정합성
Judge 4 → 허용되지 않은 사실
Judge 5 → 소비자 현실성
```

정확성과 사람 정렬을 확인한 뒤에는 비용·지연시간을 고려해 한 번의 호출에서 축별 독립 판정을 출력하는 방식을 실험할 수 있다.

```json
{
  "question_relevance": {"verdict": "PASS", "reason": "..."},
  "persona_consistency": {"verdict": "FAIL", "reason": "..."},
  "previous_answer_consistency": {"verdict": "PASS", "reason": "..."},
  "unsupported_detail": {"verdict": "PASS", "reason": "..."}
}
```

핵심은 호출 횟수가 아니라 다음 조건이다.

- 평가 기준이 의미적으로 분리되어 있는가
- 한 항목의 장점이 다른 항목의 실패를 상쇄하지 않는가
- 어떤 기준 때문에 실패했는지 추적 가능한가
- 합친 Judge가 독립 Judge와 비슷한 사람 정렬 성능을 유지하는가

### 5.7 허용되지 않은 사실의 제품 정책

가상 소비자가 어느 수준까지 개인 경험을 만들어도 되는지 먼저 정의해야 한다.

```text
엄격한 Closed-world 모드
→ 페르소나에 없는 개인 사실 생성 금지

제한적 확장 모드
→ 명시적 페르소나와 충돌하지 않고 저위험인 범위에서
   가상 경험 생성을 허용
```

예를 들어 페르소나에 자녀 정보가 없는데 자녀의 알레르기를 구매 판단 근거로 생성했다면, 엄격 모드에서는 FAIL이다. 제한적 확장 모드에서는 허용 범위와 금지 속성을 별도로 정의해야 한다. 제품 정책이 없는 상태에서 Judge가 임의로 경계를 결정하면 안 된다.

---

## 6. Pairwise Judge와 프롬프트 A/B 평가

### 6.1 Pointwise와 Pairwise의 역할

Pointwise는 응답 하나가 최소 품질 기준을 만족하는지 평가한다. Pairwise는 동일한 입력에서 생성한 두 후보 중 어느 쪽이 더 기준에 부합하는지 비교한다.

```text
1. Pointwise 평가로 최소 기준 통과 여부 확인
2. 둘 다 통과한 후보는 Pairwise 평가로 상대 우열 비교
```

Pairwise에서 승리했다고 절대적으로 좋은 응답이라는 뜻은 아니다. 둘 다 기준 미달인데 상대적으로 덜 나쁜 응답을 선택할 수 있으므로 pointwise와 함께 사용한다.

### 6.2 Pairwise 입력과 출력

```text
동일한 제품·페르소나·설문 문항·이전 응답

Response A: 기존 프롬프트 결과
Response B: 후보 프롬프트 결과

평가 기준:
- 질문에 대한 직접성
- 페르소나·이전 응답과의 일관성
- 불필요한 사실 생성 여부
- 실제 설문 응답으로서의 적합성
```

```json
{
  "choice": "B",
  "reason": "두 응답 모두 질문에 답하지만 B가 가격 민감도가 높은 페르소나를 더 일관되게 반영한다.",
  "criterion_evidence": {
    "persona_consistency": "...",
    "question_relevance": "..."
  }
}
```

허용 출력은 `A`, `B`, `TIE`, `UNKNOWN`으로 정의할 수 있다.

### 6.3 Response flipping으로 위치 편향 확인

Judge는 내용과 무관하게 첫 번째 또는 두 번째 위치를 선호할 수 있다. 따라서 동일한 쌍의 순서를 바꿔 다시 평가한다.

```text
평가 1: Response A / Response B
평가 2: Response B / Response A
```

```text
양쪽 순서에서 동일한 실제 응답 선택 → 일관된 선호
위치에 따라 선택 변경 → position bias 또는 불안정
한쪽은 선택, 다른 쪽은 TIE → 낮은 결정 안정성
```

Google의 현재 평가 문서는 pairwise 평가에서 baseline과 candidate의 위치를 절반의 호출에서 뒤집는 response flipping을 제공한다. 운영 구현에서도 응답 ID와 프롬프트 버전을 Judge에게 숨기고 위치를 무작위화한다.

### 6.4 Pairwise 결과 집계

다음 항목을 함께 보고한다.

- A/B/TIE/UNKNOWN 비율
- 후보 프롬프트의 win rate
- response flipping 전후 일치율
- 반복 샘플 간 일치율
- 세그먼트·문항 유형별 win rate
- 가능한 경우 신뢰구간
- 사람 pairwise 라벨과의 일치도

전체 평균만 보면 특정 페르소나 또는 문항 유형에서 발생한 퇴행을 놓칠 수 있으므로 세그먼트별 결과를 함께 본다.

---

## 7. 사람 라벨과 Judge 검증

### 7.1 사람 라벨은 Judge의 기준 데이터

Rubric을 작성한 뒤 도메인 전문가가 같은 기준으로 응답을 라벨링한다.

```json
{
  "question_relevance": "PASS",
  "persona_consistency": "FAIL",
  "previous_answer_consistency": "PASS",
  "unsupported_detail": "FAIL"
}
```

라벨뿐 아니라 이유와 근거를 저장한다.

```json
{
  "label": "FAIL",
  "reason": "엄격 모드에서 허용되지 않은 자녀의 알레르기 정보를 생성했다.",
  "evidence": "우리 아이가 견과류 알레르기가 있어서 구매하기 어렵다."
}
```

설명은 rubric의 모호성 수정, 평가자 간 의견 조정, few-shot 예시, Judge 오판 분석에 활용한다.

### 7.2 데이터 분리

Judge를 개선한 사례로 최종 성능까지 측정하면 과적합된 결과가 나온다. 최소한 다음 목적을 분리한다.

```text
Rubric 개발·few-shot 데이터
→ Judge 프롬프트를 만들고 수정하는 데 사용

개발 검증 데이터
→ 변경 후보를 비교하는 데 사용

Held-out Judge test set
→ 최종 사람 정렬 성능을 평가하며 few-shot에 넣지 않음

Locked regression set
→ 운영 변경에서 해결된 핵심 실패가 재발하는지 확인
```

생성 프롬프트 평가셋과 Judge 튜닝셋의 관계도 기록해 평가 누수를 방지한다.

### 7.3 평가자 간 합의

주관적이고 중요한 기준은 일부 표본을 두 명 이상의 평가자가 독립적으로 판정한다.

```text
평가자 A 라벨
평가자 B 라벨
일치 여부
불일치 이유
조정 후 최종 라벨
```

지속적인 불일치는 Judge 문제가 아니라 rubric 또는 제품 정책이 모호하다는 신호일 수 있다. Raw agreement, Cohen's kappa 같은 일치도 지표를 참고할 수 있지만 클래스 비율의 영향을 함께 해석한다.

사람 라벨도 절대적으로 오류가 없는 진리가 아니라, 명확한 정책과 조정 절차를 거친 **reference judgment**로 관리한다.

### 7.4 Confusion matrix와 핵심 지표

`FAIL`을 탐지 대상 클래스라고 가정한다.

| 사람 판단 | Judge 판단 | 의미 |
|---|---|---|
| FAIL | FAIL | 오류를 올바르게 탐지한 True Positive |
| PASS | PASS | 정상 응답을 올바르게 통과한 True Negative |
| FAIL | PASS | 실제 오류를 놓친 False Negative |
| PASS | FAIL | 정상 응답을 잘못 차단한 False Positive |

다음 지표를 확인한다.

- Recall/TPR: 실제 오류 중 Judge가 발견한 비율
- Precision: Judge가 오류라고 한 것 중 실제 오류의 비율
- Specificity/TNR: 정상 응답을 정상으로 통과시킨 비율
- F1: Precision과 Recall의 조화평균
- Balanced Accuracy: 오류와 정상 클래스의 Recall을 균형 있게 반영
- Confusion matrix: 오판의 방향과 규모

일반 Accuracy만 보면 안 된다. 실제 오류가 10%인 데이터에서 모든 응답을 PASS라고 하면 Accuracy는 90%지만 오류를 하나도 발견하지 못한다.

Google의 Judge 평가 문서도 사람의 pointwise rating 또는 pairwise choice를 기준 데이터로 두고 balanced accuracy, F1, confusion matrix로 Judge를 검증하는 방식을 제공한다.

### 7.5 오류 심각도와 운영 기준

모든 오류의 비용이 같지 않다.

```text
치명적 오류:
조건부 분기 위반, 명시적 페르소나 사실 충돌, 금지 속성 생성

주요 오류:
질문 미응답, 이전 응답 모순

경미한 오류:
약간 과도한 길이, 일부 부자연스러운 표현
```

치명적 오류는 False Negative 비용이 높으므로 Recall을 더 중요하게 볼 수 있다. 반대로 자동 차단 후 사람이 다시 처리해야 하는 업무에서는 False Positive와 review load도 함께 고려한다. 하나의 공통 임계값보다 오류별 위험과 운영 비용에 맞는 기준을 설정한다.

---

## 8. Judge 비결정성·편향·선택적 자동화

### 8.1 생성 변동성과 Judge 변동성 분리

두 종류의 변동을 혼동하면 안 된다.

```text
Generation variance
→ 같은 생성 조건에서 소비자 응답이 얼마나 달라지는가

Judge variance
→ 동일한 응답에 대한 Judge 판정이 얼마나 달라지는가
```

생성 모델의 품질을 측정할 때는 입력별로 생성 trial을 반복할 수 있고, Judge 자체의 안정성을 측정할 때는 같은 고정 응답을 Judge에 반복 입력한다.

### 8.2 Multi-sampling

동일한 응답을 Judge가 여러 번 평가하고 판정 분포와 일치율을 기록한다.

```json
{
  "samples": ["FAIL", "PASS", "FAIL", "FAIL"],
  "majority_verdict": "FAIL",
  "agreement_rate": 0.75
}
```

Google의 현재 설정 문서는 Judge의 무작위성과 지연시간 사이의 균형을 위해 기본 `sampling_count=4`를 권장한다. 이는 특정 서비스의 권장 기본값이지 모든 제품의 보편적 최적값은 아니다. NPD에서는 비용, 지연시간, 판정 일치율을 실험해 횟수를 결정한다.

다수결은 우연한 변동을 줄일 수 있지만 체계적인 편향을 제거하지는 못한다. 네 번 모두 문체에 속아 같은 오판을 내릴 수 있다.

### 8.3 알려진 Judge 편향

연구에서는 다음과 같은 편향이 반복적으로 보고되었다.

- Position bias: A/B 위치에 따른 선호
- Verbosity bias: 긴 답변을 더 좋은 답변으로 평가
- Style/format bias: 정확성보다 정제된 문체와 형식을 선호
- Sentiment bias: 긍정적인 응답을 더 좋은 응답으로 평가
- Self-preference: Judge와 비슷한 모델·표현 양식을 선호

NPD에서는 특히 style, verbosity, sentiment bias가 중요하다. 실제 소비자의 짧고 부정적인 응답보다 길고 긍정적인 마케팅 문체를 Judge가 선호하면 제품 목적과 반대되는 최적화가 일어난다.

### 8.4 Counterfactual bias test

평가하려는 의미는 유지하고 편향 요인만 바꾼 대조 사례를 만든다.

```text
동일한 의미에서 길이만 증가
동일한 의미를 보고서 문체로 변경
동일한 의미에서 긍정·부정 표현만 변경
Markdown 목록과 평문 형식 비교
A/B 위치만 변경
모델·프롬프트 ID 제거
```

의미가 같은데 판정이 반복적으로 바뀐다면 Judge가 목표 기준 이외의 요소에 영향을 받은 것이다. 편향 테스트도 Judge regression set에 포함한다.

### 8.5 Judge 오판 Error Analysis

사람과 다른 판정을 모아 원인을 분석한다.

```text
False Positive 예시
- 페르소나에 없는 성향까지 과도하게 추론
- 짧은 응답을 무조건 불충분하다고 판단
- 구어체를 비논리적인 표현으로 오인
- 가능성 표현을 사실 충돌로 과대 해석

False Negative 예시
- 이전 응답과의 간접적인 모순을 놓침
- 문장이 유창하면 충돌을 관대하게 평가
- 제공 정보와 일반 상식을 구분하지 못함
- 문장 일부의 허용되지 않은 사실을 놓침
```

그 결과에 따라 rubric, PASS/FAIL/UNKNOWN 경계, few-shot, Judge 모델, 입력 문맥, 출력 구조를 수정한다.

```text
생성 응답 Error Analysis
→ Error Taxonomy
→ Judge Rubric
→ 사람 라벨
→ Judge 실행
→ Judge 오판·편향 분석
→ Rubric·few-shot·모델 수정
→ Held-out set 재검증
```

### 8.6 Selective automation

Judge를 모든 사례의 최종 결정권자로 사용하지 않는다. 다음 사례는 사람에게 escalation한다.

- UNKNOWN 판정
- 반복 샘플 간 불일치
- response flipping 결과 불일치
- Judge 여러 개의 판정 불일치
- 낮은 신뢰 구간 또는 경계 점수
- 치명적 오류 가능성이 있는 주요 고객 사례
- 운영 중 처음 관찰된 오류 패턴

운영에서는 자동화 비율인 coverage와 확정 판정 정확도인 selective accuracy 사이의 균형을 관리한다.

---

## 9. 프롬프트 개선과 회귀 평가

### 9.1 베이스라인 측정

현재 프롬프트를 고정 평가셋에서 실행한다.

```text
JSON·Schema 성공률
질문 미응답률
페르소나 위반률
이전 응답 모순률
허용되지 않은 사실 생성률
Judge UNKNOWN 비율
Judge 판정 일치율
응답 다양성과 집단 분포
토큰 사용량과 지연시간
```

### 9.2 실패 유형별 원인 가설

```text
문제:
가격 민감도가 높은 페르소나가 높은 가격을 자주 수용한다.

가설:
긴 자연어 페르소나에서 핵심 가격 성향이 다른 정보에 묻힌다.
```

### 9.3 통제된 변경

한 번에 설명 가능한 핵심 변경을 적용한다.

```text
변경 후보:
- 페르소나를 JSON 구조로 전달
- 핵심 성향에 priority 필드 추가
- 가격 판단 시 참조할 속성을 명시
```

### 9.4 동일 조건 재평가

다음을 가능한 한 고정한다.

- 평가 데이터와 입력 순서
- 생성 모델·버전·파라미터
- 반복 생성 횟수
- Judge 모델·버전·rubric
- Judge sampling 횟수
- 코드 기반 grader 버전

생성 모델과 Judge 모델이 외부에서 업데이트될 수 있다면 정확한 모델 ID와 실행 시각을 기록한다.

### 9.5 Pointwise와 Pairwise를 함께 해석

```text
Pointwise:
페르소나 위반률 15% → 7%
허용되지 않은 사실 생성률 4% → 6%

Pairwise:
후보 프롬프트 B win rate 63%
```

B가 상대적으로 선호되더라도 허용되지 않은 사실 생성이 악화됐다면 바로 배포하지 않는다. 치명적 오류의 절대 기준을 pointwise로 먼저 확인하고, pairwise는 통과 후보의 상대 선택에 사용한다.

### 9.6 Capability eval과 Regression eval

Capability eval은 아직 어려운 능력을 측정한다.

```text
복수의 성향이 충돌하는 복합 페르소나
이전 응답과 간접적으로 충돌하는 문항
정보가 부족해 UNKNOWN이어야 하는 사례
여러 단계의 조건부 설문 문항
사실과 선호를 구분해야 하는 사례
```

초기 통과율이 낮아도 괜찮다. 개선할 영역을 찾기 위한 평가이기 때문이다.

Regression eval은 과거에 해결한 문제가 다시 발생하는지 확인한다.

```text
가격 민감도와 정반대인 구매 응답
보기 밖의 선택지 생성
JSON Schema 오류
이전 응답 무시
금지된 가족·건강 정보 생성
Judge의 길이·위치 편향 사례
```

새로운 오류가 발견되고 해결되면 regression set에 추가한다.

```text
새 오류 발견
→ Taxonomy 추가·보완
→ 사람 라벨 생성
→ Judge와 생성 프롬프트 개선
→ Held-out 검증
→ 해결 사례를 Regression Set에 추가
```

---

## 10. NPD 모집단 수준의 타당성 평가

### 10.1 개별 품질과 시장 예측력은 다르다

다음 네 가지는 서로 다른 평가 대상이다.

```text
개별 응답의 의미 품질
≠ 가상 소비자 집단의 다양성
≠ 실제 소비자 모집단과의 일치
≠ 실제 구매 행동에 대한 예측력
```

모든 응답이 자연스럽고 페르소나와 일관되어도, 모든 가상 소비자가 제품을 좋아한다면 NPD 시뮬레이션으로는 실패할 수 있다. LLM Judge는 주로 개별 응답의 의미 품질을 평가하며, 시장 대표성과 예측 타당성을 대신 증명하지 못한다.

### 10.2 집합 수준에서 확인할 항목

- 선택지별 응답 비율
- 구매 의향의 평균·분산·극단 응답
- 연령·소득·가구·성향별 세그먼트 차이
- 문항 간 조건부 관계와 상관구조
- 동일·유사 응답 비율
- 프롬프트·모델 변경 시 분포 안정성
- 실제 파일럿 조사와 생성 조사 간 차이
- 표본 추출과 생성 반복에 따른 불확실성

### 10.3 데이터 유형에 맞는 비교

실제 조사 데이터가 있다면 변수 유형에 맞는 지표를 선택한다.

```text
범주형 선택지
→ 비율 차이, Total Variation Distance, Jensen-Shannon Divergence 등

순서형·연속형 응답
→ 분위수 차이, Wasserstein Distance, KS 계열 통계 등

세그먼트
→ 세그먼트별 오차와 calibration

문항 관계
→ 교차표, 조건부 확률, 상관구조 차이
```

특정 통계 하나를 범용 정답처럼 사용하지 않고 제품 의사결정과 데이터 유형에 맞춰 선택한다. 평균 차이만 보지 않고 bootstrap confidence interval 등으로 불확실성도 함께 보고한다.

### 10.4 검증 단계

```text
1. 내부 일관성
   - Schema, 분기, 페르소나, 이전 응답

2. 응답 다양성
   - 서로 다른 페르소나가 실제로 다른 응답을 만드는지

3. 외적 타당성
   - 실제 파일럿 설문 분포와 얼마나 일치하는지

4. 예측 타당성
   - 실제 후속 구매·선택 행동과 연결되는지

5. 시간·모델 안정성
   - 모델 업데이트 후에도 관계와 분포가 유지되는지
```

실제 소비자 데이터가 없다면 외적 타당성이나 예측 타당성이 검증되었다고 표현하지 않는다. 이 경우에는 내부 일관성과 합리성 검증까지만 가능하다는 한계를 명시한다.

---

## 11. 최종 평가 아키텍처와 실무 산출물

### 11.1 평가 아키텍처

```text
[1단계: 생성]

제품 정보
+ 시장 컨텍스트
+ 소비자 페르소나
+ 현재 문항
+ 관련 이전 응답
→ Gemini 응답 생성


[2단계: 결정론적 평가]

JSON Schema
필수 필드와 값 범위
허용 선택지
조건부 분기
명시적 수치 충돌


[3단계: Pointwise 의미 평가]

질문 적합성 Judge
페르소나 일관성 Judge
이전 응답 정합성 Judge
허용되지 않은 사실 Judge
소비자 현실성 Judge


[4단계: Pairwise 변경 평가]

기존 Prompt A vs 후보 Prompt B
응답 순서 무작위화·response flipping
반복 판정과 TIE·UNKNOWN 허용


[5단계: Judge 신뢰성 평가]

사람 라벨과 Confusion Matrix
Precision·Recall·F1·Balanced Accuracy
Coverage·Selective Accuracy
Multi-sampling 일치율
Position·Length·Style·Sentiment bias test


[6단계: 집합·시장 타당성 평가]

선택지와 구매 의향 분포
세그먼트별 차이
문항 간 관계
응답 다양성
실제 소비자 조사와의 거리·불확실성


[7단계: 사람 검토]

UNKNOWN·판정 불일치 사례
치명적·주요 고객 사례
Judge의 신규 오판 패턴
새로운 생성 오류 유형


[8단계: 개선]

Error Analysis
→ Taxonomy·Rubric 업데이트
→ Judge와 생성 프롬프트 개선
→ Held-out 검증
→ Regression Set 추가
```

### 11.2 핵심 산출물

#### Error Taxonomy

```text
오류 코드와 이름
정의와 제외 조건
심각도
필수 판단 근거
적합한 평가 방식
대표 정상·실패·경계 사례
버전
```

#### Judge Rubric

```text
평가 목적
PASS·FAIL·UNKNOWN 기준
평가 제외 요소
필수 evidence
출력 Schema
few-shot 사례
버전
```

#### Human-labeled Dataset

```text
입력 전체 문맥
생성 응답
사람 라벨과 판정 이유
근거 구절
평가자와 조정 결과
Rubric·평가 버전
데이터 용도 구분
```

#### Judge Benchmark

```text
Judge 모델·프롬프트·버전
사람-Judge 일치율
Precision·Recall·Specificity·F1
Balanced Accuracy
Coverage·Selective Accuracy
UNKNOWN 비율
Multi-sampling 일치율
Response flipping 일치율
편향 테스트 결과
False Positive·False Negative 사례
```

#### Regression Suite

```text
과거 해결 오류
핵심 고객 시나리오
문항별 필수 통과 사례
치명적 실패 사례
Judge 편향·불안정 사례
```

#### 운영 메타데이터

```text
survey_version
question_id
persona_id
prompt_version
generation_model_version
generation_parameters
generation_trial_id
response
grader_type
grader_model_version
grader_prompt_version
grader_sample_id
evaluation_result
latency
token_usage
retry_count
created_at
```

---

## 12. 면접 답변용 요약

### 12.1 1분 답변

> NPD처럼 하나의 정답 문장이 없는 생성 작업에서는 처음부터 전반적인 품질을 1~5점으로 평가하면 실제 개선 방향을 찾기 어렵다고 생각합니다. 먼저 제품적으로 치명적인 실패를 정의하고 실제 응답을 사람이 검토해 질문 미응답, 페르소나 불일치, 이전 응답 모순, 허용되지 않은 사실 생성 같은 반복 오류를 taxonomy로 만들겠습니다.
>
> 이후 구조와 값은 코드로, 의미적 오류는 atomic한 PASS·FAIL·UNKNOWN pointwise Judge로 평가하겠습니다. 프롬프트 A/B 비교에는 pairwise Judge를 사용하되 응답 순서를 뒤집어 position bias를 확인하고 반복 판정으로 Judge의 안정성을 측정하겠습니다. Judge 자체도 held-out 사람 라벨과 confusion matrix, balanced accuracy, F1으로 검증하고 오판과 길이·문체 편향을 regression set으로 관리하겠습니다.
>
> 마지막으로 개별 응답 품질과 실제 시장 대표성은 구분하겠습니다. 생성 집단의 구매 의향과 세그먼트 분포를 실제 파일럿 조사와 통계적으로 비교해야만 NPD 시뮬레이션의 타당성을 말할 수 있습니다. 결국 Judge는 정답을 선언하는 모델이 아니라 사람이 정의한 판단 기준을 규모 있게 자동화하는 확률적 평가기라고 생각합니다.

### 12.2 OCR 프로젝트 경험과 연결한 답변

> 기존 OCR 프로젝트에서는 기준 JSON이 있었기 때문에 key와 value를 평탄화하여 Precision, Recall, micro-F1과 구조 일치도를 코드로 측정했습니다. 반면 NPD 자유 응답에는 하나의 정답 문장이 없기 때문에 동일한 방식을 그대로 적용할 수 없습니다. 대신 실제 응답의 Error Analysis로 의미 오류를 정의하고 사람 라벨에 맞춰 Judge를 검증해야 합니다. 다만 JSON Schema, 선택지, 분기 조건 같은 결정론적 부분은 여전히 코드로 평가하고, 페르소나나 이전 응답과의 의미적 정합성만 Judge에 맡기겠습니다. 즉 기존에 경험한 재현 가능한 계산 평가를 유지하면서, 필요한 영역에만 검증된 Judge를 추가하는 방식입니다.

### 12.3 예상 후속 질문

**왜 더 강한 모델을 Judge로 사용하면 충분하지 않은가?**

> 강한 모델도 위치, 길이, 문체 같은 편향이 있고 제품의 기준을 자동으로 아는 것은 아닙니다. 그래서 모델 크기보다 사람 기준과의 정렬 성능, FP/FN, 편향 테스트, 반복 안정성을 검증한 Judge인지가 중요합니다.

**Pointwise와 Pairwise 중 무엇을 사용하겠는가?**

> 절대적인 운영 기준 통과 여부는 pointwise로 보고, 최소 기준을 통과한 프롬프트 후보의 상대 비교는 pairwise로 보겠습니다. Pairwise는 response flipping과 TIE를 사용하고, 두 후보가 모두 나쁠 수 있으므로 pointwise 기준 없이 단독으로 사용하지 않겠습니다.

**Judge가 사람과 다르게 판단하면 어떻게 하겠는가?**

> 불일치 사례를 false positive와 false negative로 나눠 근거를 읽고, rubric 경계, 입력 문맥, few-shot 또는 Judge 모델을 수정하겠습니다. 수정에 사용하지 않은 held-out 데이터에서 다시 검증하며, 판단이 불안정한 사례는 사람에게 escalation하겠습니다.

**개별 응답이 좋아지면 수요 예측도 좋아졌다고 볼 수 있는가?**

> 그렇지 않습니다. 개별 응답의 자연스러움과 모집단 분포·실제 구매 예측력은 다른 문제입니다. 실제 파일럿 조사와 세그먼트별 분포, 문항 간 관계, 불확실성을 비교해야 하며 실제 데이터가 없다면 내부 일관성까지만 검증했다고 제한해서 말해야 합니다.

---

## 13. 최종 체크리스트

```text
[ ] 제품 목표와 치명적 실패가 정의되어 있는가
[ ] 실제 응답에서 Error Analysis를 수행했는가
[ ] 오류 유형별 정의·심각도·근거가 있는가
[ ] 코드로 가능한 평가를 Judge에 맡기지 않았는가
[ ] Pointwise rubric이 atomic한가
[ ] PASS·FAIL·UNKNOWN 경계가 겹치지 않는가
[ ] Pairwise 평가에 TIE와 response flipping이 있는가
[ ] Judge multi-sampling과 일치율을 기록하는가
[ ] Position·verbosity·style·format·sentiment bias를 시험하는가
[ ] 사람 라벨이 개발용과 held-out 검증용으로 분리되었는가
[ ] 일부 사례에 복수 평가자와 조정 절차가 있는가
[ ] Accuracy뿐 아니라 confusion matrix·F1·balanced accuracy를 보는가
[ ] UNKNOWN의 coverage·selective accuracy를 보는가
[ ] 오류 심각도에 따라 FP/FN 비용을 다르게 해석하는가
[ ] Judge 변경과 생성 프롬프트 변경을 각각 버전 관리하는가
[ ] 해결된 생성 오류와 Judge 오판이 regression set에 들어가는가
[ ] 개별 응답 품질과 모집단 타당성을 분리했는가
[ ] 실제 조사 데이터가 없을 때 검증 한계를 명시하는가
```

---

## 14. 참고 자료

### 공식 문서와 사례

- [OpenAI: How evals drive the next chapter in AI for businesses](https://openai.com/index/evals-drive-next-chapter-of-ai/)
- [OpenAI: PaperBench](https://openai.com/index/paperbench/)
- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Google Cloud: Define your evaluation metrics](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/determine-eval)
- [Google Cloud: Configure a judge model](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/configure-judge-model)
- [Google Cloud: Evaluate a judge model](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluate-judge-model)
- [LangSmith: Improve LLM-as-judge evaluators using human feedback](https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback)
- [LangSmith: Audit evaluator scores](https://docs.langchain.com/langsmith/audit-evaluator-scores)
- [LangSmith: Improve an evaluator with few-shot examples](https://docs.langchain.com/langsmith/create-few-shot-evaluators)
- [LangSmith: Define an LLM-as-a-judge evaluator](https://docs.langchain.com/langsmith/llm-as-judge)

### 주요 연구

- [G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment](https://aclanthology.org/2023.emnlp-main.153/)
- [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://papers.nips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html)
- [Prometheus 2: An Open Source Language Model Specialized in Evaluating Other Language Models](https://aclanthology.org/2024.emnlp-main.248/)
- [Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models](https://arxiv.org/abs/2404.18796)
- [JudgeBench: A Benchmark for Evaluating LLM-based Judges](https://mlanthology.org/iclr/2025/tan2025iclr-judgebench/)
- [Style Outweighs Substance: Failure Modes of LLM Judges in Alignment Benchmarking](https://proceedings.iclr.cc/paper_files/paper/2025/file/1eb36d07ebb13be16ddbda679a95018b-Paper-Conference.pdf)
- [Trust or Escalate: LLM Judges with Provable Guarantees for Human Agreement](https://proceedings.iclr.cc/paper_files/paper/2025/hash/08dabd5345b37fffcbe335bd578b15a0-Abstract-Conference.html)

### 실무 평가 커뮤니티

- [Hamel Husain: Creating a LLM-as-a-Judge That Drives Business Results](https://hamel.dev/blog/posts/llm-judge/index.html)
- [Why binary pass/fail evaluations are often preferable to 1–5 ratings](https://hamel.dev/blog/posts/evals-faq/why-do-you-recommend-binary-passfail-evaluations-instead-of-1-5-ratings-likert-scales.html)

---

## 15. 최종 정리

```text
1. 제품 목표와 실패 비용을 정의한다.
2. 실제 생성 응답에서 Error Analysis를 수행한다.
3. 반복 실패를 Error Taxonomy로 정리한다.
4. 오류별로 코드·Pointwise·Pairwise·통계·사람 평가를 선택한다.
5. 의미 오류를 atomic한 PASS·FAIL·UNKNOWN rubric으로 만든다.
6. 사람 reference label을 개발용과 held-out 검증용으로 분리한다.
7. Judge를 confusion matrix·F1·balanced accuracy로 검증한다.
8. Multi-sampling·response flipping·편향 테스트로 신뢰성을 확인한다.
9. 불안정하거나 위험한 사례는 사람에게 escalation한다.
10. 검증된 평가기로 프롬프트 변경 전후를 비교한다.
11. 해결된 생성 오류와 Judge 오판을 regression set에 축적한다.
12. 실제 조사 데이터로 모집단 분포와 예측 타당성을 별도 검증한다.
```

> **좋은 LLM 평가 체계는 Judge 하나를 고르는 일이 아니라, 제품 실패를 발견하고 그것을 코드·모델·통계·사람의 서로 다른 평가층으로 검증하는 품질 관리 시스템을 만드는 일이다.**
