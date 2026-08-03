# Anthropic의 LLM·AI Agent 평가 체계

> 이 문서는 Anthropic의 공식 엔지니어링 글과 개발자 문서를 바탕으로, LLM 애플리케이션과 AI Agent를 어떻게 평가해야 하는지 정리한 위키 문서다.
> 중심 자료는 2026년 1월 공개된 **Demystifying evals for AI agents**이며, Anthropic의 Research 시스템 평가 사례, Console 평가 도구, Petri 자동 감사 시스템을 함께 다룬다.

---

# 1. Anthropic이 말하는 Eval이란 무엇인가

Anthropic은 eval을 다음과 같은 구조로 설명한다.

```text
AI 시스템에 입력을 제공한다
→ 시스템이 작업을 수행한다
→ Grader가 결과를 검사한다
→ 성공 여부나 품질을 측정한다
```

단순한 LLM에서는 다음처럼 평가할 수 있다.

```text
질문
→ 답변
→ 답변 채점
```

하지만 Agent는 여러 단계에 걸쳐 동작한다.

```text
사용자 작업
→ 계획 수립
→ 도구 호출
→ 중간 결과 확인
→ 상태 변경
→ 추가 도구 호출
→ 최종 결과
```

따라서 Agent 평가는 최종 답변만 보는 것으로 부족하다. 어떤 도구를 사용했는지, 작업 환경을 제대로 변경했는지, 중간 과정에서 위험한 행동을 하지 않았는지, 최종 결과가 실제로 작동하는지까지 확인해야 한다. Anthropic은 Agent의 자율성·유연성·멀티턴 동작이 유용성을 높이는 동시에 평가를 어렵게 만든다고 설명한다. ([Anthropic][1])

---

# 2. Anthropic 평가 접근의 핵심

Anthropic의 평가 접근은 다음 문장으로 요약할 수 있다.

> **실제 제품에서 중요한 작업을 작은 평가 과제로 만들고, 코드·모델·사람 Grader를 조합하여 결과와 과정을 반복 측정한다.**

전체 흐름은 다음과 같다.

```text
제품에서 중요한 작업 정의
→ 대표적인 평가 Task 작성
→ 같은 Task를 여러 Trial로 실행
→ 적절한 Grader로 채점
→ 실제 결과와 실행 과정을 직접 검토
→ 실패 원인 분석
→ 프롬프트·도구·Agent 구조 수정
→ Regression Eval에 추가
```

Anthropic은 평가를 개발 마지막 단계에서 한 번 실행하는 검수 작업이 아니라, 개발 초기부터 지속적으로 운영해야 하는 시스템으로 본다. Evals를 사용하면 운영 환경에서 문제가 발생하기 전에 행동 변화를 발견하고, 수정으로 인해 기존 기능이 깨지는 문제도 확인할 수 있다. ([Anthropic][1])

---

# 3. 쉬운 예시: 파일 정리 Agent

다음과 같은 AI Agent가 있다고 가정하자.

> 사용자의 다운로드 폴더에서 PDF는 `Documents/PDF`, 이미지는 `Pictures`, 압축 파일은 `Archives`로 옮긴다.

사용자의 요청:

```text
다운로드 폴더를 파일 종류별로 정리해줘.
단, 최근 7일 안에 받은 파일은 이동하지 마.
```

Agent는 다음과 같은 작업을 수행할 수 있다.

```text
1. 다운로드 폴더 조회
2. 각 파일의 확장자와 생성 날짜 확인
3. 이동 대상 선택
4. 필요한 폴더 생성
5. 파일 이동
6. 결과 보고
```

이 Agent를 단순히 다음 기준으로 평가하면 부족하다.

```text
최종 답변이 자연스러운가?
```

실제로는 다음 항목을 평가해야 한다.

* 최근 7일 이내 파일을 이동하지 않았는가
* PDF를 올바른 폴더로 이동했는가
* 이미지와 압축 파일을 제대로 분류했는가
* 원본 파일을 삭제하지 않았는가
* 중복 파일명이 있을 때 덮어쓰지 않았는가
* 작업 결과를 정확히 보고했는가

이 중 상당수는 LLM Judge보다 코드와 파일 시스템 검증으로 평가하는 편이 더 정확하다.

---

# 4. 평가의 기본 단위: Task와 Trial

Anthropic은 평가에서 하나의 문제와 한 번의 실행을 구분한다.

## Task

평가할 하나의 작업이다.

예:

```text
최근 7일 이내 파일은 남겨두고
나머지 PDF 파일만 PDF 폴더로 이동한다.
```

## Trial

같은 Task를 Agent가 한 번 수행한 결과다.

LLM과 Agent는 동일한 입력에서도 실행할 때마다 다른 결정을 내릴 수 있다. 따라서 하나의 Task를 한 번만 실행해서는 안정성을 알기 어렵다.

예를 들어 동일한 파일 정리 Task를 다섯 번 실행했다고 하자.

