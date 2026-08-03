# 변경 이력

## 2026-07-15
* **Initialization**: 위키 루트를 OKF 번들로 초기화. `raw/`, `meta/`, `index.md`, `log.md`, `/CLAUDE.md` 구조 확정.
* **Ingest**: [OKF README](/raw/okf-readme.md), [OKF SPEC v0.1](/raw/okf-spec.md)을 raw로 저장하고, [OKF (Open Knowledge Format)](/meta/okf-format.md) 페이지로 종합.
* **Ingest**: 사용자가 제공한 [LLM Wiki 아이디어 원문](/raw/llm-wiki-pattern.md)을 raw로 저장하고, [LLM Wiki 패턴](/meta/llm-wiki-pattern.md) 페이지로 종합.
* **Creation**: 두 소스의 통합 절차를 [이 위키의 Ingest/Query/Lint 워크플로우](/meta/workflows.md)로 정리.
* **Correction**: 처음 가져온 GA4 샘플 파일 4개는 index.md가 가리키는 `datasets/`·`references/`·`tables/` 중 일부만 발췌한 반쪽짜리라 링크가 다 끊겨 있었음. `bundles/ga4/` 전체 17개 파일을 다시 받아 [/raw/okf-samples/ga4/](/raw/okf-samples/ga4/index.md)로 교체.
* **Ingest**: GA4 번들 17개 파일 전체를 분석해, 스펙의 권장사항과 실제 생산 관례가 갈리는 지점(type 세분화 대신 tags 사용, 절대경로 대신 상대경로 링크, 방사형 링크 구조)을 [OKF 실전 사례 — GA4 표본 번들](/meta/okf-example-ga4.md) 페이지로 정리.

