---
type: Guide
title: 'CloudWatch 지표·알람·대시보드'
description: 로그와 지표의 차이, 로그에서 지표를 만드는 세 가지 방법(metric filter·EMF·PutMetricData), dimension 비용 함정, 알람 구성과 저트래픽 설정, 대시보드, LLM 서비스용 시작 세트.
tags:
- aws
- cloudwatch
- metrics
- alarms
- dashboards
timestamp: '2026-11-24T00:00:00+09:00'
---

# CloudWatch 지표·알람·대시보드

> [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 4단원. [Logs Insights](/aws-cloudwatch/logs-insights-queries.md)는 사람이 물어봐야 답한다. 자동으로 감시하려면 지표가 필요하다. **무엇에** 알람을 걸지(증상 기준, 바깥 감시, worker heartbeat)는 도구와 무관한 판단이라 [상태 확인과 알람](/server-operations/health-checks-and-alerting.md)에 따로 정리했다.

## 로그와 지표

| | 로그 | 지표 |
|---|---|---|
| 무엇 | 사건 한 건 한 건의 기록 | 시간별로 모은 **숫자 하나** |
| 예 | "j1의 mapping 호출, 토큰 1,200, $0.066" | "10:00~10:05 실패 3건" |
| 잘하는 것 | 파고들기 | 자동 감시, 그래프, 알람 |

비유: 로그는 진료 기록부, 지표는 체온 그래프, 알람은 "38도 넘으면 호출".

지표의 구성: **네임스페이스**(폴더) / **지표 이름**(무엇을 재나) / **dimension**(어떤 기준으로 나눠 보나) / 시각별 값. CloudWatch가 기간(예: 5분)마다 합계·평균·최대·p95 등을 계산한다.

## 로그에서 지표를 만드는 세 가지 방법

1. **metric filter (추천)**: log group에 "이런 줄이 오면 이 값을 지표로"라는 규칙을 건다. 앱 코드 수정이 없고 IaC로 관리한다.
   ```text
   패턴:   { $.msg = "llm_call" }
   값:     $.cost_usd
   지표:   MyNamespace / LlmCostUsd
   나누기: service = $.service, op = $.op
   ```
   JSON 로그라서 `$.필드`로 바로 꺼낸다.
2. **EMF(Embedded Metric Format)**: 로그 JSON에 `_aws` 칸을 넣어 "이 줄의 이 값은 지표"라고 표시한다. 규칙 없이 자동 추출되지만 앱 코드를 고쳐야 하고 줄이 길어진다. AWS 문서상 예전에 필요하던 `x-amzn-logs-format: json/emf` 헤더는 이제 필수가 아니고 Docker awslogs 드라이버에도 `awslogs-format` 옵션이 있지만, awslogs 경유 동작은 실제로 확인해야 한다.
3. **코드에서 직접 전송(PutMetricData)**: 호출마다 API를 하나 더 부르고 권한도 필요하다. 보통 필요 없다.

## 가장 큰 함정: dimension

**dimension 조합 하나하나가 별개의 지표**이고, 지표마다 매달 과금된다.

```text
dimension = service, op   → 조합 약 10개           ✅
dimension = job            → job마다 새 지표 수천 개  ❌
```

* 로그에는 job id를 마음껏 넣어도 되지만, 지표 dimension에는 **값 종류가 적고 고정된 것**(service, op, model)만 넣는다.
* metric filter는 dimension 조합이 짧은 시간에 너무 많이 생기면(1,000개 수준) AWS가 필터를 비활성화한다.
* "이 job이 얼마 썼나"는 지표가 아니라 로그 쿼리로 본다.

## 알람

```text
무엇을   LlmFailures
얼마마다 5분 합계
조건     3 이상이
몇 번    연속 2번(=10분)
→ 알림   SNS → 이메일 또는 Slack
```

* 상태: OK / ALARM / INSUFFICIENT_DATA(데이터 없음).
* **저트래픽 서비스**: 호출이 없는 시간에는 지표 데이터 자체가 없다. "데이터 없음 = 정상"(`treat missing data as notBreaching`)으로 두지 않으면 알람이 계속 울린다.
* Slack은 SNS를 AWS의 채팅 연동 서비스(예전 이름 AWS Chatbot)에 연결한다. 가장 단순한 시작은 이메일이다.
* **기준값은 실제 로그가 1~2주 쌓인 뒤 평소 값을 보고** 정한다.

## 대시보드

* 지표 그래프와 **Logs Insights 쿼리 결과 표**를 한 화면에 붙일 수 있다.
* Grafana도 CloudWatch 지표를 데이터 소스로 읽는다. 지표를 잘 만들어 두면 나중에 화면만 옮기면 된다.

## LLM 서비스용 시작 세트(예)

| 지표 (metric filter, dimension: service, op) | 값 |
|---|---|
| LlmCalls | `llm_call` 줄마다 1 |
| LlmFailures | `outcome != "ok"`인 줄마다 1 |
| LlmCostUsd | `cost_usd` |
| LlmLatencyMs | `latency_ms` |
| LlmSchemaFallbacks | 스키마 폴백 줄마다 1 |

알람 3개(10분 실패 건수, 시간당 비용, p95 지연)와 대시보드 1개로 시작한다. metric filter·알람·SNS·대시보드는 인프라 쪽 설정이라 IaC로 관리하고, 개발자에게는 지표·대시보드 읽기 권한이 필요하다.
