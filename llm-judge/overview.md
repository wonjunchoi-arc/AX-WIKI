---
type: Overview
title: LLM Judge 개요
description: LLM을 평가자로 사용해 다른 LLM 애플리케이션의 출력을 채점하는 방법론 모음. 벤더별(LangSmith, OpenAI, Anthropic 등) 구체적 도구·워크플로우와, 벤더에 무관하게 반복되는 공통 원칙·함정을 함께 다룬다.
tags:
- overview
- llm-judge
- evaluation
timestamp: '2026-08-03T00:00:00+09:00'
---

# 개요

`llm-judge/`는 **LLM-as-a-Judge**(다른 LLM의 출력을 LLM으로 채점하는 방식)를 중심에 두고, 이를 실제로 운영하는 데 필요한 평가 체계 전반을 다룬다. 하나의 벤더·플랫폼에 종속되지 않도록, 이 섹션은 두 층으로 나뉜다.

* **공통 개념** (이 페이지) — 어떤 벤더의 도구를 쓰든 반복되는 원칙: LLM Judge가 왜 필요한지, 어떤 평가는 코드로 하고 어떤 평가는 LLM Judge로 해야 하는지, Judge를 신뢰할 수 없게 만드는 편향들, 좋은 Judge를 설계하는 원칙.
* **벤더별 페이지** — 특정 플랫폼(LangSmith, 이후 OpenAI·Anthropic 등이 추가될 예정)이 이 개념들을 어떤 구체적 기능·워크플로우로 구현했는지.

# 왜 LLM Judge가 필요한가

정답이 하나로 고정되지 않는 생성 작업(요약, 답장 작성, RAG 답변 등)은 문자열 일치나 정규식으로 채점하기 어렵다. 다음과 같은 질문은 사람이 보기엔 쉽지만 코드로 판단하긴 어렵다.

* 질문에 제대로 답했는가
* 답변이 근거 문서와 일치하는가(hallucination 여부)
* 불필요하게 장황하지 않은가
* 사용자의 요청을 정확히 반영했는가
* 문체가 상황에 적절한가
* 두 답변 중 어느 것이 더 좋은가

이런 항목을 다른 LLM에게 판단시키는 것이 LLM-as-a-Judge다. 반대로 JSON 스키마 검증, 길이 제한, 허용된 enum 값 확인처럼 규칙이 명확한 항목은 **코드 기반 평가가 여전히 우선**이다 — LLM Judge는 코드로 못 잡는 부분을 보완하는 도구지, 모든 평가를 대체하는 것이 아니다.

# 평가 방식의 기본 축

벤더에 관계없이 LLM 애플리케이션 평가는 대체로 다음 축으로 나뉜다.

* **코드 기반 평가** — 스키마, 길이, 포맷처럼 규칙으로 정의 가능한 항목.
* **LLM-as-a-Judge (절대평가)** — 하나의 출력을 기준·Rubric에 대해 PASS/FAIL 또는 점수로 채점.
* **Pairwise 평가** — 두 출력(예: 프롬프트 A vs B) 중 어느 쪽이 나은지 상대 비교. 절대 점수보다 해석이 쉽고, 미세한 차이를 더 잘 구분한다.
* **사람 평가** — Judge가 애매하거나 신뢰하기 어려운 사례를 사람이 직접 검토.
* **Offline 평가** — 배포 전, 고정된 데이터셋으로 프롬프트·모델·파이프라인 버전을 비교.
* **Online 평가** — 배포 후, 실제 트래픽에서 발생하는 실패를 계속 탐지.

이 다섯 축이 실제로 어떻게 도구화되는지는 벤더별 페이지에서 다룬다.

# Agent 평가에서 추가로 필요한 개념

단일 LLM 호출(질문→답변)과 달리, 여러 단계에 걸쳐 계획·도구 호출·상태 변경을 반복하는 **Agent**를 평가할 때는 다음 개념이 추가로 필요하다. [Anthropic](anthropic-agent-evaluation.md)이 이 구분을 가장 명시적으로 다룬다.

* **Task와 Trial** — Task는 평가할 하나의 작업, Trial은 같은 Task를 한 번 실행한 결과. LLM/Agent는 같은 입력에도 실행마다 다른 결정을 내릴 수 있어, 하나의 Task를 여러 Trial로 반복 실행해 평균 성공률뿐 아니라 **결과의 변동성**까지 측정해야 한다.
* **Capability Eval vs Regression Eval** — Capability Eval은 아직 잘하지 못하는 어려운 능력을 측정(초기 통과율이 낮아도 됨). Regression Eval은 이미 해결된 기능이 새 변경으로 깨지지 않았는지 확인(핵심 Task는 거의 항상 성공해야 함). 새로 해결한 실패는 Regression Eval에 추가해 다시 깨지지 않도록 고정한다.
* **결과 평가 vs 과정 평가** — Agent는 같은 목표를 서로 다른 경로로 달성할 수 있으므로, 하나의 정답 경로를 강제하면 정상 실행도 실패로 판정하게 된다. 최종 상태가 맞는지(결과)와, 위험한 행동 없이 합리적으로 도달했는지(과정)를 분리해서 본다.
* **Agent Harness의 버전 관리** — 모델뿐 아니라 시스템 프롬프트, 도구와 그 설명, 실행 환경, 권한, 재시도 정책도 결과에 영향을 준다. `model_version`/`tool_version`/`environment_version`처럼 환경 전체를 버전 관리해야, 성능 변화가 모델 때문인지 환경 때문인지 구분할 수 있다.
* **Pass@k vs Pass^k** — Pass@k는 여러 번 중 한 번이라도 성공하면 되는 관점(연구·탐색 작업에 적합), Pass^k는 여러 번 모두 성공해야 하는 관점(반복적으로 안정성이 요구되는 운영 Agent에 적합). 어떤 관점이 중요한지는 작업 성격에 따라 다르다.

