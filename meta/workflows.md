---
type: Workflow
title: 이 위키의 Ingest / Query / Lint 워크플로우
description: 이 위키에서 소스를 반영하고, 질문에 답하고, 건강 상태를 점검하는 구체적 절차.
tags:
- workflow
- ingest
- query
- lint
timestamp: '2026-07-15T00:00:00+09:00'
---

# 개요
[LLM Wiki 패턴](llm-wiki-pattern.md)이 정의하는 세 가지 연산(ingest/query/lint)을, [OKF](okf-format.md) 파일 규칙 위에서 이 위키가 구체적으로 어떻게 수행하는지 정의한다. 최종 확정본은 [/CLAUDE.md](/CLAUDE.md)에 있다.

# Ingest (소스 반영)
1. 원본을 `raw/` 아래 알맞은 하위 경로에 원문 그대로 저장한다(불변). `meta/` 소스는 `raw/*.md`, `ai-practice/` 소스는 `raw/ai-practice/*.md`.
2. 소스를 읽고 핵심 내용을 사용자와 논의한다.
3. 관련 concept 페이지(`meta/*.md` 또는 `ai-practice/*.md`)를 새로 만들거나 갱신한다. frontmatter의 `type`은 영어 짧은 명사, 본문은 한국어.
4. 새/변경된 concept과 관련된 다른 페이지들의 교차 링크(표준 마크다운 링크, 번들 루트 기준 절대경로 `/...` 권장)를 갱신한다.
5. 루트 `index.md`에 새 페이지를 추가하거나 설명을 갱신한다.
6. 루트 `log.md`에 `## YYYY-MM-DD` 아래 `**Ingest**: ...` 항목을 추가한다.
7. 사용자에게 요약을 보여주고 확인/수정 요청을 받는다(파일 단위가 아니라 ingest 단위로 한 번에 리뷰하는 것을 기본으로 하되, 사용자가 원하면 세분화 가능).

# Query (질의)
1. 먼저 루트 `index.md`를 읽어 관련 섹션/페이지를 찾는다.
2. 관련 concept 페이지들을 열어 종합한 뒤, 어떤 페이지를 근거로 했는지 링크와 함께 답한다.
3. 질문에 대한 답이 그 자체로 위키에 남길 가치가 있는 새로운 종합(비교표, 분석 등)이면, 새 concept 페이지로 파일링하고 `index.md`/`log.md`를 갱신할지 사용자에게 묻는다.

# Lint (건강 점검)
사용자가 요청하면 다음을 점검하고 보고한다:
- 페이지 간 모순되는 주장
- 새 소스에 의해 낡아진 주장
- 인바운드 링크가 없는 고아 페이지
- 언급만 되고 자기 페이지가 없는 중요 개념
- 누락된 교차 참조
- 웹 검색으로 채울 수 있는 데이터 공백

# 이 위키 특유의 규칙
- **번들 구조**: 루트 하나에 `index.md`/`log.md`를 공유하고, `meta/`(이 패턴·포맷 자체에 대한 지식)와 `ai-practice/`(AI 시대 문제 해결 방법론 지식)가 하위 폴더로 공존한다.
- **언어**: 본문은 한국어, `type` 필드 값은 영어 짧은 명사.
- **raw/의 구조는 OKF 규칙을 따르지 않는다** — raw는 원본 보존용이며 임의 형식이어도 된다. OKF의 frontmatter/index/log 규칙은 `meta/`, `ai-practice/`, 루트 `index.md`/`log.md`에만 적용된다.