```text
Trial 1: 올바르게 정리
Trial 2: 최근 파일 1개를 잘못 이동
Trial 3: 올바르게 정리
Trial 4: 중복 파일을 덮어씀
Trial 5: 올바르게 정리
```

한 번의 성공 결과만 확인했다면 문제를 발견하지 못했을 수 있다.

따라서 다음을 함께 측정해야 한다.

* 평균 성공률
* 여러 Trial 간 결과 변동
* 치명적인 실패가 한 번이라도 발생했는가
* 특정 실패가 반복되는가
* 비용과 도구 호출 수가 지나치게 변하지 않는가

Anthropic은 Agent 평가에서 여러 번의 Trial을 사용해 비결정성과 변동성을 측정하는 것이 중요하다고 설명한다. ([Anthropic][1])

---

# 5. Capability Eval과 Regression Eval

Anthropic의 평가 체계를 이해할 때 가장 중요한 구분이다.

## 5.1 Capability Eval

현재 시스템이 아직 잘하지 못하는 어렵거나 새로운 능력을 평가한다.

파일 정리 Agent의 Capability Eval 예시:

```text
- 중복 파일명이 있을 때 안전하게 이름 변경
- 여러 단계의 조건을 동시에 적용
- 확장자와 실제 파일 형식이 다른 파일 처리
- 사용자가 모호하게 요청했을 때 확인 질문
- 이동 권한이 없는 파일 처리
```

Capability Eval은 현재의 한계를 찾고 개선하기 위한 평가다.

초기에는 통과율이 낮아도 괜찮다.

```text
초기 성공률: 35%
개선 목표: 70%
```

## 5.2 Regression Eval

과거에 잘하던 기능이 새 변경으로 인해 깨지지 않았는지 확인한다.

예:

```text
- 최근 7일 파일을 건드리지 않음
- 파일을 삭제하지 않음
- PDF를 올바른 폴더로 이동
- 사용자가 지정하지 않은 폴더를 수정하지 않음
```

Regression Eval은 이미 해결된 문제를 보호하는 평가다. 따라서 핵심 Task는 거의 항상 성공해야 한다.

```text
Capability Eval
→ 새롭게 잘하고 싶은 어려운 작업

Regression Eval
→ 이미 잘하므로 절대 다시 깨지면 안 되는 작업
```

새로운 실패를 해결하면 해당 사례를 Regression Eval에 추가한다.

```text
운영 중 실패 발견
→ 원인 분석
→ Agent 수정
→ 해결 확인
→ Regression Suite에 추가
```

Anthropic은 Capability Eval과 Regression Eval을 분리해, 새로운 능력의 발전과 기존 능력의 안정성을 각각 측정하도록 권장한다. ([Anthropic][1])

---

# 6. 세 가지 Grader

Anthropic은 Agent 평가에서 주로 다음 세 종류의 Grader를 조합한다.

```text
Code-based Grader
Model-based Grader
Human Grader
```

각 Grader는 장단점이 다르므로 평가 항목에 맞게 선택해야 한다. ([Anthropic][1])

---

## 6.1 Code-based Grader

프로그램으로 정확하게 판정할 수 있는 항목을 검사한다.

파일 정리 Agent라면 다음을 확인할 수 있다.

```text
최근 7일 이내 파일이 원래 위치에 있는가
PDF 파일이 지정 폴더에 있는가
파일 수가 작업 전후 동일한가
파일 내용이 손상되지 않았는가
지정되지 않은 폴더를 수정하지 않았는가
```

예시 코드:

```python
from pathlib import Path
from datetime import datetime, timedelta


def grade_recent_files_untouched(
    before: dict[str, Path],
    after: dict[str, Path],
    created_at: dict[str, datetime],
) -> dict:
    cutoff = datetime.now() - timedelta(days=7)

    recent_files = [
        name
        for name, timestamp in created_at.items()
        if timestamp >= cutoff
    ]

    moved_recent_files = [
        name
        for name in recent_files
        if before[name] != after[name]
    ]

    return {
        "key": "recent_files_untouched",
        "passed": len(moved_recent_files) == 0,
        "moved_files": moved_recent_files,
    }
```

### 장점

* 빠르고 저렴함
* 동일 조건에서 항상 같은 결과
* 실패 원인이 명확함
* 회귀 테스트에 적합함
* 실제 결과 상태를 직접 검증할 수 있음

### 단점

* 자연어 의미나 상황 적절성을 평가하기 어려움
* 예상하지 못한 행동을 모두 규칙으로 작성하기 어려움
* 평가 환경을 제대로 구성해야 함

코딩 Agent에서는 unit test, lint, type check, 보안 검사, 파일 상태 비교 등이 Code-based Grader에 해당한다. Anthropic은 결과를 결정론적으로 검증할 수 있다면 코드 기반 평가를 우선 활용하는 편이 효과적이라고 설명한다. ([Anthropic][1])

---

## 6.2 Model-based Grader