# 평가 데이터를 축적하는 공통 패턴

세 벤더 모두 "평가에 쓸 대표 사례 모음"을 서로 다른 이름으로 부르지만 같은 역할을 한다 — [LangSmith](langsmith-evaluation-framework.md#dataset)는 **Dataset**, [OpenAI](openai-evaluation-framework.md#golden-set)는 **Golden Set**, [Anthropic](anthropic-agent-evaluation.md#평가-데이터셋-구성)은 평가 데이터셋이라고 부른다. 공통 원칙은 다음과 같다.

* 처음부터 완벽하거나 거대한 평가셋을 만들려 하지 않고, 작은 규모로 시작한다.
* 운영에서 발견한 실패, 낮은 평가를 받은 사례, 과거 장애를 지속적으로 추가한다.
* 정답 문장 하나를 강제하기보다, 반드시 포함할 정보·금지되는 행동처럼 **판정 기준**을 저장한다.
* OpenAI가 강조하는 **Error Analysis**(초기 출력 50~100개를 사람이 직접 읽고 실패 유형·빈도를 집계하는 절차)는 평가 기준을 처음 설계할 때 특히 유용하다 — 종합 점수 하나로는 안 보이는 오류 유형별 발생률을 드러낸다.

# LLM Judge를 믿을 수 없게 만드는 편향들

LLM Judge도 하나의 LLM 호출이므로 다음과 같은 체계적 편향에 취약하다.

* **위치 편향(position bias)** — Pairwise 비교에서 먼저 제시된(혹은 나중에 제시된) 답변을 이유 없이 선호. A/B 순서를 무작위화해서 완화한다.
* **길이 편향** — 더 긴 답변을 더 좋다고 판단하는 경향.
* **문체 편향** — 내용보다 문장이 매끄러운 답변을 선호.
* **자기 계열 선호** — Judge와 같은 모델 계열의 출력을 더 후하게 평가.
* **프롬프트 민감성** — Judge 프롬프트 문구를 조금만 바꿔도 점수가 흔들림.
* **판정 변동성** — 같은 입력을 다시 평가해도 항상 같은 결과가 나오지 않음.
* **근거 부족 시에도 강제 판정** — 애매한 사례에서도 PASS/FAIL 중 하나를 억지로 고름 (`UNKNOWN` 같은 탈출구가 없으면 생김).
* **과도한 추론** — 입력에 명시되지 않은 상황을 Judge가 임의로 추정해 FAIL로 판단.
* **평가 기준 혼합** — 정확성만 평가해야 하는데 문체나 친절함 같은 무관한 기준을 함께 고려.

# 좋은 Judge를 설계하는 원칙

* **평가 기준을 구체적으로 쪼갠다.** "1~5점으로 평가하세요" 같은 모호한 지시 대신, "사용자 요청에 직접 답했는가 / 입력에 없는 정보를 만들지 않았는가 / 문체가 적절한가"처럼 평가 축을 분리한다.
* **평가기마다 하나의 목적만 준다.** 요청 충족, 근거 준수, 문체, 간결성처럼 축별로 나누면 어디서 실패했는지 추적하기 쉽다.
* **PASS/FAIL/UNKNOWN 기준을 명시한다.** 판단 근거가 부족할 때 억지로 PASS나 FAIL을 강제하지 않는 탈출구를 둔다.
* **Pairwise 순서를 무작위화한다.** 위치 편향을 줄인다.
* **Judge 자체를 검증한다.** 사람 라벨과 Judge 판정을 비교해 Accuracy뿐 아니라 Precision/Recall/F1까지 확인한다 — 실패 사례가 드문 데이터에서는 Accuracy만으로는 Judge가 전부 PASS만 찍어도 높은 점수가 나올 수 있다.
* **Judge 프롬프트도 버전 관리한다.** Judge가 바뀌면 과거 실험과 비교 가능성이 깨진다. Offline 비교를 할 때는 Judge 모델·Judge 프롬프트도 다른 조건들과 함께 고정해야 한다.
* **Held-out 평가셋을 둔다.** Judge 프롬프트를 수정하는 데 쓰지 않은 사례로 별도 검증해야, Judge가 특정 사례에만 맞춰 튜닝되는 것을 막을 수 있다.

# 페이지 목록

* [LangSmith 평가 프레임워크](langsmith-evaluation-framework.md) - Dataset/Target/Evaluator/Experiment 구조, Offline/Online 평가, Pairwise 평가, Annotation Queue, 사람 피드백으로 Judge를 개선하는 루프까지 LangSmith가 이 공통 개념들을 구현한 방식.
* [Anthropic Agent 평가 체계](anthropic-agent-evaluation.md) - Task/Trial, Capability/Regression Eval, 코드·모델·사람 Grader 조합, 결과 vs 과정 평가, Agent Harness, Pass@k/Pass^k, Petri 자동 감사까지 Anthropic이 멀티스텝 Agent 평가에 특화해 다루는 방식.
* [OpenAI 평가 프레임워크](openai-evaluation-framework.md) - Specify→Measure→Improve, Golden Set, Error Analysis, Rubric, 6종 Grader(String Check/Text Similarity/Python/Score Model/Label Model/Multi), Evals API, PaperBench의 계층적 Rubric과 Judge Benchmark까지 OpenAI가 API·연구 사례로 구현한 방식.

이후 다른 벤더의 평가 가이드가 들어오면 이 목록에 추가된다.
