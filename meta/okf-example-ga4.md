---
type: Example
title: OKF 실전 사례 — GA4 표본 번들
description: OKF 저장소가 자체 reference agent로 생성한 GA4 이커머스 데이터셋 번들을 분석해 실제 관례를 정리.
resource: https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf/bundles/ga4
tags:
- okf
- example
- ga4
timestamp: '2026-07-15T00:00:00+09:00'
---

# 개요
[OKF](okf-format.md)는 스펙(SPEC.md)만 보면 추상적이다. OKF 저장소가 자신의 reference agent로 직접 생성해 공개한 3개 표본 번들 중 하나인 `bundles/ga4/`(Google Analytics 4 이커머스 공개 데이터셋)를 17개 파일 전부 받아 분석했다. 스펙의 "권장" 사항과 실제 생산자가 선택한 방식이 어디서 갈리는지가 특히 유용하다. 전체 원문은 [/raw/okf-samples/ga4/](/raw/okf-samples/ga4/index.md)에 그대로 보관되어 있다.

# 번들 구조
```
bundles/ga4/
├── index.md                                   # 3개 하위 디렉토리로 안내
├── datasets/
│   ├── index.md
│   └── ga4_obfuscated_sample_ecommerce.md     # type: BigQuery Dataset
├── tables/
│   ├── index.md
│   └── events_.md                             # type: BigQuery Table
└── references/
    ├── index.md                               # joins/, metrics/ 두 하위로 안내
    ├── joins/
    │   ├── index.md
    │   └── events___ads_clickstats.md         # type: Reference, tags: [join, Google Ads]
    └── metrics/
        ├── index.md
        └── (8개 지표 파일)                     # 전부 type: Reference, tags: [metric]
```
총 concept 문서는 10개(dataset 1 + table 1 + join 1 + metric 8), index.md는 6개.

# 실제로 확인된 관례 — 스펙과 다르거나 스펙이 명시하지 않은 부분

## 1. `type`을 세분화하지 않고 `tags`로 구분한다
스펙 예시(§4.1)는 `Metric`, `Playbook` 같은 세분화된 type을 든다. 하지만 실제 GA4 번들은 `references/` 아래 전부를 뭉뚱그려 **`type: Reference`** 하나로 쓰고, `metric`인지 `join`인지는 **`tags`**와 **디렉토리 위치**(`references/metrics/` vs `references/joins/`)로만 구분한다.

```yaml
# references/metrics/event_count.md
type: Reference
tags: [metric]

# references/joins/events___ads_clickstats.md
type: Reference
tags: [join, Google Ads]
```

→ 시사점: `type`은 "이게 큰 틀에서 뭔가"(테이블인가, 데이터셋인가, 참조자료인가)만 구분하는 굵은 축으로 쓰고, 세부 구분은 tags·디렉토리에 맡기는 쪽이 실전에서 선호된다. 우리 위키에서 `type`을 새로 만들 때 지나치게 잘게 쪼개지 말 것.

## 2. 절대경로 대신 상대경로 링크를 실제로 쓴다
스펙(§5.1)은 `/`로 시작하는 번들 루트 기준 절대경로를 "권장"한다고 명시한다. 그런데 `tables/events_.md` 본문은 실제로 이렇게 링크한다:

```markdown
# Metrics
- [Event Count](../references/metrics/event_count.md) — Total number of events.
```

절대경로(`/references/metrics/event_count.md`)가 아니라 **상대경로**(`../references/metrics/event_count.md`)다. 8개 지표 전부 이 방식으로 연결되어 있다.

→ 시사점: "권장"은 강제가 아니다. 실제 생산자(agent)는 그 순간 파일이 위치한 디렉토리 기준 상대경로를 더 쉽게 생성한다. 우리 위키에서는 절대경로를 기본으로 하기로 이미 정했지만(→ [워크플로우](workflows.md)), 상대경로가 섞여도 OKF 위반은 아니라는 점을 알아둔다.

## 3. `# Citations`는 짧고, 외부 실제 문서 URL 하나로 끝나는 경우가 많다
지표 파일들은 전부 이런 패턴이다: 한 줄 설명 → SQL 스니펫 코드블록 → `# Citations`에 Google 공식 문서 URL 하나. 화려한 각주 번호(`[1]`) 없이 그냥 URL을 나열하는 축약형도 실제로 쓰인다(스펙 §8 예시는 `[1] [제목](url)` 형식이지만, 실전에서는 `- url`만 쓴 파일도 있었다).

## 4. Dataset·Table·Reference는 서로 다른 방향으로 링크되지 않는다
흥미롭게도 `datasets/ga4_obfuscated_sample_ecommerce.md`(Dataset)는 `tables/events_.md`(Table)를 링크하지 않는다 — 오히려 둘 다 같은 원본 데이터셋을 설명할 뿐 서로를 참조하지 않고, 링크는 오직 **Table → Reference(metrics/joins)** 방향으로만 존재한다. 즉 이 번들의 그래프는 완전히 상호연결된 게 아니라, "구체적 자산(Table)에서 그 자산에 적용 가능한 재사용 가능 지식(Reference)으로" 뻗어나가는 방사형 구조에 가깝다.

→ 시사점: OKF가 "그래프 모양"이라고 강조하지만(§10), 실제로는 모든 concept이 촘촘하게 링크될 필요는 없다. 관계가 있을 때만 링크하면 된다 — 억지로 모든 페이지를 서로 이어붙이려 하지 않는다.

# 이 위키에 대한 함의
- 새 섹션을 채울 때도 `type`을 지나치게 세분화하지 말고 굵은 축으로 유지하며, 세부 구분은 `tags`로 처리하는 쪽을 기본으로 한다.
- 링크는 절대경로를 기본으로 하되(→ [/CLAUDE.md](/CLAUDE.md)), 상대경로가 더 자연스러운 경우(같은 디렉토리 내 형제 문서)까지 억지로 바꾸지 않는다.
- 모든 페이지를 서로 링크하려 하지 않는다. 실제 관계가 있을 때만 링크한다.

# Citations
- [/raw/okf-samples/ga4/index.md](/raw/okf-samples/ga4/index.md) 이하 17개 파일 전체 원문
- https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf/bundles/ga4
