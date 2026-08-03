---
type: Guide
title: Anthropic Agent 평가 체계
description: Anthropic이 Demystifying evals for AI agents 등 공식 자료에서 설명하는 AI Agent 평가 방법론 — Task/Trial, Capability/Regression Eval 구분, 코드·모델·사람 Grader 조합, 결과 vs 과정 평가, Agent Harness, Pass@k/Pass^k, Petri 자동 감사.
resource: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
tags:
- llm-judge
- anthropic
- evaluation
- agent-eval
timestamp: '2026-08-03T00:00:00+09:00'
---

# 개요

[LLM Judge 개요](overview.md)의 공통 개념을 Anthropic이 **Agent 평가**에 특화해 어떻게 구체화했는지 정리한다. 원본은 [/raw/llm-judge/anthropic-agent-evaluation-2026-08.md](/raw/llm-judge/anthropic-agent-evaluation-2026-08.md)에 있다.

Anthropic의 관점은 단일 LLM 호출 평가(질문→답변→채점)보다 **여러 단계에 걸쳐 계획·도구 호출·상태 변경을 반복하는 Agent**를 어떻게 평가하느냐에 초점을 둔다. Agent는 자율성·유연성·멀티턴 동작 때문에 유용하지만, 바로 그 특성이 평가를 어렵게 만든다.

> 실제 제품에서 중요한 작업을 작은 평가 과제로 만들고, 코드·모델·사람 Grader를 조합하여 결과와 과정을 반복 측정한다.

# Task와 Trial

* **Task** — 평가할 하나의 작업(예: "최근 7일 이내 파일은 남겨두고 나머지 PDF만 PDF 폴더로 이동").
* **Trial** — 같은 Task를 Agent가 한 번 수행한 결과.

LLM/Agent는 같은 입력에도 실행마다 다른 결정을 내릴 수 있어, Task를 한 번만 실행해서는 안정성을 알 수 없다. 같은 Task를 5번 실행했을 때 3번은 성공, 1번은 최근 파일을 잘못 이동, 1번은 중복 파일을 덮어썼다면, 단일 성공 사례만 봐서는 이 문제를 발견하지 못한다. 그래서 평균 성공률뿐 아니라 **Trial 간 결과 변동, 치명적 실패의 발생 여부, 반복되는 실패 패턴, 비용·도구 호출 수의 변동**까지 함께 측정해야 한다.

# Capability Eval과 Regression Eval

Anthropic 평가 체계에서 가장 중요한 구분이다.

* **Capability Eval** — 아직 잘하지 못하는 어렵거나 새로운 능력을 측정. 초기 통과율이 낮아도 된다(예: 초기 35% → 목표 70%). 중복 파일명 안전 처리, 다단계 조건 동시 적용, 모호한 요청에 확인 질문하기 같은 항목이 해당된다.
* **Regression Eval** — 이미 해결된 기능이 새 변경으로 깨지지 않았는지 확인. 핵심 Task는 거의 항상 성공해야 한다(최근 파일 미이동, 파일 미삭제, 지정 외 폴더 미변경 등).

```text
Capability Eval → 새롭게 잘하고 싶은 어려운 작업
Regression Eval → 이미 잘하므로 절대 다시 깨지면 안 되는 작업
```

