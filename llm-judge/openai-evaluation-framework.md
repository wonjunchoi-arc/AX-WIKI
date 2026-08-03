---
type: Guide
title: OpenAI 평가 프레임워크
description: OpenAI의 Specify·Measure·Improve 평가 철학, Golden Set, Error Analysis, Rubric, Grader 종류(String Check/Text Similarity/Python/Score Model/Label Model/Multi), Evals API, PaperBench의 계층적 Rubric과 Judge Benchmark를 정리한 가이드.
resource: https://openai.com/index/evals-drive-next-chapter-of-ai/
tags:
- llm-judge
- openai
- evaluation
- graders
timestamp: '2026-08-03T00:00:00+09:00'
---

# 개요

[LLM Judge 개요](overview.md)의 공통 개념을 OpenAI가 어떤 구체적 철학·API로 구현했는지 정리한다. 원본은 [/raw/llm-judge/openai-evaluation-2026-08.md](/raw/llm-judge/openai-evaluation-2026-08.md)에 있다.

OpenAI는 eval을 "모호한 제품 목표를 구체적이고 명시적인 기준으로 바꾸는" 체계로 본다. 핵심 질문은 다음이다.

> 우리의 AI 시스템은 실제 업무 환경에서 우리가 기대하는 결과를 얼마나 일관되게 만들어내는가?

전체 과정은 **Specify(무엇이 좋은 결과인지 정의) → Measure(실제 환경과 유사한 조건에서 측정) → Improve(오류를 분석하고 시스템 개선)** 세 단계로 요약된다.

# Frontier Eval과 Contextual Eval

* **Frontier Eval** — 범용 모델이 수학·코딩·과학적 추론·도구 사용·안전성 등 여러 영역에서 어느 정도 능력을 갖는지 측정. 모델 자체의 전반적 능력 비교에 유용하다.
* **Contextual Eval** — 특정 회사·제품·업무 흐름 안에서 AI가 얼마나 잘 작동하는지 평가(우리 회사의 고객 문의를 정확히 분류하는가 등).

범용 벤치마크 점수가 높아도 특정 기업의 실제 업무를 잘 수행한다는 보장은 없으므로, 각 조직은 자신의 제품·업무·운영 환경에 맞는 contextual eval을 직접 만들어야 한다.

# Specify: 무엇이 좋은 결과인지 정의한다

## 목적을 평범한 문장으로 정의

"적격 고객의 문의 이메일을 브랜드 문체를 지키면서 실제 데모 일정으로 전환한다"처럼, 입력·결과·제약을 포함한 목적 문장을 먼저 쓴다. **도메인 전문가와 주요 이해관계자가 기술 담당자와 함께** 성공 기준을 정의해야 한다 — 영업 이메일이라면 AI 엔지니어뿐 아니라 실제 영업 담당자가 참여해야 한다.

## 업무 흐름을 단계별로 분해

전체 업무를 단계로 나누고, 각 단계에서 성공/실패/절대 금지 오류를 정의한다.

| 단계 | 성공 | 실패 |
|---|---|---|
| 일정 추출 | 화·수 오후 가능을 인식 | 월요일 가능으로 잘못 해석 |
| 가격 요청 | 가격 자료 제공 약속 | 가격 요청을 누락 |
| 일정 확정 | 가능한 시간 요청 | 임의로 오후 2시 확정 |
| 문체 | 정중하고 간결함 | 과도하게 공격적이거나 장황함 |

# Golden Set

도메인 전문가가 판단한 대표 입력과 기대 결과의 모음이다. 완성된 정답 문장 하나만 저장할 필요는 없다 — 반드시 포함해야 하는 의미, 금지되는 행동, 허용되는 표현 범위를 저장하는 편이 자연어 생성 작업에는 더 적합하다.

```json
{
  "input": {"email": "다음 주 화요일 또는 수요일 오후 데모를 원합니다."},
  "expected": {
    "required": ["데모 가능 여부 답변", "화요일 또는 수요일 오후 조건 반영", "구체적인 시간 확인"],
    "forbidden": ["고객이 말하지 않은 날짜 생성", "특정 시간을 임의 확정"]
  }
}
```

