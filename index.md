---
okf_version: "0.1"
---

# 메타 지식 (LLM Wiki · OKF)
이 위키 자신의 구축 방법론에 대한 지식. [/CLAUDE.md](/CLAUDE.md)와 함께 읽으면 이 위키가 어떻게 유지되는지 이해할 수 있다.

* [LLM Wiki 패턴](meta/llm-wiki-pattern.md) - LLM이 원본 소스를 읽고 지속적으로 유지·갱신하는 상호연결된 마크다운 지식베이스를 구축하는 패턴.
* [OKF (Open Knowledge Format)](meta/okf-format.md) - YAML frontmatter가 있는 마크다운 파일로 지식을 표현하는 벤더 중립적 저장 포맷 v0.1.
* [OKF 실전 사례 — GA4 표본 번들](meta/okf-example-ga4.md) - OKF 저장소가 실제로 생성한 GA4 번들 17개 파일을 분석해, 스펙의 권장사항과 실제 관례가 갈리는 지점을 정리.
* [이 위키의 Ingest/Query/Lint 워크플로우](meta/workflows.md) - 이 위키에서 소스를 반영하고, 질문에 답하고, 건강 상태를 점검하는 구체적 절차.

# AI 시대 문제 해결 방법론 (ai-practice/)
AI 에이전트를 지휘해 문제를 해결하는 인재들의 워크플로우·프레임워크 모음. 특정 도구 팁이 아니라 문제 정의·맥락 주입·검증 설계·오케스트레이션이라는 역할 자체의 전환을 다룬다.

* [AI 시대 문제 해결 방법론 개요](ai-practice/overview.md) - 이 섹션의 범위와 이 위키(LLM Wiki 패턴)와의 관계.
* [Orchestrator & Judge 프레임워크](ai-practice/orchestrator-judge-framework.md) - Worker에서 Orchestrator & Judge로 전환하는 4단계(문제 정의→맥락 주입→검증 우선 구축→구조화·지휘) 프레임워크. '실밸개발자' AX 해커톤 사례 기반.