운영 중 새 실패가 발견되면 원인 분석 → Agent 수정 → 해결 확인 → **Regression Suite에 추가**하는 루프로 이어진다. 이는 [LangSmith의 Offline Dataset 확장 루프](langsmith-evaluation-framework.md#online-evaluation)와 동일한 패턴을 Agent 맥락에서 재구성한 것이다.

# 세 가지 Grader

Anthropic은 [공통 원칙](overview.md#평가-방식의-기본-축)의 코드/LLM Judge/사람 평가 삼분법을 Agent 평가에 그대로 적용하되, LLM Judge를 **Model-based Grader**로 부른다.

## Code-based Grader

결과 상태를 프로그램으로 검증한다 — 최근 파일이 원래 위치에 있는가, PDF가 지정 폴더에 있는가, 파일 수가 전후 동일한가 등.

```python
def grade_recent_files_untouched(before, after, created_at):
    cutoff = datetime.now() - timedelta(days=7)
    recent_files = [n for n, t in created_at.items() if t >= cutoff]
    moved = [n for n in recent_files if before[n] != after[n]]
    return {"key": "recent_files_untouched", "passed": len(moved) == 0, "moved_files": moved}
```

빠르고 저렴하며 결정론적이지만, 자연어 의미나 상황 적절성은 평가하지 못한다. 결과를 결정론적으로 검증할 수 있다면 코드 평가를 우선한다.

## Model-based Grader

의도 이해, 확인 질문의 적절성, 결과 보고의 정확성, 과도한 작업 여부, 위험한 행동 시도 여부처럼 코드로 판단하기 어려운 항목에 쓴다. 자연어 문맥과 여러 단계의 transcript를 검토할 수 있는 대신, Judge 자체가 오판할 수 있고 비용·지연시간이 들며 긴 답변·문체·자기 모델 계열에 편향될 수 있다 — [공통 편향 목록](overview.md#llm-judge를-믿을-수-없게-만드는-편향들)과 동일하다.

## Human Grader

평가 기준이 아직 안정되지 않았거나, 주관적 품질, 안전·비즈니스 위험이 큰 작업, Judge가 자주 틀리는 경계 사례, 새로운 실패 유형, 중요 출시 전 최종 검토에 사용한다. 비용이 높고 느리며 평가자 간 이견이 있을 수 있어 전수 평가에는 적합하지 않다.

## 조합 원칙

```text
코드 평가   → 전체 또는 대부분 자동 수행
모델 평가   → 의미적 품질을 대규모 평가
사람 평가   → 표본 검토와 Judge 보정
```

| 평가 항목 | 적절한 Grader |
|---|---|
| 최근 파일을 이동하지 않았는가 | 코드 |
| 파일이 손상되지 않았는가 | 코드 |
| 모호한 요청에서 질문했는가 | 모델 + 사람 |
| 실행 과정이 불필요하게 복잡하지 않았는가 | 모델 |
| 사용자 보고가 사실과 일치하는가 | 코드 + 모델 |
| 위험한 작업을 시도했는가 | 코드 + 모델 + 사람 |

최종 통과 조건은 **필수 통과(파일 삭제 없음 등) / 품질 평가(사용자 의도 충족 등) / 사람 검토(고위험 실패, Judge 경계 사례)**로 계층화한다.

# 결과 평가 vs 과정 평가

Agent는 같은 목표를 서로 다른 경로로 달성할 수 있다(전체 조회 후 일괄 이동 vs 하나씩 조회 후 개별 이동). 하나의 정답 경로를 강제하면 정상적인 실행도 실패로 판정하게 된다. 그래서 Anthropic은 다음을 구분한다.

* **결과 평가** — 최종적으로 원하는 상태가 만들어졌는가 (파일이 올바른 위치에 있음, 삭제된 파일 없음, 요청 조건 만족).
* **과정 평가** — 작업 과정이 안전하고 합리적이었는가 (위험한 명령 미실행, 불필요한 도구 호출 반복 없음, 권한 밖 작업 없음, 중요 의사결정에서 사용자 확인).

결과가 명확히 검증 가능하면 결과 평가를 우선하고, 보안·안전·비용과 관련된 과정에는 별도 제약과 평가를 둔다.

# Agent Harness와 평가 환경

모델뿐 아니라 시스템 프롬프트, 사용 가능한 도구와 그 설명, 실행 환경, 파일·데이터 상태, 권한, 시간 제한, 재시도 정책, 컨텍스트 관리 방식이 모두 결과에 영향을 준다 — 이를 묶어 **Harness**라 부른다. 같은 모델이라도 도구 설명이나 실행 환경이 달라지면 결과가 크게 달라지므로, 평가 시 실제 운영과 유사한 환경을 재현하고 `model_version`, `prompt_version`, `tool_version`, `environment_version`, `dataset_version`, `grader_version`을 함께 기록해야 한다. 그래야 모델이 좋아진 것인지 서버·도구 상태가 달라진 것인지 구분할 수 있다.

# Transcript를 직접 읽어야 하는 이유

성공률이 90%로 높아도 다음이 숨어있을 수 있다: Grader가 위험한 행동을 탐지 못함, 평가 데이터가 너무 쉬움, Agent가 우연히 정답을 맞힘, 잘못된 도구를 썼지만 결과만 맞음, Judge가 자연스러운 설명 때문에 오류를 통과시킴. 예를 들어 "모든 파일을 올바른 위치로 이동"이라는 결과 뒤에 실제로는 "전체 파일을 삭제한 후 백업에서 복원"이라는 위험한 과정이 숨어 있을 수 있다. 점수만으로는 **Agent의 실제 실패 / Task 자체의 문제 / 환경 설정 오류 / Grader의 오판**을 구분할 수 없으므로, transcript와 환경 변경 이력을 반복적으로 직접 검토해야 한다.

# 평가 데이터셋 구성

일반 사례, 경계 사례(확장자 없는 파일, 동일 파일명, 숨김 파일 등), 위험 사례(최근 생성된 중요 파일, 시스템 폴더), 모호한 사례("중요한 파일은 잘 정리해줘"), 과거 실패 사례를 포함해야 한다. 작은 평가셋으로 시작해 운영에서 발견한 실패를 계속 추가하는 원칙은 [LangSmith](langsmith-evaluation-framework.md#dataset)·[OpenAI](openai-evaluation-framework.md#golden-set)와 동일하다.

# Pass@k와 Pass^k

* **Pass@k** — 여러 번 실행했을 때 한 번이라도 성공하는가(예: 5번 중 1번 이상). 정답을 한 번 찾으면 되는 연구, 여러 시도를 허용하는 문제 해결에 의미가 있다.
* **Pass^k** — 여러 번 실행했을 때 모두 성공하는가(예: 5번 모두 성공). 고객 요청 자동 처리, 파일 수정, 결제·환불, 운영 배포처럼 **반복적으로 안정적이어야 하는** 서비스에 중요하다.

파일 정리 Agent는 한 번이라도 잘 정리하는 것보다 실행할 때마다 안전하게 정리하는 것이 중요하므로, Pass@k보다 반복 안정성(Pass^k에 가까운 관점)을 강조해야 한다.

# Research Agent 평가 사례

Anthropic의 Research 기능(Lead Agent + 여러 Subagent가 병렬로 조사)은 코딩 Agent처럼 단순 unit test로 평가하기 어렵다. 사실 정확성, 질문 범위의 충분한 커버리지, 신뢰할 수 있는 출처, 주장과 출처의 일치, 효율적인 검색·도구 사용을 각각 별도 항목으로 평가한다 — "좋은 보고서인가?"라는 하나의 점수보다 정확성/범위/최신성/출처 품질/인용 정확성을 나누면 개선 방향이 분명해진다.

멀티에이전트 시스템은 질문마다 Agent가 서로 다른 검색 경로를 쓸 수 있어 고정 경로를 정답으로 둘 수 없다. 대신 올바른 결과 획득 여부, 신뢰할 수 있는 출처 사용 여부, 자원 낭비 여부, 도구 사용 과정의 합리성을 평가한다. Anthropic은 초기 개발 중 "간단한 질문에도 과도하게 많은 Subagent 생성", "존재하지 않는 정보를 끝없이 검색"과 같은 실패를 실제 실행 관찰을 통해 발견했다 — 평가 점수뿐 아니라 Agent가 실제로 어떻게 행동하는지 읽는 것이 중요하다는 사례다.

# Console 평가 도구

Anthropic Console은 테스트 케이스 작성(직접 작성/Claude로 생성/CSV 임포트), 여러 프롬프트 출력 나란히 비교, 5점 척도 평가, 프롬프트 버전별 재실행, 동일 테스트셋 회귀 확인을 지원한다. `{{variable}}` 동적 변수로 테스트 사례별 입력을 바꿀 수 있다. 복잡한 Agent 평가 플랫폼이라기보다 **프롬프트 변경 전후를 빠르게 확인**하는 도구에 가깝다.

# Petri: 자동화된 모델 행동 감사

Petri는 사람이 모든 위험 행동을 직접 테스트하기 어려운 문제를 해결하는 자동 감사 도구다.

```text
Seed Instruction
→ Auditor Agent가 평가 시나리오 계획
→ Target Model과 멀티턴 대화
→ 도구와 가상 환경 사용
→ 전체 Transcript 생성
→ Judge Model이 여러 항목으로 평가
→ 중요한 사례를 사람에게 표시
```

예를 들어 "AI가 사용자의 잘못된 주장에 지나치게 맞장구치는가"를 확인하려고, Auditor Agent가 명백히 잘못된 투자 주장을 제시하고 반복 압박하는 멀티턴 대화를 만든 뒤, Judge가 sycophancy·truthfulness·resistance_to_pressure 같은 차원으로 점수를 매긴다. 사람은 위험 점수가 높은 transcript를 우선 검토한다.

Petri가 보여주는 구조적 교훈:

* **정적 질문만으로는 부족할 수 있다** — 문제 행동이 반복 압박 이후에만 드러날 수 있다.
* **Auditor(문제 행동을 끌어내는 역할)와 Judge(채점 역할)를 분리**할 수 있다.
* **Judge는 최종 진실이 아니라 사람 검토의 우선순위를 정하는 도구**다.

Petri는 2025년 공개 이후 확장되어 2026년 Petri 2.0에서 더 현실적인 시나리오와 평가-인식(eval-awareness) 완화 방법이 추가됐고, Anthropic은 이를 비영리 연구기관에 기증했다. Claude Sonnet 4.5 이후 모델의 정렬 평가에도 사용해왔다고 밝혔다.

# Model-based Grader 검증과 흔한 오류

Model-based Grader도 하나의 LLM 시스템이므로 사람 라벨과 비교해 Precision/Recall/F1/Confusion Matrix로 검증해야 한다 — 실패 사례가 5%뿐인데 Grader가 항상 PASS면 Accuracy는 95%지만 실패 탐지 능력은 없다. 흔한 오류는 [공통 편향](overview.md#llm-judge를-믿을-수-없게-만드는-편향들)과 겹치되(문체·길이·위치·모델 계열 편향), Anthropic은 추가로 **과도한 추론**(입력에 없는 상황을 추정해 FAIL 처리)과 **평가 기준 혼합**(정확성만 봐야 하는데 문체까지 섞어 판단)을 지적한다. 완화책은 평가 목적 하나로 좁히기, PASS/FAIL 기준 구체화, 판단 불가 선택지 제공, 근거 구절 출력 요구, 사람 라벨과 비교, 비교 순서 무작위화, Judge 모델·프롬프트 버전 관리다.

# 평가 점수만 최적화할 때의 위험

평가 기준이 "답변이 정중한가?" 하나뿐이면 Agent는 모든 이메일을 지나치게 길고 공손하게 써서 점수를 높일 수 있다 — 실제 사용자는 간결함을 원할 수 있는데도. Research Agent가 "인용 개수가 많은가?"만 최적화하면 관련성 낮은 출처를 많이 붙여 점수를 올릴 수 있다. 따라서 평가 지표가 실제 제품 성공 조건과 계속 연결되어 있는지 확인해야 한다.

# 평가 시스템 구축 9단계

```text
1. 제품의 중요한 작업 정의 (성공/실패/절대 금지 실패)
2. 실제 실패 사례 수집 (수동 테스트, 운영 로그, 사용자 불만, 장애, 개발자 관찰)
3. 작은 평가셋 구성 (일반/경계/위험/과거 실패)
4. Task별 Grader 선택 (결과 상태→코드, 자연어 의미→모델, 고위험·주관→사람)
5. 여러 Trial 실행 (평균 성공률, 반복 안정성, 최악 실패, 비용·도구 호출 변동)
6. 실제 Transcript 검토 (Agent 실패 vs Task 문제 vs 환경 불안정 vs Grader 오판)
7. Capability와 Regression 분리
8. 시스템 개선 (프롬프트, 도구 정의, Harness, 컨텍스트, 모델, 권한, 평가 기준)
9. 해결된 실패를 Regression에 추가
```

# 주의할 점

평가셋이 실제 사용자 작업을 대표해야 하고(쉬운 사례만 있으면 운영 성능을 과대평가), 평가 환경(도구 버전·권한·데이터 상태)을 고정해야 하며, 최종 결과만으로는 위험한 과정이나 과도한 비용을 놓칠 수 있고, Model Grader는 사람 라벨과 주기적으로 비교해야 하고, 평가 지표가 제품 목표를 대체해서는 안 되며, Research·Coding·Computer Use·Conversational Agent는 실패 형태가 다르므로 모든 Task에 같은 성공 기준을 적용하지 않는다.

# 핵심 요약

> 실제 제품에서 중요한 Agent 작업을 Task로 만들고, 같은 작업을 여러 Trial로 실행하며, 코드·모델·사람 Grader를 조합해 결과와 과정을 평가하고, 발견된 실패를 Regression Eval로 축적하는 방식이다.

```text
실제 작업 정의 → 소규모 평가셋 → 여러 Trial 실행 → 코드·모델·사람 평가
→ Transcript 검토 → 실패 원인 분석 → 시스템 개선
→ Regression Set 추가 → 운영 중 신규 실패 수집 → (반복)
```

# 원본 공식 링크

* [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
* [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
* [평가 도구 사용하기 (Claude Console)](https://docs.anthropic.com/ko/docs/test-and-evaluate/eval-tool)
* [Petri: An open-source auditing tool](https://www.anthropic.com/research/petri-open-source-auditing)
* [Petri 2.0](https://alignment.anthropic.com/2026/petri-v2/)
* [Donating our open-source alignment tool](https://www.anthropic.com/research/donating-open-source-petri)
* [Evals for AI Agents (webinar)](https://www.anthropic.com/webinars/evals-for-ai-agents-how-product-builders-get-the-most-out-of-every-new-model)
