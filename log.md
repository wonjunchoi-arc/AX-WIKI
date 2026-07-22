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