## 2026-07-21
* **Ingest**: 유튜브 영상("실밸개발자" AX 인재전쟁 해커톤 사례, https://www.youtube.com/watch?v=ViJxFYuVcfs) 요약/분석문을 [/raw/ai-practice/ax-talent-war-orchestrator-judge.md](/raw/ai-practice/ax-talent-war-orchestrator-judge.md)로 저장. 새 섹션 `ai-practice/`를 만들어 [개요](/ai-practice/overview.md)와 [Orchestrator & Judge 프레임워크](/ai-practice/orchestrator-judge-framework.md) 2개 concept 페이지 생성 — AI 시대 인재의 4단계(문제 정의→맥락 주입→검증 우선 구축→구조화·지휘) 프레임워크를 실전 예시·거절 피드백 패턴과 함께 정리.
* **Link**: [Orchestrator & Judge 프레임워크](/ai-practice/orchestrator-judge-framework.md)에 "이 위키와의 연결" 섹션을 추가해 [LLM Wiki 패턴](/meta/llm-wiki-pattern.md)의 Ingest 워크플로우·OKF frontmatter와의 대응/차이점을 비교표로 정리. [LLM Wiki 패턴](/meta/llm-wiki-pattern.md)에도 역방향 링크("관련 방법론" 섹션) 추가.
* **Update**: 루트 [index.md](/index.md)에 "AI 시대 문제 해결 방법론 (ai-practice/)" 섹션 추가.

## 2026-07-22
* **Move**: `wonjunchoi-arc/LLM-WIKI-OKF` 저장소를 GitHub template repository로 전환한 뒤, 임상시험(`clinical/`, `raw/clinical/`)·CSR TLF(`csr-tlf/`, `raw/csr-tlf/`) 등 비공개·연습용 도메인을 제외하고 `meta/`·`ai-practice/`·`raw/`(해당 서브셋)만 새 로컬 저장소 `llm-ax-wiki`로 분리. git 히스토리는 새로 시작하며, 원격 레포는 아직 생성 전.

## 2026-07-23
* **Creation**: 새 섹션 `api-design/`을 만들고 [API 설계 기초: 명세(OpenAPI)부터 안전한 연동까지](/api-design/api-design-basics.md)를 작성. OpenAPI Initiative, IETF RFC, Google API Design Guide/AIP, OWASP의 현행 공식 자료를 바탕으로 API 계약, HTTP·리소스, 데이터 모델, 비동기 Job, 오류·재시도, 인증·인가, 호환성, 계약 테스트를 초보자 관점에서 종합. [섹션 개요](/api-design/overview.md)와 루트 [index](/index.md)도 함께 갱신.

## 2026-07-29
* **Ingest**: Gemini Provisioned Throughput·GSU 산정 가이드 원문을 [/raw/gemini-api/provisioned-throughput-gsu-guide-2026-07.md](/raw/gemini-api/provisioned-throughput-gsu-guide-2026-07.md)로 저장. 새 섹션 `gemini-api/`를 만들어 [개요](/gemini-api/overview.md), [Provisioned Throughput과 GSU 산정](/gemini-api/provisioned-throughput-and-gsu.md)(일반 개념·공식·가격·모니터링), [OCR·매핑 파이프라인 GSU 산정 사례](/gemini-api/ocr-mapping-pipeline-gsu-case-study.md)(현재 프로젝트의 Gemini 3.1 Pro OCR + Gemini 3.5 Flash 매핑 파이프라인에 실측값을 적용한 사례) 3개 페이지로 정리 — 응답시간과 QPS/GSU 소비량이 별개 개념이라는 점, 조정 토큰(소진율) 계산, 롤링 윈도우, spillover/dedicated/shared 초과 처리 정책이 핵심.
* **Update**: 루트 [index.md](/index.md)에 "Gemini API (gemini-api/)" 섹션 추가.

## 2026-08-03
* **Ingest**: LangSmith의 LLM 평가 체계 정리문을 [/raw/llm-judge/langsmith-evaluation-2026-08.md](/raw/llm-judge/langsmith-evaluation-2026-08.md)로 저장. 새 섹션 `llm-judge/`를 만들어 [개요](/llm-judge/overview.md)(LLM Judge가 필요한 이유, 평가 방식의 기본 축, 위치 편향 등 Judge의 편향, 좋은 Judge 설계 원칙 — 벤더 공통)와 [LangSmith 평가 프레임워크](/llm-judge/langsmith-evaluation-framework.md)(Dataset/Target/Evaluator/Experiment, Offline/Online 평가, Pairwise, Annotation Queue, 사람 피드백으로 Judge를 개선하는 루프 — LangSmith 고유 구현) 2개 페이지로 정리. 이 섹션은 벤더 공통 개념(overview)과 벤더별 구현(langsmith-evaluation-framework 등)을 분리해, 이후 OpenAI·Anthropic의 평가 가이드가 들어와도 같은 구조로 페이지만 추가하면 되도록 설계했다.
* **Update**: 루트 [index.md](/index.md)에 "LLM Judge (llm-judge/)" 섹션 추가.
* **Ingest**: Anthropic·OpenAI의 평가 체계 정리문을 각각 [/raw/llm-judge/anthropic-agent-evaluation-2026-08.md](/raw/llm-judge/anthropic-agent-evaluation-2026-08.md), [/raw/llm-judge/openai-evaluation-2026-08.md](/raw/llm-judge/openai-evaluation-2026-08.md)로 저장. `llm-judge/`에 [Anthropic Agent 평가 체계](/llm-judge/anthropic-agent-evaluation.md)(Task/Trial, Capability/Regression Eval, 코드·모델·사람 Grader, 결과 vs 과정 평가, Agent Harness, Pass@k/Pass^k, Petri 자동 감사)와 [OpenAI 평가 프레임워크](/llm-judge/openai-evaluation-framework.md)(Specify→Measure→Improve, Golden Set, Error Analysis, Rubric, 6종 Grader, Evals API, PaperBench의 계층적 Rubric·Judge Benchmark) 2개 페이지를 추가. [LLM Judge 개요](/llm-judge/overview.md)에 이번에 새로 드러난 벤더 공통 개념(Task/Trial, Capability vs Regression, 결과 vs 과정 평가, Agent Harness 버전 관리, Golden Set/Error Analysis 패턴, 과도한 추론·평가 기준 혼합 편향)을 반영했다.
* **Update**: 루트 [index.md](/index.md)의 "LLM Judge" 섹션에 Anthropic·OpenAI 페이지 2개 추가.
