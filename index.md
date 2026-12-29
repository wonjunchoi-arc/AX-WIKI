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
* [비동기 작업 큐 선택 기준](api-design/async-job-queue-selection.md) - 인메모리 큐·PostgreSQL 큐·Redis 기반 큐·AWS SQS 중 유실 허용 여부·트랜잭션 원자성·서비스 경계·작업 길이/빈도 순서로 선택하는 프레임워크와 비용 비교.
* [비동기 작업 큐 선택 사례](api-design/async-job-queue-case-study.md) - PDF·문서 AI 분석 프로젝트에 위 프레임워크를 적용해 PostgreSQL 큐 유지를 결정한 사례와 SQS·Redis 이전 시점.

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
* [사용자 선택 피드백으로 추천 품질 측정하기](llm-judge/user-choice-feedback-data.md) - 순위 추천 중 사용자가 고른 것을 추천 기록과 짝지어 DB에 저장하고 1순위 수락률·hit@k를 측정하는 구조와 함정(자동화 편향, 미검토 ≠ 수락).
* [NPD 설문 응답 평가 사례](llm-judge/npd-survey-judge-case-study.md) - Error Analysis로 만든 오류 taxonomy, atomic Pointwise/Pairwise rubric, Judge 신뢰성 검증(Confusion Matrix, Coverage/Selective Accuracy, Counterfactual bias test)을 LLM 가상 소비자 NPD 설문 응답에 적용한 사례. 개별 응답 품질과 모집단 수준 타당성의 분리가 핵심.

# AWS CloudWatch 관찰성 (aws-cloudwatch/)
LLM 서비스의 호출 기록(토큰·지연·비용·실패)을 Langfuse·Phoenix 대신 AWS CloudWatch로 관찰하기 위한 지식. 로그 수집 경로와 그 경로의 IAM 권한부터 다룬다.

* [AWS CloudWatch 관찰성](aws-cloudwatch/overview.md) - 이 섹션의 범위, Phoenix 기능과 CloudWatch 기능 대응표, 학습 순서.
* [CloudWatch 학습 Q&A: 막혔던 질문과 답](aws-cloudwatch/learner-questions.md) - 공부하며 던진 질문 33개와 막힌 지점(오개념·빠진 전제), 풀어 준 설명.
* [컨테이너 로그를 CloudWatch Logs로 보내기](aws-cloudwatch/container-logs-to-cloudwatch.md) - stdout/stderr, Docker logging driver(json-file vs awslogs), log group·stream·event, 보관 기간, non-blocking 모드.
* [EC2 role과 IMDS, 그리고 서버 보안](aws-cloudwatch/ec2-instance-role-and-imds.md) - instance profile, IMDS로 출입증 받기, 서버에서 코드가 돌면 role이 된다는 위험과 네 겹의 방어.
* [Python 구조화 로그: JSON 한 줄과 문맥 전달](aws-cloudwatch/structured-logging-python.md) - logging 네 부품, JSON formatter, ContextVar·Filter로 job 문맥 자동 부착.
* [LLM 호출 로그 설계: 필드·비용·원문 기록 범위](aws-cloudwatch/llm-call-log-design.md) - 한 호출 = 한 줄, 필드 원칙, 비용 계산 시점, 원문을 남길 때의 이득과 위험.
* [Logs Insights: 쌓인 로그에 질문하기](aws-cloudwatch/logs-insights-queries.md) - 파이프 문법과 op별 비용·캐시 적중률·job 추적 쿼리.
* [CloudWatch 지표·알람·대시보드](aws-cloudwatch/metrics-alarms-dashboards.md) - metric filter, dimension 비용 함정, 저트래픽 알람, 시작 세트.
* [Trace와 로그: 무엇이 다르고 언제 trace를 더하나](aws-cloudwatch/traces-vs-logs.md) - 저장 경로 차이, trace만으로 부족한 이유, X-Ray SDK 지원 종료와 OTel, 도입 주의점.
* [여러 계정의 CloudWatch: 계정마다 따로 있는 창고와 하나로 보기](aws-cloudwatch/multi-account-cloudwatch.md) - CloudWatch는 계정·리전마다 따로 있다, 어디부터가 CloudWatch인가, 앱 로그가 모델 자동 지표를 대신하는 범위, 역할 전환·교차 계정 관찰·구독 필터.
* [CloudWatch Logs 도입 사례: 한 EC2의 두 LLM 서비스](aws-cloudwatch/cloudwatch-logs-setup-case-study.md) - 결정 사항(보존 90일, 원문 없음 + 지문), Terraform·compose 초안, 관리자 요청, 0~5단계 구현 계획.

# 단일 서버 운영 (server-operations/)
작은 AI API를 EC2 한 대에 Docker compose로 올려 운영할 때 필요한 판단(업데이트, 데이터 보존, 상태 확인, 알람). CloudWatch 구현은 aws-cloudwatch/ 섹션에 있다.

