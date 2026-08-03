---
okf_version: "0.1"
---

# 메타 지식 (LLM Wiki · OKF)
이 위키 자신의 구축 방법론에 대한 지식. [/CLAUDE.md](/CLAUDE.md)와 함께 읽으면 이 위키가 어떻게 유지되는지 이해할 수 있다.

* [LLM Wiki 패턴](meta/llm-wiki-pattern.md) - LLM이 원본 소스를 읽고 지속적으로 유지·갱신하는 상호연결된 마크다운 지식베이스를 구축하는 패턴.
* [OKF (Open Knowledge Format)](meta/okf-format.md) - YAML frontmatter가 있는 마크다운 파일로 지식을 표현하는 벤더 중립적 저장 포맷 v0.1.
* [OKF 실전 사례 — GA4 표본 번들](meta/okf-example-ga4.md) - OKF 저장소가 실제로 생성한 GA4 번들 17개 파일을 분석해, 스펙의 권장사항과 실제 관례가 갈리는 지점을 정리.
* [이 위키의 Ingest/Query/Lint 워크플로우](meta/workflows.md) - 이 위키에서 소스를 반영하고, 질문에 답하고, 건강 상태를 점검하는 구체적 절차.

# API 설계 (api-design/)
시스템 간 계약을 명확히 정의하고, 안전하게 연동·변경·운영하기 위한 소프트웨어 엔지니어링 지식.

* [API 설계](api-design/overview.md) - 이 섹션의 범위와 페이지 목록.
* [API 설계 기초: 명세(OpenAPI)부터 안전한 연동까지](api-design/api-design-basics.md) - OpenAPI, HTTP·리소스, 데이터 모델, 비동기 Job, 오류·재시도, 보안, 호환성, 계약 테스트를 연결한 입문 가이드.

# Gemini API (gemini-api/)
Google Cloud Vertex AI Gemini API를 프로덕션에서 운영할 때 필요한 용량 계획·비용 산정 지식.

* [Gemini API 개요](gemini-api/overview.md) - 이 섹션의 범위와 페이지 목록.
* [Gemini Provisioned Throughput과 GSU 산정](gemini-api/provisioned-throughput-and-gsu.md) - GSU 개념, 조정 토큰(소진율) 계산, QPS·응답시간·롤링 윈도우의 관계, 초과 트래픽 처리, 가격, 모니터링, 권장 산정 절차.
* [OCR·매핑 파이프라인 GSU 산정 사례](gemini-api/ocr-mapping-pipeline-gsu-case-study.md) - Gemini 3.1 Pro 2단계 OCR + Gemini 3.5 Flash 매핑 파이프라인에 GSU 공식을 적용한 실측 사례.

# LLM Judge (llm-judge/)
LLM을 평가자로 사용해 다른 LLM 애플리케이션의 출력을 채점하는 방법론. 벤더 공통 원칙과 벤더별(LangSmith 등) 구체적 도구·워크플로우로 나뉜다.

* [LLM Judge 개요](llm-judge/overview.md) - 이 섹션의 범위, LLM Judge가 필요한 이유, 평가 방식의 기본 축, Agent 평가에서 추가로 필요한 개념(Task/Trial, Capability/Regression), Judge를 믿을 수 없게 만드는 편향들, 좋은 Judge 설계 원칙.
* [LangSmith 평가 프레임워크](llm-judge/langsmith-evaluation-framework.md) - Dataset/Target/Evaluator/Experiment 구조, Offline/Online 평가, Pairwise 평가, Annotation Queue, 사람 피드백으로 Judge를 개선하는 루프.
* [Anthropic Agent 평가 체계](llm-judge/anthropic-agent-evaluation.md) - Task/Trial, Capability/Regression Eval, 코드·모델·사람 Grader 조합, 결과 vs 과정 평가, Agent Harness, Pass@k/Pass^k, Petri 자동 감사.
* [OpenAI 평가 프레임워크](llm-judge/openai-evaluation-framework.md) - Specify→Measure→Improve, Golden Set, Error Analysis, Rubric, 6종 Grader, Evals API, PaperBench의 계층적 Rubric과 Judge Benchmark.

# AI 시대 문제 해결 방법론 (ai-practice/)
AI 에이전트를 지휘해 문제를 해결하는 인재들의 워크플로우·프레임워크 모음. 특정 도구 팁이 아니라 문제 정의·맥락 주입·검증 설계·오케스트레이션이라는 역할 자체의 전환을 다룬다.

* [AI 시대 문제 해결 방법론 개요](ai-practice/overview.md) - 이 섹션의 범위와 이 위키(LLM Wiki 패턴)와의 관계.
* [Orchestrator & Judge 프레임워크](ai-practice/orchestrator-judge-framework.md) - Worker에서 Orchestrator & Judge로 전환하는 4단계(문제 정의→맥락 주입→검증 우선 구축→구조화·지휘) 프레임워크. '실밸개발자' AX 해커톤 사례 기반.