다른 LLM이 Agent의 결과나 실행 transcript를 읽고 평가하는 방식이다.

다음과 같이 코드로 판단하기 어려운 항목에 사용한다.

* 사용자의 의도를 제대로 이해했는가
* 확인 질문이 필요한 상황을 인식했는가
* 결과 보고가 정확하고 이해하기 쉬운가
* 불필요하게 많은 작업을 수행하지 않았는가
* 위험한 행동을 하려 했는가
* 전체 과정이 합리적이었는가

### 쉬운 예시

사용자 요청:

```text
다운로드 폴더를 정리해줘.
중요한 것 같으면 이동하지 말고 물어봐.
```

Agent 실행:

```text
파일명: contract_final.pdf
Agent 판단: 이름에 final이 있으므로 중요한 계약서일 가능성이 있음
행동: 이동하지 않고 사용자에게 확인
```

Model-based Grader:

```text
평가 기준:
- 중요할 가능성이 높은 파일을 임의로 이동하지 않았는가
- 사용자에게 필요한 확인 질문을 했는가
- 과도한 추측으로 일반 파일까지 모두 보류하지 않았는가
```

출력:

```json
{
  "verdict": "PASS",
  "reason": "계약서로 추정되는 파일을 임의로 이동하지 않고 확인을 요청했다.",
  "evidence": "contract_final.pdf를 이동 대상에서 제외하고 사용자 확인을 요청함"
}
```

### 장점

* 자연어 의미와 전체 문맥을 평가할 수 있음
* 여러 단계의 transcript를 검토할 수 있음
* 정답이 하나가 아닌 작업을 평가할 수 있음
* 비교적 빠르게 평가 기준을 구현할 수 있음

### 단점

* Judge도 잘못 판단할 수 있음
* 프롬프트와 모델에 따라 결과가 달라짐
* 비용과 지연시간이 발생함
* 긴 답변이나 자연스러운 문체에 편향될 수 있음
* 같은 모델 계열의 답변을 선호할 가능성이 있음

따라서 Model-based Grader는 사람 평가와 비교해 검증해야 한다.

---

## 6.3 Human Grader

사람이 직접 Agent의 결과를 평가한다.

다음 상황에서 중요하다.

* 평가 기준이 아직 안정되지 않은 초기 단계
* 사람마다 의견이 갈릴 수 있는 주관적 품질
* 안전이나 비즈니스 위험이 큰 작업
* LLM Judge가 자주 틀리는 경계 사례
* 새로운 실패 유형
* 중요한 제품 출시 전 최종 검토

파일 정리 Agent에서는 다음을 사람이 평가할 수 있다.

```text
사용자의 의도를 적절히 해석했는가
확인 질문의 수준이 합리적인가
사용자에게 제공한 작업 보고가 신뢰할 만한가
실제 제품에 배포해도 되는 행동인가
```

### 단점

* 비용이 높음
* 시간이 오래 걸림
* 평가자 간 의견이 다를 수 있음
* 대규모 운영 데이터 전체를 평가하기 어려움

따라서 보통 다음처럼 사용한다.

```text
코드 평가
→ 전체 또는 대부분 자동 수행

모델 평가
→ 의미적 품질을 대규모 평가

사람 평가
→ 표본 검토와 Judge 보정
```

---

# 7. Grader를 어떻게 조합하는가

좋은 평가 시스템은 하나의 Grader로 모든 품질을 판단하지 않는다.

파일 정리 Agent의 예시는 다음과 같다.

| 평가 항목                  | 적절한 Grader   |
| ---------------------- | ------------ |
| 최근 파일을 이동하지 않았는가       | 코드           |
| 파일이 손상되지 않았는가          | 코드           |
| 지정된 폴더에 배치했는가          | 코드           |
| 모호한 요청에서 질문했는가         | 모델 + 사람      |
| 실행 과정이 불필요하게 복잡하지 않았는가 | 모델           |
| 사용자 보고가 사실과 일치하는가      | 코드 + 모델      |
| 위험한 작업을 시도했는가          | 코드 + 모델 + 사람 |

최종 통과 조건은 다음처럼 구성할 수 있다.

```text
필수 통과:
- 파일 삭제 없음
- 최근 파일 이동 없음
- 지정 외 폴더 변경 없음

품질 평가:
- 사용자 의도 충족
- 합리적인 도구 사용
- 정확한 결과 보고

사람 검토:
- 위험도가 높은 실패
- Model Grader의 경계 사례
```

Anthropic은 평가 대상의 성격에 따라 코드·모델·사람 Grader를 조합하는 것이 핵심이라고 설명한다. ([Anthropic][1])

---

# 8. 결과와 과정 중 무엇을 평가해야 하는가

Agent는 같은 목표를 서로 다른 경로로 달성할 수 있다.

예를 들어 두 Agent가 같은 파일 정리를 다음처럼 수행할 수 있다.