* [단일 서버 운영](server-operations/overview.md) - 이 섹션의 범위, 페이지 목록과 점검표 단계 대응, 앞으로 채울 주제.
* [서버 배포 단계별 점검](server-operations/deployment-lifecycle.md) - 서버를 올리거나 바꿀 때의 출발점. 0 요구사항(SLO·RTO·RPO) → 1 플랫폼 → 2 서버·권한 → 3 앱 성질 → 4 데이터 → 5 배포 → 6 관찰 → 7 알림 → 8 복구 → 9 유지보수 → 10 재검토, 항목마다 규칙·이유·확인 방법과 함정.
* [상태 확인과 알람](server-operations/health-checks-and-alerting.md) - 살아 있나·받을 준비·일하고 있나 세 질문, Docker는 표시만 하고 Kubernetes·ECS는 재시작하는 이유, liveness에 의존성 금지, 성공한 healthcheck 기록 빼기, 바깥 감시와 heartbeat(`breaching`), 알람 원칙.
* [OS 업데이트와 이미지 재빌드](server-operations/os-and-image-patching.md) - 서버 OS와 컨테이너 이미지는 다른 층이다, 새 서버로 교체하면 데이터가 사라지는 이유(데이터가 root 디스크에 있음), 안에서 업데이트·교체·데이터 디스크 분리·DB 분리의 장단점과 고르는 질문.
* [점검 사례: 한 EC2의 두 LLM 서비스](server-operations/single-ec2-llm-service-case-study.md) - 점검표를 실제 서버에 적용한 단계별 상태, 직접 잰 근거(healthcheck 94~98%, 대기 최대 187ms), 다음 할 일.
* [서버 운영 학습 Q&A](server-operations/learner-questions.md) - 질문 16개와 막힌 지점(교체 시 삭제는 패키지 때문이다, 성공 기록을 빼면 검사도 안 한다, 실패 줄에 알람을 걸면 된다, 트래픽이 커지면 Kubernetes, 사례는 자세히 인용할수록 좋다).

# 테스트와 CI (software-testing/)
테스트 코드가 실제 코드를 어떻게 검사하는지, TDD와 CI가 각각 무엇이고 무엇을 잡고 못 잡는지. 이미지 빌드 앞에 테스트 단계를 넣는 작업에서 출발했다.

* [테스트와 CI](software-testing/overview.md) - 이 섹션의 범위, 페이지 목록, 앞으로 채울 주제.
* [테스트와 CI: 실제 코드를 어떻게 검사하나](software-testing/tests-and-ci.md) - 실제 코드를 import해 기대값과 비교, 준비→실행→확인, 대역을 쓰는 이유, TDD는 순서, 규칙의 양쪽과 단어별 테스트, 결과 대신 과정 세기, CI가 로컬과 다른 세 가지(깨끗한 환경·합친 결과·빠짐없는 실행), CI가 잡으려면 필요한 두 조건, 커버리지.

# AWS 기초 (aws-basics/)
AWS의 기본 구성 요소(권한, 컴퓨팅, 네트워크)를 단원 순서대로 정리. CloudWatch 로그 권한을 공부하며 시작한 IAM 페이지도 여기로 모았다.

* [AWS 기초](aws-basics/overview.md) - 이 섹션의 범위, 학습 순서(IAM → 컴퓨팅 → VPC), 페이지 목록.
* [AWS IAM 기초: 계정·user·role·정책](aws-basics/aws-iam-basics.md) - 권한은 계정이 아니라 IAM 신원에 붙는다, SCP·계정·신원의 세 층, AssumeRole과 계정 간 이동.
* [IAM Policy·Group·Role: 셋이 각각 왜 있나](aws-basics/iam-policy-group-role.md) - Policy는 권한 규칙, Group은 user 묶음, Role은 필요할 때 맡는 신원. role을 맡으면 권한이 더해지지 않고 바뀐다, 비교표와 한 장 그림.
* [AWS 권한의 층: SCP부터 앱 사용자까지](aws-basics/iam-permission-layers.md) - SCP는 상한선(SCP ∩ IAM policy), Management 계정 예외, 앱의 IAM role과 앱 사용자 권한은 별개, 조직→계정→IAM→앱→사용자 층.
* [AWS 컴퓨팅 기초: EC2 구성·생명주기·선택·비용](aws-basics/ec2-compute-basics.md) - AMI·인스턴스 타입·EBS·ENI·IAM role, Stop·Terminate 때 RAM·EBS 데이터와 비용, 인스턴스 계열, On-Demand·Savings Plans·RI·Spot, EC2·Fargate·Lambda의 관리 책임.
* [테스트와 CI 학습 Q&A](software-testing/learner-questions.md) - 질문 15개와 막힌 지점(테스트는 실제 코드를 따라 바뀐다, CI는 실제 서버와 같은 환경이다, 함수가 돌면 통과한다, 삭제 테스트는 지워졌는지만 보면 된다).

# AI 시대 문제 해결 방법론 (ai-practice/)
AI 에이전트를 지휘해 문제를 해결하는 인재들의 워크플로우·프레임워크 모음. 특정 도구 팁이 아니라 문제 정의·맥락 주입·검증 설계·오케스트레이션이라는 역할 자체의 전환을 다룬다.

* [AI 시대 문제 해결 방법론 개요](ai-practice/overview.md) - 이 섹션의 범위와 이 위키(LLM Wiki 패턴)와의 관계.
* [Orchestrator & Judge 프레임워크](ai-practice/orchestrator-judge-framework.md) - Worker에서 Orchestrator & Judge로 전환하는 4단계(문제 정의→맥락 주입→검증 우선 구축→구조화·지휘) 프레임워크. '실밸개발자' AX 해커톤 사례 기반.
* [AI 네이티브 개발: 목표와 검증, 그리고 그것만으로 부족한 다섯 가지](ai-practice/ai-native-development-guide.md) - 목표와 검증을 적는 법, 둘을 지켜도 나는 사고 다섯 가지(경계, 검증의 독립성, 구조 유지, 설정의 수명, 사람의 이해)와 막는 방법, 근거의 강도, 하지 않기로 한 것.
* [AI 네이티브 개발 학습 Q&A](ai-practice/learner-questions.md) - 질문 24개와 막힌 지점(CI와 차단 규칙의 차이, 다른 AI를 쓰는 법, 우산 규칙과 소화기 규칙, 목표와 검증을 적는 법, 검증 방법을 고르는 법).
