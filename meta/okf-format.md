---
type: Format Spec
title: OKF (Open Knowledge Format)
description: YAML frontmatter가 있는 마크다운 파일로 지식을 표현하는 벤더 중립적 저장 포맷. v0.1.
resource: https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf
tags:
- okf
- markdown
- yaml-frontmatter
- knowledge-base
timestamp: '2026-07-15T00:00:00+09:00'
---

# 개요
OKF(Open Knowledge Format)는 지식(데이터와 시스템을 둘러싼 메타데이터, 맥락, 정제된 통찰)을 표현하기 위한 개방형 포맷이다. **YAML frontmatter가 붙은 마크다운 파일들의 디렉토리**라는 점에서 의도적으로 최소한이다. 별도 스키마 레지스트리도, 중앙 권한도, 필수 툴링도 없다. `cat`으로 읽을 수 있으면 읽을 수 있고, `git clone`으로 받을 수 있으면 배포할 수 있다.

사람이 손으로 작성하거나, 어떤 프레임워크의 에이전트든 생성하거나, 기존 카탈로그의 export 파이프라인이 만들어낼 수 있다(생산 다양성). 정적 파일 서버, 지식관리 도구(Obsidian, Notion, MkDocs), LLM, 검색 색인, 그래프 뷰어 등 무엇이든 소비할 수 있다(소비 다양성).

# 용어
- **Knowledge Bundle (번들)** — 계층적으로 구성된 지식 문서의 자기완결적 묶음. 배포의 단위. 실체로는 디렉토리 하나(+`index.md`+`log.md`+concept 파일들).
- **Concept (개념)** — 번들 안의 지식 한 단위. 마크다운 문서 하나로 표현. 유형(BigQuery 테이블 등), 추상 개념(지표, 프로세스), 또는 그 사이의 무엇이든 될 수 있다.
- **Concept ID** — 번들 내 파일 경로에서 `.md` 확장자를 뺀 것. 예: `tables/users.md` → `tables/users`.
- **Frontmatter** — 파일 맨 위 `---`로 구분된 YAML 메타데이터 블록.
- **Body** — frontmatter 이후의 모든 내용.
- **Link** — 한 concept에서 다른 concept으로의 표준 마크다운 링크. 디렉토리 구조가 암시하는 parent/child 이상의 관계를 표현.
- **Citation** — body의 주장을 뒷받침하는 외부 소스로의 링크.

# 번들 구조
```
path/to/bundle/
├── index.md                      # 선택. 점진적 열람을 위한 디렉토리 목록.
├── log.md                        # 선택. 변경 이력.
├── <concept>.md                  # 번들 루트의 개념.
└── <subdirectory>/                # 하위 디렉토리로 개념을 그룹화.
    ├── index.md
    ├── <concept>.md
    └── <subdirectory>/
        └── …
```
디렉토리 구조는 도메인과 무관하다 — 생산자가 담고자 하는 지식에 맞게 자유롭게 조직한다. git 저장소(권장, 이력·귀속·diff 제공), tarball/zip, 더 큰 저장소 내 하위 디렉토리로 배포 가능.

## 예약 파일명
| 파일명 | 용도 |
|---|---|
| `index.md` | 디렉토리 목록 |
| `log.md` | 변경 이력 |

이 둘을 제외한 모든 `.md`는 concept 문서다.

# Concept 문서
UTF-8 마크다운 파일 하나에 두 부분이 있다: (1) `---`로 구분된 YAML frontmatter 블록, (2) 자유 형식 마크다운 body.

## Frontmatter 필드
**필수**
- `type` — concept의 종류를 나타내는 짧은 문자열(예: `BigQuery Table`, `API Endpoint`, `Playbook`). 중앙에 등록되지 않는다. 생산자는 설명적인 값을 자유롭게 고르고, 소비자는 모르는 type도 관대하게 다뤄야 한다.

**권장 (우선순위 순)**
- `title` — 사람이 읽을 표시 이름. 없으면 파일명에서 유추 가능.
- `description` — 한 문장 요약. `index.md` 생성, 검색 스니펫, 미리보기에 사용.
- `resource` — 이 concept이 설명하는 실제 자산의 URI. 추상적 개념이면 생략 가능.
- `tags` — 교차 분류용 짧은 문자열 리스트.
- `timestamp` — 마지막 의미 있는 변경의 ISO 8601 시각.

**확장** — 생산자는 임의의 추가 키를 넣을 수 있다. 소비자는 모르는 키도 보존해야 하고, 모르는 필드가 있다고 문서를 거부해서는 안 된다.