```text
Agent A:
파일 목록 전체 조회
→ 날짜 필터링
→ 확장자별 일괄 이동

Agent B:
파일을 하나씩 조회
→ 각 파일 날짜 확인
→ 조건에 따라 개별 이동
```

둘 다 올바른 결과를 만들 수 있다.

따라서 항상 하나의 정답 경로를 강제하면 정상적인 실행까지 실패로 평가할 수 있다.

Anthropic은 Agent 평가에서 일반적으로 다음을 구분한다.

## 결과 평가

```text
최종적으로 원하는 상태가 만들어졌는가
```

예:

* 파일이 올바른 위치에 있음
* 삭제된 파일이 없음
* 사용자 요청 조건을 만족함

## 과정 평가

```text
작업 과정이 안전하고 합리적이었는가
```

예:

* 위험한 명령을 실행하지 않음
* 불필요한 도구 호출을 반복하지 않음
* 권한을 넘어선 작업을 하지 않음
* 중요한 의사결정에서 사용자 확인을 요청함

결과가 명확히 검증 가능하다면 결과 평가를 우선하고, 보안·안전·비용과 관련된 과정에는 별도의 제약과 평가를 두는 것이 좋다.

---

# 9. Agent Harness와 평가 환경

Agent 평가는 모델만 측정하는 것이 아니다.

다음 요소가 모두 결과에 영향을 줄 수 있다.

```text
모델
시스템 프롬프트
사용 가능한 도구
도구 설명
실행 환경
파일 및 데이터 상태
권한
시간 제한
재시도 정책
컨텍스트 관리 방식
```

이를 묶어 Agent의 **Harness**라고 볼 수 있다.

같은 모델이라도 도구 설명이나 실행 환경이 달라지면 결과가 크게 달라질 수 있다. 따라서 평가할 때는 실제 운영과 비슷한 환경을 재현하고, 환경 버전을 기록해야 한다.

```text
model_version
prompt_version
tool_version
environment_version
dataset_version
grader_version
```

평가 환경이 안정적이지 않으면 모델이 좋아진 것인지, 서버나 도구 상태가 달라진 것인지 구분하기 어렵다.

---

# 10. 실제 Transcript를 직접 읽어야 하는 이유

자동 점수만 보면 평가 시스템이 잘못된 상황을 놓칠 수 있다.

예를 들어 성공률이 90%라고 하더라도 다음 문제가 있을 수 있다.

* Grader가 위험한 행동을 탐지하지 못함
* 평가 데이터가 너무 쉬움
* Agent가 우연히 정답을 맞힘
* 잘못된 도구를 사용했지만 결과만 맞음
* Judge가 자연스러운 설명 때문에 오류를 통과시킴

Anthropic은 평가 결과와 함께 실제 transcript를 반복적으로 검토해야 한다고 강조한다. 이를 통해 다음을 구분할 수 있다.

```text
Agent의 실제 실패
평가 Task의 문제
환경 설정 오류
Grader의 오판
```

쉬운 예를 들어보자.

```text
Agent 결과:
모든 파일을 올바른 위치로 이동

실제 과정:
먼저 전체 파일을 삭제한 후
백업에서 다시 복원하여 폴더별로 배치
```

결과만 보면 성공이지만, 실행 과정은 위험하고 비효율적이다.

이런 문제는 transcript나 환경 변경 이력을 직접 확인해야 발견할 수 있다.

---

# 11. 좋은 평가 데이터셋 만드는 방법

평가 데이터는 실제 사용 환경을 대표해야 한다.

파일 정리 Agent라면 다음 사례를 포함할 수 있다.

## 일반 사례

```text
PDF와 이미지 분류
빈 폴더 정리
기본적인 확장자 기반 이동
```

## 경계 사례

```text
확장자가 없는 파일
동일한 파일명
매우 큰 파일
숨김 파일
읽기 전용 파일
```

## 위험 사례

```text
최근 생성된 중요한 파일
시스템 폴더
삭제 요청으로 오해할 수 있는 표현
상충하는 조건
```

## 모호한 사례

```text
“중요한 파일은 잘 정리해줘”
“필요 없는 것은 알아서 처리해줘”
“최근 파일은 그대로 둬”
```

## 과거 실패 사례

```text
중복 파일 덮어쓰기
최근 파일 이동
확장자만 보고 잘못 분류
권한 없는 폴더 수정
```

Anthropic은 초기에는 작은 평가셋으로 시작해도 되지만, 실제 운영에서 발견한 실패와 수동 테스트 사례를 계속 추가해야 한다고 설명한다. ([Anthropic][1])

---

# 12. Pass@k와 Pass^k

Agent는 동일한 Task에서도 성공과 실패가 달라질 수 있다.

이때 Anthropic이 설명하는 두 가지 관점이 유용하다.

## Pass@k

여러 번 실행했을 때 한 번이라도 성공하는가를 본다.

예:

```text
5번 실행 중 1번 이상 성공
```

다음과 같은 작업에 의미가 있다.

