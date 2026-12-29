---
type: Overview
title: AI 시대 문제 해결 방법론 개요
description: AI 에이전트를 지휘해 문제를 해결하는 인재들의 워크플로우·프레임워크 모음. Worker(직접 실행자)에서 Orchestrator & Judge(지휘자 겸 심사위원)로의 전환을 다룬다.
tags:
- overview
- ai-agent
- methodology
timestamp: '2026-07-21T00:00:00+09:00'
---

# 개요
이 위키의 `ai-practice/` 섹션은 **특정 도구나 프롬프트 팁이 아니라, AI 에이전트 시대에 사람이 문제를 정의하고 AI를 지휘하는 방식 자체**를 다룬다. 이 위키 자체의 구축 방법론을 다루는 [`meta/`](/meta/llm-wiki-pattern.md)와는 독립된 도메인으로, "AI를 활용해 일하는 방법론" 그 자체가 축적 대상이다.

핵심 관점은 AI 에이전트가 코드를 직접 짜는 실행(Doing)의 병목을 해소한 시대에는, 사람의 가치가 **문제를 정의하고(Definition), 맥락을 주입하고(Context), 검증 기준을 먼저 세우고(Verification), 여러 에이전트를 구조화해 지휘하는(Scaffolding & Orchestration)** 쪽으로 이동한다는 것이다.

# 페이지 목록
* [Orchestrator & Judge 프레임워크 — AI 시대 문제 해결 4단계](orchestrator-judge-framework.md) - '실밸개발자' AX 해커톤 사례 기반, Worker에서 Orchestrator & Judge로 전환하는 4단계(문제 정의→맥락 주입→검증 우선 구축→구조화·지휘) 프레임워크.
* [AI 네이티브 개발: 목표와 검증, 그리고 그것만으로 부족한 다섯 가지](ai-native-development-guide.md) - AI에게 개발을 맡길 때 목표와 검증을 적는 법, 그 둘을 통과해도 생기는 사고(경계, 검증의 독립성, 구조 유지, 설정의 수명, 사람의 이해)와 막는 방법.
* [AI 네이티브 개발 학습 Q&A](learner-questions.md) - 공부하며 던진 질문 24개와 막힌 지점.

# 이 위키와의 관계
이 섹션에서 다루는 원칙 중 일부(맥락을 먼저 쌓고, 검증 기준을 먼저 설계하고, 세션 간 핸드오프로 오염을 막는 것)는 이 위키 자체를 운영하는 [LLM Wiki 패턴](/meta/llm-wiki-pattern.md)의 Ingest/Query/Lint 워크플로우와 같은 방향을 가리킨다. 자세한 대응 관계는 [Orchestrator & Judge 프레임워크](orchestrator-judge-framework.md)의 "이 위키와의 연결" 섹션 참고.