## Body 관례
구조화된 마크다운(제목, 목록, 표, 코드블록)을 산문보다 우선한다. 필수 섹션은 없지만 관례적 의미를 갖는 제목들:

| 제목 | 용도 |
|---|---|
| `# Schema` | 자산의 컬럼/필드에 대한 구조화된 설명 |
| `# Examples` | 구체적 사용 예시 (보통 코드블록) |
| `# Citations` | body의 주장을 뒷받침하는 외부 소스 |

## 예시 (자산에 결속된 concept)
```markdown
---
type: BigQuery Table
title: Customer Orders
description: One row per completed customer order across all channels.
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, orders, revenue]
timestamp: 2026-05-28T14:30:00Z
---

# Schema
| Column | Type | Description |
|---|---|---|
| `order_id` | STRING | Globally unique order identifier. |
| `customer_id` | STRING | Foreign key into [customers](/tables/customers.md). |

# Citations
[1] [BigQuery table schema](https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders)
```

# 교차 링크
표준 마크다운 링크만 사용한다(Obsidian의 `[[wikilink]]` 문법이 아님 — 정적 파일 서버·LLM 등 어떤 소비자도 읽을 수 있어야 하므로).
- **절대(번들 상대) 링크** — `/`로 시작, 번들 루트 기준. **권장** 형태(문서를 하위 디렉토리 내에서 옮겨도 안정적).
- **상대 링크** — 표준 마크다운 상대 경로.

링크는 관계를 "주장"할 뿐, 관계의 종류(참조/조인/의존 등)는 링크 자체가 아니라 주변 산문이 전달한다. 소비자는 깨진 링크를 관대하게 다뤄야 한다 — 아직 쓰이지 않은 지식일 수 있기 때문이다.

# Index 파일 (§6)
frontmatter가 없다. 섹션 제목 아래 항목을 나열한다:
```markdown
# Section Heading
* [Title](relative-url) - 링크된 concept의 description에서 가져온 설명
```

# Log 파일 (§7, 선택)
ISO 8601 날짜(`YYYY-MM-DD`) 제목 아래, 최신순으로 항목을 나열한다:
```markdown
## 2026-05-22
* **Update**: Added new BigQuery table reference for [Customer Metrics](/tables/customer-metrics.md).
* **Creation**: Established the [Dataplex Playbook](/playbooks/dataplex.md).
```
`**Update**`, `**Creation**`, `**Deprecation**` 같은 굵은 선행 단어는 관례일 뿐 필수는 아니다.

# 적합성(Conformance) — 최소 요건
1. 예약파일이 아닌 모든 `.md`는 파싱 가능한 YAML frontmatter를 가져야 한다.
2. frontmatter에 비어있지 않은 `type` 필드가 있어야 한다.
3. `index.md`/`log.md`는 존재한다면 §6/§7 구조를 따라야 한다.

소비자는 다음을 이유로 번들을 거부해서는 **안 된다**: 선택 필드 누락, 미등록 `type` 값, 미등록 추가 frontmatter 키, 깨진 교차 링크, `index.md` 부재. 이 관대한 소비 모델은 번들이 성장하고, 리팩터링되고, 에이전트에 의해 부분적으로 생성되는 과정에서도 계속 유용하도록 의도된 것이다.

# 이 위키에서의 적용
- 이 폴더(`C:\Users\USER\Documents\llm-ax-wiki`) 전체가 하나의 OKF 번들 루트다.
- 루트 `index.md`/`log.md`는 [meta/](llm-wiki-pattern.md)와 ai-practice/(AI 시대 문제 해결 방법론 지식) 두 섹션을 함께 담는다.
- 콘텐츠는 한국어로 쓰되, `type` 필드 값은 영어 짧은 명사로 통일한다(예: `Pattern`, `Format Spec`, `Workflow`, `Example`).
- OKF 자체는 스토리지 포맷 스펙일 뿐 워크플로우를 규정하지 않으므로, ingest·query·lint 워크플로우는 [워크플로우 문서](workflows.md)와 [/CLAUDE.md](/CLAUDE.md)에서 별도로 정의한다.

# Citations
- [/raw/okf-readme.md](/raw/okf-readme.md)
- [/raw/okf-spec.md](/raw/okf-spec.md)
- 스펙과 실제 생산 사례가 갈리는 지점은 [OKF 실전 사례 — GA4 표본 번들](okf-example-ga4.md) 참고