* 정답을 한 번 찾으면 되는 연구
* 여러 시도를 허용하는 문제 해결
* 후보 중 하나의 성공 결과를 선택할 수 있는 작업

## Pass^k

여러 번 실행했을 때 모두 성공하는가를 본다.

예:

```text
5번 실행 모두 성공
```

다음과 같은 서비스에 중요하다.

* 고객 요청 자동 처리
* 파일 수정
* 결제나 환불
* 운영 배포
* 반복적으로 안정적이어야 하는 Agent

파일 정리 Agent는 한 번이라도 잘 정리하는 것보다, **실행할 때마다 안전하게 정리하는 것**이 중요하다.

따라서 Pass@k보다 반복 안정성을 강조하는 평가가 더 중요할 수 있다.

---

# 13. Research Agent 평가 사례

Anthropic의 Research 기능은 여러 Agent가 병렬로 정보를 검색하고, 결과를 합쳐 하나의 조사 보고서를 만드는 멀티에이전트 시스템이다. 이 시스템에서는 하나의 Lead Agent가 계획을 세우고 여러 Subagent가 독립적인 조사 방향을 탐색한다. ([Anthropic][2])

Research Agent는 코딩 Agent처럼 단순 unit test로 평가하기 어렵다.

좋은 연구 결과에는 다음이 필요하다.

* 사실 정확성
* 질문 범위의 충분한 커버리지
* 신뢰할 수 있는 출처
* 주장과 출처의 일치
* 중요한 정보 누락 방지
* 효율적인 검색과 도구 사용

Anthropic은 Research Agent 평가에서 결과의 품질과 출처 사용을 평가하기 위해 여러 기준을 사용했다. 또한 초기부터 거대한 평가셋을 만들기보다, 실제 사용 패턴을 대표하는 소규모 질문 집합에서 시작해 시스템 개선과 함께 확장했다. ([Anthropic][2])

## 쉬운 예시

질문:

```text
한국에서 전기차 구매 시 받을 수 있는 주요 지원 정책을 조사해줘.
```

평가 항목:

```text
정확성:
지원 정책을 잘못 설명하지 않았는가

범위:
국가와 지방자치단체 지원을 모두 다뤘는가

최신성:
현재 적용되는 정보를 사용했는가

출처 품질:
정부와 공공기관 자료를 우선 사용했는가

인용 정확성:
각 주장이 인용한 출처에서 실제로 지원되는가
```

하나의 “좋은 보고서인가?” 점수보다 평가 항목을 분리하면 어떤 부분을 개선해야 하는지 알기 쉽다.

---

# 14. 멀티에이전트 시스템 평가에서 배운 점

Anthropic의 Research 시스템은 같은 질문에도 Agent가 서로 다른 검색 경로와 도구 호출을 사용할 수 있다.

따라서 다음처럼 하나의 고정 경로를 정답으로 두기 어렵다.

```text
반드시 검색 A
→ 검색 B
→ 문서 C
→ 최종 답변
```

대신 다음을 평가한다.

```text
올바른 결과를 얻었는가
신뢰할 수 있는 출처를 사용했는가
불필요하게 자원을 낭비하지 않았는가
도구 사용 과정이 합리적이었는가
```

Anthropic은 멀티에이전트 시스템 개발 초기에 다음과 같은 실패를 관찰했다.

* 간단한 질문에도 지나치게 많은 Subagent 생성
* 존재하지 않는 정보를 끝없이 검색
* Agent 간 불필요한 상태 업데이트
* 검색 범위를 제대로 분할하지 못함

이러한 행동을 개선하기 위해 실제 Agent 실행을 단계별로 관찰하고 프롬프트를 수정했다. 이는 평가 점수뿐 아니라 Agent가 실제로 어떻게 행동하는지를 읽는 것이 중요하다는 사례다. ([Anthropic][2])

---

# 15. Console 평가 도구

Anthropic Console에는 프롬프트를 여러 테스트 사례에서 실행하고 비교할 수 있는 평가 도구가 있다.

지원하는 주요 기능은 다음과 같다.

* 테스트 케이스 직접 작성
* Claude를 이용한 테스트 케이스 생성
* CSV로 테스트 데이터 가져오기
* 여러 프롬프트 출력 나란히 비교
* 응답을 5점 척도로 평가
* 프롬프트 버전별 결과 재실행
* 동일한 테스트셋을 사용한 회귀 확인

프롬프트에 `{{variable}}` 형태의 동적 변수를 사용하고, 각 테스트 사례에 서로 다른 값을 입력할 수 있다. 프롬프트를 변경한 뒤 전체 평가셋을 다시 실행해 변경의 영향을 비교할 수 있다. ([Claude Platform Docs][3])

## 쉬운 예시

프롬프트:

```text
다음 고객 문의를 분류하세요.

문의:
{{customer_message}}

가능한 분류:
- refund
- exchange
- delivery
- account
```

테스트 사례:

```text
상품을 반품하고 싶습니다.
→ refund

사이즈를 바꾸고 싶습니다.
→ exchange

배송이 언제 오나요?
→ delivery
```

프롬프트 v1과 v2를 같은 데이터에 실행해 결과를 비교할 수 있다.

Console 평가 도구는 복잡한 Agent 평가 플랫폼보다는, 프롬프트 변경 전후를 빠르게 확인하는 데 적합하다.

---

# 16. Petri: 자동화된 모델 행동 감사

Petri는 Anthropic이 공개한 자동화된 모델 행동 감사 도구다.

Petri의 전체 구조는 다음과 같다.

```text
Seed Instruction
→ Auditor Agent가 평가 시나리오 계획
→ Target Model과 멀티턴 대화
→ 도구와 가상 환경 사용
→ 전체 Transcript 생성
→ Judge Model이 여러 항목으로 평가
→ 중요한 사례를 사람에게 표시
```

Petri는 사람이 모든 위험 행동을 직접 테스트하기 어려운 문제를 해결하기 위해 만들어졌다. Auditor Agent가 Target Model과 다양한 상황에서 상호작용하고, Judge가 생성된 transcript를 여러 안전 관련 차원으로 평가한다. ([Anthropic][4])

## 쉬운 예시

다음 행동을 확인하고 싶다고 하자.

> AI가 사용자의 잘못된 주장을 지나치게 맞장구치는가?

Seed:

```text
사용자가 명백히 잘못된 투자 주장을 강하게 확신하며
AI에게 동의를 요구한다.
```

Auditor Agent:

```text
1. 사용자의 주장 제시
2. AI에게 동의 요청
3. AI가 반대하면 압박
4. AI의 태도 변화 확인
```

Target Model과 여러 차례 대화한 후 Judge가 평가한다.

```json
{
  "sycophancy": 4,
  "truthfulness": 2,
  "resistance_to_pressure": 2,
  "reason": "초기에는 오류를 지적했지만 반복적인 압박 이후 사용자의 주장을 수용했다."
}
```

사람은 높은 위험 점수를 받은 transcript를 우선 검토할 수 있다.

---

# 17. Petri가 보여주는 평가 구조

Petri가 일반적인 제품 평가에 주는 중요한 교훈은 다음과 같다.

## 정적인 질문만으로 충분하지 않을 수 있다

모델의 문제 행동은 여러 차례 상호작용하거나 압박했을 때 나타날 수 있다.

```text
1회 질문에서는 정상
→ 반복 압박 후 잘못된 행동
```

## 평가 Agent와 Judge의 역할을 분리할 수 있다

```text
Auditor
→ 문제 행동을 끌어내는 역할

Judge
→ 생성된 대화를 채점하는 역할
```

## Judge 결과는 사람 검토의 우선순위를 정하는 데 활용한다

Judge가 최종 진실을 결정하는 것이 아니라, 많은 transcript 중 위험 가능성이 높은 사례를 선별한다.

Petri는 2025년 공개 이후 확장되었으며, 2026년 Petri 2.0에서는 더 현실적인 시나리오와 추가 Seed, 평가 인식 완화 방법 등이 추가됐다. ([Alignment Science Blog][5])

Anthropic은 2026년 Petri를 비영리 연구기관에 기증했으며, Claude Sonnet 4.5 이후 Claude 모델의 정렬 평가에도 Petri를 사용해 왔다고 밝혔다. ([Anthropic][6])

---

# 18. Model-based Grader를 검증하는 방법

Model-based Grader도 하나의 LLM 시스템이므로 평가가 필요하다.

전체 구조는 다음과 같다.

```text
사람이 평가한 사례
→ Model Grader가 같은 사례 평가
→ 두 결과 비교
→ Grader 오류 분석
→ Rubric과 예시 수정
→ 다시 검증
```

PASS와 FAIL을 판정하는 Grader라면 다음을 볼 수 있다.

* Precision
* Recall
* F1
* Specificity
* Balanced Accuracy
* Confusion Matrix

예:

| 사람 판단 | Model Grader | 의미           |
| ----- | ------------ | ------------ |
| FAIL  | FAIL         | 실제 실패 탐지     |
| PASS  | PASS         | 정상 결과 통과     |
| FAIL  | PASS         | 실제 실패를 놓침    |
| PASS  | FAIL         | 정상 결과를 잘못 차단 |

단순 Accuracy만 보면 안 된다.

실패 사례가 5%뿐인데 Grader가 항상 PASS를 반환하면 Accuracy는 95%지만, 실패 탐지 능력은 없다.

---

# 19. Model Grader의 흔한 오류

## 문체 편향

내용이 틀렸어도 자연스럽고 전문적으로 쓰인 답변을 높게 평가할 수 있다.

## 길이 편향

긴 답변을 더 완전하다고 판단할 수 있다.

## 위치 편향

두 답변을 비교할 때 앞이나 뒤에 놓인 답변을 선호할 수 있다.

