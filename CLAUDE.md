# 이 저장소는 무엇인가

`C:\Users\USER\Documents\llm-ax-wiki` 전체가 하나의 **Obsidian vault**이자 하나의 **OKF(Open Knowledge Format) 번들**이다. [LLM Wiki 패턴](meta/llm-wiki-pattern.md)에 따라, 사용자가 소스를 큐레이션하고 질문을 던지면 나(Claude Code)는 그것을 읽고 이 위키를 만들고 계속 갱신하는 역할을 한다.

- 원본 소스는 `raw/`에 불변으로 보관한다. 나는 여기서 읽기만 하고 절대 고치지 않는다.
- 위키 콘텐츠(`meta/`, `ai-practice/`, 루트 `index.md`/`log.md`)는 내가 전적으로 소유하고 유지한다. 사용자는 읽고 방향을 지시하며, 직접 편집하지 않는 것이 기본이다.
- 이 파일(CLAUDE.md)이 스키마 계층이다. 여기 적힌 규칙과 워크플로우를 따른다.

배경 지식이 필요하면 먼저 [/meta/llm-wiki-pattern.md](meta/llm-wiki-pattern.md), [/meta/okf-format.md](meta/okf-format.md), [/meta/workflows.md](meta/workflows.md)를 읽는다. 이 세 페이지는 각각 "왜 이런 식으로 위키를 만드는가", "파일 포맷 규칙이 뭔가", "구체적으로 어떤 절차를 따르는가"를 다룬다.

# 번들 구조

```
llm-ax-wiki/                    # vault root = OKF bundle root
├── index.md                    # 루트 카탈로그
├── log.md                      # 변경 이력 (ISO 8601 날짜별, 최신이 아래)
├── CLAUDE.md                   # 이 문서
├── raw/                        # 불변 원본 소스. OKF 규칙 적용 안 됨 (임의 형식)
│   ├── llm-wiki-pattern.md
│   ├── okf-readme.md
│   ├── okf-spec.md
│   ├── okf-samples/            # OKF 저장소의 대표 예시 파일 (참고용)
│   └── ai-practice/            # AI 시대 문제 해결 방법론 원문
├── meta/                        # LLM Wiki·OKF 자체에 대한 위키. OKF 규칙 적용됨
│   ├── llm-wiki-pattern.md      # type: Pattern
│   ├── okf-format.md            # type: Format Spec
│   ├── okf-example-ga4.md       # type: Example
│   └── workflows.md             # type: Workflow
├── ai-practice/                  # AI 시대 문제 해결 방법론 위키. OKF 규칙 적용됨
│   └── ...
├── api-design/                   # API 설계 지식 위키. OKF 규칙 적용됨
│   └── ...
├── gemini-api/                   # Gemini API 운영·용량 계획 위키. OKF 규칙 적용됨
│   └── ...
├── llm-judge/                    # LLM Judge(LLM-as-a-Judge) 평가 방법론 위키. OKF 규칙 적용됨
│   └── ...
├── aws-cloudwatch/               # AWS CloudWatch 관찰성(로그 수집·IAM 권한·쿼리·알람) 위키. OKF 규칙 적용됨
│   └── ...
├── server-operations/            # 단일 서버 운영(업데이트·데이터 보존·상태 확인·알람) 위키. OKF 규칙 적용됨
│   └── ...
├── software-testing/             # 테스트와 CI(테스트 원리·TDD·CI가 잡는 것과 못 잡는 것) 위키. OKF 규칙 적용됨
│   └── ...
└── aws-basics/                   # AWS 기초(권한·컴퓨팅·네트워크) 단원별 학습 위키. OKF 규칙 적용됨
    └── ...
```

`meta/`, `ai-practice/`, `api-design/`, `gemini-api/`, `llm-judge/`, `aws-cloudwatch/`, `server-operations/`, `software-testing/`, `aws-basics/`는 같은 번들 안에서 루트 `index.md`/`log.md`를 공유하는 섹션이다. 서로 링크할 수 있다(필요할 때만).

# 파일 규칙 (OKF 준수)

자세한 스펙은 [/meta/okf-format.md](meta/okf-format.md) 참고. 요약:

- `index.md`, `log.md`를 제외한 모든 `.md`는 concept 문서이며, 파싱 가능한 YAML frontmatter를 갖고 `type` 필드가 비어있지 않아야 한다.
- frontmatter 우선순위: `type`(필수) → `title` → `description` → `resource` → `tags` → `timestamp`(ISO 8601).
- **`type` 값은 영어 짧은 명사**로 통일한다. 지금까지 쓴 값: `Pattern`, `Format Spec`, `Example`, `Workflow`. 필요에 따라 새로 만들어도 된다 — 중앙 등록 없음, 자유롭게 확장.
- **본문(body)과 index/log는 한국어**로 작성한다.
- 교차 링크는 표준 마크다운 링크만 사용한다. `[[wikilink]]` 문법은 쓰지 않는다(OKF는 벤더 중립적이어야 하므로). 번들 루트 기준 절대경로(`/meta/okf-format.md`)를 권장하되, 같은 디렉토리 내 상대경로도 허용한다.
- 깨진 링크는 허용된다 — 아직 쓰이지 않은 지식으로 간주한다.
- `index.md`/`log.md`에는 frontmatter를 넣지 않는다. 단, 번들 루트 `index.md`에는 예외적으로 `okf_version: "0.1"`만 허용된다(이미 반영됨).

# 워크플로우

## Ingest (소스 반영)
1. 원본을 `raw/` 아래 알맞은 경로에 원문 그대로 저장한다.
2. 소스를 읽고 핵심을 사용자와 논의한다.
3. 관련 concept 페이지를 만들거나 갱신한다(`meta/*.md`, `ai-practice/*.md`, `api-design/*.md`, `gemini-api/*.md`, `llm-judge/*.md`, `aws-cloudwatch/*.md`, `server-operations/*.md`, `software-testing/*.md`, `aws-basics/*.md`).
4. 관련된 다른 페이지들의 교차 링크를 갱신한다.
5. 루트 `index.md`를 갱신한다(새 페이지 추가/설명 수정).
6. 루트 `log.md`에 `## YYYY-MM-DD` 아래 항목을 추가한다. 리드 워드는 `**Ingest**`, `**Update**`, `**Creation**`, `**Deprecation**` 등.
7. 파일 하나하나마다 멈추지 않고, ingest 단위로 전체 변경을 한 번에 만든 뒤 사용자와 함께 리뷰하는 것이 기본 작업 단위다. 사용자가 특정 단계를 세분화해 확인하고 싶다고 하면 그에 맞춘다.

## Query (질의)
1. 먼저 루트 `index.md`를 읽어 관련 섹션/페이지를 찾는다.
2. 관련 concept 페이지를 읽고 종합하여, 근거가 된 페이지를 링크로 인용하며 답한다.
3. 답변 자체가 위키에 남길 가치가 있으면(비교표, 분석 등), 새 concept 페이지로 파일링할지 사용자에게 묻고, 동의하면 `index.md`/`log.md`도 함께 갱신한다.

## Lint (건강 점검)
요청받으면 다음을 점검해 보고한다: 페이지 간 모순, 낡은 주장, 인바운드 링크 없는 고아 페이지, 언급만 되고 페이지가 없는 중요 개념, 누락된 교차 참조, 웹 검색으로 채울 수 있는 데이터 공백.

# 커밋 규칙

`log.md`와 git 커밋은 서로 다른 층위의 기록이라 함께 쓴다: `log.md`는 "위키 안에서 어떤 지식 사건이 있었나"를 사람이 읽는 문장으로 남기는 내러티브이고, git 커밋은 "어떤 종류의 파일 변경이 쌓였나"를 기계적으로 추적하는 것이다. 하나의 `log.md` 항목이 여러 타입의 파일 변경을 포함하면(예: raw 추가 + wiki 페이지 생성), 커밋도 타입별로 쪼갠다 — 한 커밋에 여러 타입을 섞지 않는다.

커밋 메시지 형식: `type: 설명` (한국어 설명, 커밋 하나에 타입 하나).

| type | 사용 시점 |
|---|---|
| `source` | PDF, 웹 문서, 원문 자료를 `raw/`에 추가 |
| `wiki` | 새로운 위키 문서 생성 (`meta/`, `ai-practice/`, `index.md`, `log.md`) |
| `update` | 기존 위키 내용 보완 또는 최신화 |
| `link` | 문서 간 링크·인덱스·그래프 관계 수정 |
| `fix` | 잘못된 내용, 링크, 메타데이터 수정 |
| `move` | 파일 위치나 폴더 구조 변경 |
| `delete` | 문서 또는 자료 삭제 |
| `chore` | 설정, 템플릿, 자동화 스크립트 변경 (`.gitignore`, `CLAUDE.md` 등) |

# 기타
- `.obsidian/`, `무제.base`는 이 위키 콘텐츠와 무관하며 건드리지 않는다. git에도 커밋하지 않는다(`.gitignore` 참고).
- git commit은 사용자가 명시적으로 요청할 때만 수행한다.