Golden set은 고정 문서가 아니라 조직의 전문가 판단이 계속 축적되는 **살아 있는 기준**이다 — [LangSmith Dataset](langsmith-evaluation-framework.md#dataset)·[Anthropic 평가 데이터셋](anthropic-agent-evaluation.md#평가-데이터셋-구성)과 동일한 위치의 개념을, OpenAI는 "전문가 판단"이라는 출처를 더 강조해서 부른다.

# Error Analysis

완벽한 평가 기준을 처음부터 만들기는 어려우므로, 초기 시스템 출력 약 50~100개를 사람이 직접 읽고 실패 유형과 빈도를 정리한다.

```text
E01 고객이 요청하지 않은 시간을 임의로 확정   — 12건
E02 가격 문의를 누락                          — 8건
E03 회사 정책에 없는 할인 약속                — 4건
E04 다음 행동을 제시하지 않음                 — 17건
```

"전반적인 이메일 품질 3.8/5" 같은 종합 점수는 무엇이 문제인지 알려주지 않는다. 오류별로 측정하면(일정 조건 위반률 12%, 가격 문의 누락률 8% 등) 개선 방향이 분명해지고, 프롬프트 변경 전후로 **오류 유형별** 비교가 가능해진다(예: 일정 조건 위반률 12%→3%지만 허위 할인 약속률은 4%→4%로 그대로 — 무엇이 해결되고 무엇이 안 됐는지 구분).

# Measure: 실제 환경과 유사하게 평가한다

평가 환경은 데모나 프롬프트 플레이그라운드가 아니라 실제 운영 조건과 유사해야 한다 — 문장이 짧고 불완전한 이메일, 표현이 모호한 이메일, 여러 요청이 섞인 이메일, 날짜·시간이 충돌하는 이메일, 감정적인 고객 이메일, 드물지만 실패 비용이 큰 사례를 평가셋에 포함해야 한다.

# Rubric

결과를 평가하는 구체적 기준. 좋은 rubric은 무엇을 평가하는지 분명하고, PASS/FAIL 경계가 구체적이며, 다른 평가 항목과 혼합되지 않고, 실패 근거를 설명할 수 있으며, 제품 목표와 직접 연결된다. "이메일 길이가 200자 이하인가?" 같은 피상적 기준만 두면, 길이는 지켰지만 중요한 가격 문의를 누락하는 식으로 전체 제품 목표를 놓칠 수 있다 — [공통 원칙의 rubric 설계](overview.md#좋은-judge를-설계하는-원칙)에서 말한 "평가 축을 구체적으로 분리"의 반대 사례다.

# LLM Judge

전문가가 쓰는 rubric을 바탕으로 대량의 출력을 자동 채점한다.

```json
{"verdict": "FAIL", "reason": "고객은 수요일 오전만 가능하다고 했지만 오후 2시로 확정했다.", "evidence": "수요일 오후 2시"}
```

LLM grader로 평가를 확장할 수 있지만, **도메인 전문가가 Judge 정확성을 정기적으로 감사하고 실제 시스템 로그도 직접 검토해야 한다** — LLM Judge는 최종 진실 판별기가 아니라 사람 평가를 확장하는 도구다.

# Improve: 오류를 시스템 개선으로 연결한다

평가에서 발견된 오류는 프롬프트, 입력 데이터 구성, 검색·컨텍스트 접근, 도구 사용 방식, 모델, 후처리 로직, 평가 기준 자체를 고치는 데 쓴다. 한 지표가 개선됐다고 바로 배포하면 안 된다 — 예를 들어 임의 일정 확정률이 12%→3%로 좋아져도 평균 답변 길이가 120자→280자로 늘었다면 다른 지표에서 회귀가 생긴 것이다. 개선 중 새로 발견한 오류는 error analysis와 평가 기준에 계속 추가한다.

# Data Flywheel

운영 데이터를 다시 평가·개선에 활용하는 반복 구조다.

```text
실제 사용자 입력 → AI 출력 → 결과·사용자 행동 기록
→ 문제 사례 샘플링 → 전문가 검토
→ Golden Set·Error Taxonomy 업데이트 → 프롬프트·도구·모델 개선 → 다시 운영
```

예를 들어 "자료만 요청하고 미팅은 원하지 않는" 고객 이메일을 AI가 "계약을 위해 미팅을 예약하겠습니다"로 잘못 답했다면, 이를 "고객 의도 과잉 해석"이라는 새 오류 유형으로 등록하고 Golden Set에 추가해 다음 프롬프트 버전의 회귀 테스트에 포함시킨다. 이는 [LangSmith의 Online Evaluation 루프](langsmith-evaluation-framework.md#online-evaluation), [Anthropic의 Regression Eval 추가 루프](anthropic-agent-evaluation.md#capability-eval과-regression-eval)와 본질적으로 같은 패턴이다.

# Eval과 A/B 테스트의 차이

Eval은 "답변이 왜 실패했는가, 어떤 품질 항목이 개선됐는가"를 묻고, A/B 테스트는 "실제 사용자 행동이 좋아졌는가, 미팅 예약률·이탈률·전환율이 개선됐는가"를 묻는다. 신규 프롬프트가 eval에서 가격 문의를 더 잘 처리해도, A/B에서 실제 데모 예약률은 변화 없을 수 있다 — 품질 개선과 비즈니스 효과는 별개로 확인해야 한다. Eval은 A/B 테스트를 대체하지 않고 보완한다.

# PaperBench: 계층적 Rubric

PaperBench는 AI Agent의 연구 재현 능력(논문 이해→코드베이스 개발→실험 실행→결과 재현)을 평가하는 벤치마크로, ICML 2024 Spotlight/Oral 논문 20개를 처음부터 재현시켰다. "논문을 잘 재현했는가?" 하나의 점수로는 어디서 실패했는지 알 수 없으므로, 각 작업을 데이터/모델/학습/평가 하위 작업으로 계층적으로 분해했다.

```text
논문 재현
├─ 데이터 (다운로드, 전처리, 분할)
├─ 모델 (아키텍처, 손실 함수, 초기화)
├─ 학습 (하이퍼파라미터, 학습 루프, 체크포인트)
└─ 평가 (지표 계산, 실험 실행, 결과 비교)
```

총 8,316개의 개별 채점 가능 항목이 각 논문 저자와 함께 작성됐다. 핵심 원칙: **복잡한 품질을 하나의 모호한 질문으로 평가하지 말고, 실제 성공을 구성하는 세부 항목으로 분해한다.** 이 원칙은 일반 서비스에도 그대로 적용된다 — "이 고객 답변은 좋은가?" 대신 "질문을 이해했는가 / 정책을 올바르게 선택했는가 / 정책을 정확히 전달했는가 / 없는 내용을 만들지 않았는가 / 다음 행동을 안내했는가 / 문체가 적절한가"로 나누면, "질문 이해와 정책 선택은 잘하지만 환불 가능 기간을 잘못 설명한다"처럼 구체적 개선 지점이 드러난다.

# Judge Benchmark: Judge도 평가해야 한다

8,316개 항목을 사람이 모두 채점하기 어려워 rubric 기반 LLM Judge를 만들었지만, OpenAI는 Judge를 그대로 신뢰하지 않고 **Judge 자체의 정확성을 검증하는 별도 벤치마크**를 만들었다.

```text
사람이 평가한 기준 데이터 → Judge 평가 → 사람과 Judge 비교
→ False Positive·False Negative 분석 → Rubric·예시·모델 수정 → 재검증
```

예: AI 요약이 원문에 없는 매출 수치를 만들어냈을 때 사람은 FAIL로 판단했지만, Judge는 "전체 의미가 자연스럽고 일관됨"이라는 이유로 PASS를 줬다 — Judge가 문장의 자연스러움에 속아 사실 오류를 놓친 사례다. **평가 모델도 하나의 AI 모델이므로 그 자체에 대한 검증이 필요하다**는 것이 PaperBench가 보여주는 핵심 원칙이며, [공통 원칙의 Judge 검증](overview.md#좋은-judge를-설계하는-원칙)을 대규모로 실증한 사례다.

# Graders: 평가 철학의 API 구현

OpenAI Evals API가 제공하는 6종의 grader.

| Grader | 방식 | 적합한 경우 |
|---|---|---|
| String Check | 문자열 정확 일치 | 고정 라벨 분류, 정확한 명령어 반환 |
| Text Similarity | cosine, fuzzy match, BLEU/GLEU/METEOR/ROUGE 등 | 기준 답안과의 표현 유사도(단독 기준으로는 한계 — 표현이 달라도 정답일 수 있고 비슷해도 사실이 틀릴 수 있음) |
| Python | 직접 작성한 Python 코드로 채점 | JSON 구조, 필수 필드, 문자 수, 숫자 범위, 허용 라벨, 금지 문구, 도구 호출 결과 |
| Score Model | 모델이 0~1 사이 숫자 점수 부여 | 요청 충족·사실성·문체처럼 연속적 품질 |
| Label Model | 모델이 PASS/MINOR_ISSUE/FAIL/UNKNOWN 등 사전 정의 라벨 선택 | 질문 미응답, 사실 생성, 정책 충돌처럼 독립적 분류 문제 |
| Multi Grader | 여러 grader 결과를 가중합으로 결합 | 형식 20%+요청 충족 35%+사실성 35%+문체 10% 같은 종합 점수 |

Multi Grader로 종합할 때도 **치명적 오류는 가중 평균으로 상쇄되지 않도록 별도 필수 통과 조건**을 둬야 한다("허위 정보 생성 = 종합 점수와 무관하게 최종 FAIL").

# Evals API

```text
Eval
├─ Data Source  — 평가 데이터의 스키마
├─ Graders      — 출력 채점 방식
└─ Runs         — 모델 A/B, 프롬프트 v1/v2 등 여러 조건
```

하나의 평가 정의를 만들고, 서로 다른 모델·파라미터로 여러 run을 실행해 요청 충족률, 사실 오류율, 평균 점수, 비용, 토큰, 응답 시간을 비교한다. LangSmith의 [Dataset→Target→Evaluator→Experiment](langsmith-evaluation-framework.md#기본-구성요소-dataset--target--evaluator--experiment) 구조와 개념적으로 대응한다 — Eval의 Data Source가 Dataset, Graders가 Evaluator, 개별 Run이 Experiment에 해당한다.

# 평가 체계 전체 흐름 (13단계)

```text
1. AI 시스템의 실제 목적 정의
2. 도메인 전문가·기술 담당자가 좋은 결과와 치명적 실패 정의
3. 대표 사례를 Golden Set으로 구축
4. 초기 출력 50~100개를 사람이 검토
5. 반복 오류를 Error Taxonomy로 정리
6. 실제 운영과 유사한 평가 환경 구축
7. 오류별 Rubric과 평가 방법 정의
8. 코드·LLM Judge·사람 평가를 조합
9. 프롬프트·모델·도구 변경 전후 비교
10. Judge 자체도 사람 평가와 비교해 검증
11. 운영 입력·출력·결과를 기록
12. 신규 실패를 Golden Set과 Error Analysis에 추가
13. 평가 체계와 AI 시스템을 함께 지속 개선
```

# 주의할 점

하나의 종합 점수만 보지 않는다(평균은 좋아져도 치명적 오류가 늘 수 있음), 평가 데이터가 실제 환경을 대표해야 한다, LLM Judge가 사람을 완전히 대체하지 않는다(전문가가 정기적으로 Judge·시스템 로그를 검토), Rubric이 길이·문체·형식 같은 피상적 기준에 치우치지 않아야 한다, 평가 체계 자체도 모델·데이터·제품 목표가 바뀌면 함께 갱신해야 한다, Eval이 A/B 테스트·사용자 피드백·전환율 같은 실제 비즈니스 지표를 완전히 대체하지 않는다.

# 핵심 요약

> 도메인 전문가와 함께 좋은 결과를 구체적으로 정의하고, 실제 환경에서 반복 측정하며, 실패를 error taxonomy와 golden set에 축적해 프롬프트·데이터·도구·모델을 계속 개선하는 체계다.

```text
제품 목표 → Golden Set → 초기 출력 → Error Analysis → Rubric
→ 평가 실행 → 오류 분석 → 시스템 개선 → 배포
→ 운영 데이터 수집 → Golden Set 확장 → (반복)
```

# 원본 공식 링크

* [How evals drive the next chapter in AI for businesses](https://openai.com/index/evals-drive-next-chapter-of-ai/)
* [PaperBench: Evaluating AI's Ability to Replicate AI Research](https://openai.com/index/paperbench/)
* [OpenAI Evals — PaperBench](https://evals.openai.com/)
* [OpenAI Evals API Reference](https://developers.openai.com/api/reference/resources/evals)
* [OpenAI Graders API Reference](https://developers.openai.com/api/reference/resources/graders)