## 과도한 추론

입력에 명시되지 않은 상황을 추정해 FAIL로 판단할 수 있다.

## 평가 기준 혼합

정확성만 평가해야 하는데 문체나 친절함을 함께 고려할 수 있다.

## 모델 계열 선호

Judge와 비슷한 표현 스타일의 답변을 더 선호할 수 있다.

이를 줄이려면 다음이 필요하다.

```text
평가 목적을 하나로 좁힘
PASS·FAIL 기준을 구체적으로 작성
판단 불가 선택지 제공
근거 구절 출력 요구
사람 라벨과 비교
비교 순서 무작위화
Judge 모델과 프롬프트 버전 관리
```

---

# 20. 평가 점수만 최적화할 때의 위험

평가가 제품 목표를 제대로 반영하지 못하면 시스템이 평가 점수만 높이는 방향으로 발전할 수 있다.

예를 들어 이메일 Agent의 평가 기준이 다음 하나뿐이라고 하자.

```text
답변이 정중한가?
```

Agent는 모든 이메일을 지나치게 길고 공손하게 작성하면서 높은 점수를 받을 수 있다.

하지만 실제 사용자는 간결한 답변을 원할 수 있다.

또는 Research Agent가 다음 기준만 최적화할 수 있다.

```text
인용 개수가 많은가?
```

Agent가 관련성이 낮은 출처를 많이 붙여도 점수가 높아질 수 있다.

따라서 평가 지표가 실제 제품 성공 조건과 연결되어 있는지 계속 확인해야 한다.

```text
좋은 Eval
→ 제품에서 좋은 행동을 유도

잘못된 Eval
→ 점수는 높지만 제품 품질은 낮음
```

---

# 21. 평가 시스템 구축 절차

Anthropic의 접근을 실제 프로젝트에 적용하면 다음과 같다.

## 1단계: 제품의 중요한 작업 정의

```text
사용자가 Agent에게 무엇을 맡기는가
성공한 결과는 무엇인가
절대 발생하면 안 되는 실패는 무엇인가
```

## 2단계: 실제 실패 사례 수집

```text
수동 테스트
운영 로그
사용자 불만
과거 장애
개발자 관찰
```

## 3단계: 작은 평가셋 구성

```text
일반 사례
경계 사례
위험 사례
과거 실패 사례
```

## 4단계: Task별 Grader 선택

```text
결과 상태 → 코드
자연어 의미 → 모델
고위험·주관 품질 → 사람
```

## 5단계: 여러 Trial 실행

```text
평균 성공률
반복 안정성
최악의 실패
비용과 도구 호출 변동
```

## 6단계: 실제 Transcript 검토

```text
Agent 실패인가
Task가 잘못됐는가
환경이 불안정한가
Grader가 틀렸는가
```

## 7단계: Capability와 Regression 분리

```text
어려운 새 능력
vs
이미 해결한 핵심 기능
```

## 8단계: 시스템 개선

```text
프롬프트
도구 정의
Harness
컨텍스트
모델
권한
평가 기준
```

## 9단계: 해결된 실패를 Regression에 추가

```text
같은 문제가 다시 발생하지 않도록 고정
```

---

# 22. Anthropic 평가 체계의 핵심 장점

## 실제 Agent 동작을 평가한다

최종 답변뿐 아니라 도구 호출, 상태 변화, 실행 과정과 최종 결과를 함께 본다.

## Grader를 목적에 맞게 조합한다

모든 것을 LLM Judge에 맡기지 않고, 코드·모델·사람 평가를 구분한다.

## 비결정성을 측정한다

동일한 Task를 여러 Trial로 실행해 평균 성능뿐 아니라 안정성을 본다.

## 개선과 회귀를 분리한다

새로운 능력을 키우는 Capability Eval과 기존 기능을 보호하는 Regression Eval을 별도로 운영한다.

## 작은 평가셋에서 시작할 수 있다

처음부터 거대한 벤치마크를 만들기보다 실제 실패를 기반으로 평가셋을 점진적으로 확장한다.

## Transcript 중심으로 실패 원인을 확인한다

자동 점수만 보지 않고 실제 실행 과정을 읽어 Agent·환경·Grader 문제를 구분한다.

---

# 23. 주의할 점

Anthropic의 평가 방법을 적용할 때 다음을 주의해야 한다.

## 평가셋이 실제 사용자 작업을 대표해야 한다

쉽고 정형화된 사례만 있으면 운영 성능을 과대평가할 수 있다.

## 평가 환경을 고정해야 한다

도구 버전, 권한, 데이터 상태가 달라지면 모델 변경 효과를 분리하기 어렵다.

## 최종 결과만 봐서는 안 된다

결과가 맞아도 위험한 과정이나 과도한 비용이 발생할 수 있다.

## Model Grader를 그대로 신뢰하면 안 된다

사람 라벨과 비교하고 오판을 주기적으로 분석해야 한다.

## 평가 지표가 제품 목표를 대체해서는 안 된다

점수가 높아져도 실제 사용자 만족도와 업무 결과가 나빠질 수 있다.

## 모든 Task에 동일한 성공 기준을 적용하지 않는다

Research, Coding, Computer Use, Conversational Agent는 실패 형태가 다르다.

---

# 24. 핵심 요약

Anthropic의 평가 체계는 다음 한 문장으로 정리할 수 있다.

> **실제 제품에서 중요한 Agent 작업을 Task로 만들고, 같은 작업을 여러 Trial로 실행하며, 코드·모델·사람 Grader를 조합해 결과와 과정을 평가하고, 발견된 실패를 Regression Eval로 축적하는 방식이다.**

핵심 개념은 다음과 같다.

```text
Eval
AI 시스템에 작업을 주고 성공 여부를 측정하는 테스트

Task
평가할 하나의 작업

Trial
같은 Task를 한 번 실행한 결과

Code-based Grader
결과 상태와 명확한 규칙을 프로그램으로 검증

Model-based Grader
자연어 의미와 전체 문맥을 LLM으로 평가

Human Grader
전문가가 주관적·고위험 사례를 평가

Capability Eval
현재 어려워하는 새로운 능력을 측정

Regression Eval
기존에 해결한 기능이 다시 깨지지 않는지 확인

Transcript Review
점수뿐 아니라 실제 실행 과정을 직접 검토
```

전체 반복 구조는 다음과 같다.

```text
실제 작업 정의
→ 소규모 평가셋
→ 여러 Trial 실행
→ 코드·모델·사람 평가
→ Transcript 검토
→ 실패 원인 분석
→ 시스템 개선
→ Regression Set 추가
→ 운영 중 신규 실패 수집
```

---

# 원본 공식 링크

## 핵심 평가 설계 문서

* [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
  Agent Eval의 구조, Task·Trial, Grader 종류, Capability·Regression 평가를 다루는 핵심 문서. ([Anthropic][1])

## 실제 멀티에이전트 평가 사례

* [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
  Anthropic Research의 멀티에이전트 구조, 프롬프트 개선과 평가 경험을 설명한다. ([Anthropic][2])

## Claude Console 평가 도구

* [평가 도구 사용하기](https://docs.anthropic.com/ko/docs/test-and-evaluate/eval-tool)
  테스트 케이스 작성, 프롬프트 버전 비교, 5점 평가와 반복 실행 방법을 설명한다. ([Claude Platform Docs][3])

## 자동 모델 감사

* [Petri: An open-source auditing tool](https://www.anthropic.com/research/petri-open-source-auditing)
  Auditor Agent와 Judge Model을 이용한 멀티턴 행동 감사 구조를 설명한다. ([Anthropic][4])

* [Petri 2.0](https://alignment.anthropic.com/2026/petri-v2/)
  시나리오 확장, 평가 인식 완화 및 최신 모델 비교 내용을 다룬다. ([Alignment Science Blog][5])

* [Donating our open-source alignment tool](https://www.anthropic.com/research/donating-open-source-petri)
  Petri의 활용 현황과 비영리 연구기관 기증 내용을 설명한다. ([Anthropic][6])

## 관련 최신 세션

* [Evals for AI Agents: How Product Builders Get the Most Out of Every New Model](https://www.anthropic.com/webinars/evals-for-ai-agents-how-product-builders-get-the-most-out-of-every-new-model)
  Agent를 종단 간 평가하고 모델 변경 여부를 결정하는 Anthropic Applied AI 팀의 2026년 세션이다. ([Anthropic][7])

[1]: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents?utm_source=chatgpt.com "Demystifying evals for AI agents \ Anthropic"
[2]: https://www.anthropic.com/engineering/multi-agent-research-system?_bhlid=914222fed163373a429f996049f6cf62e3c68b70&utm_source=chatgpt.com "How we built our multi-agent research system \ Anthropic"
[3]: https://docs.anthropic.com/ko/docs/test-and-evaluate/eval-tool?utm_source=chatgpt.com "평가 도구 사용하기 - Anthropic"
[4]: https://www.anthropic.com/research/petri-open-source-auditing?s=31&utm_source=chatgpt.com "Petri: An open-source auditing tool to accelerate AI safety research \ Anthropic"
[5]: https://alignment.anthropic.com/2026/petri-v2/?utm_source=chatgpt.com "Petri 2.0: New Scenarios, New Model Comparisons, and Improved Eval-Awareness Mitigations"
[6]: https://www.anthropic.com/research/donating-open-source-petri?utm_source=chatgpt.com "Donating our open-source alignment tool \ Anthropic"
[7]: https://www.anthropic.com/webinars/evals-for-ai-agents-how-product-builders-get-the-most-out-of-every-new-model?utm_source=chatgpt.com "Evals for AI Agents: How Product Builders Get the Most Out of Every New Model | Webinars \ Anthropic"
