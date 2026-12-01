---
type: Guide
title: 'Logs Insights: 쌓인 로그에 질문하기'
description: CloudWatch Logs Insights의 사용 흐름, 파이프 문법(fields·filter·stats·sort·limit), LLM 호출 로그로 op별 비용·캐시 적중률·job 추적을 묻는 쿼리 예시.
tags:
- aws
- cloudwatch
- logs-insights
- query
timestamp: '2026-11-24T00:00:00+09:00'
---

# Logs Insights: 쌓인 로그에 질문하기

> [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 3단원. 로그 모양은 [LLM 호출 로그 설계](/aws-cloudwatch/llm-call-log-design.md)를 따른다고 가정한다.

## 사용 흐름

CloudWatch 콘솔 → Logs Insights에서:

1. log group 고르기(여러 개 동시 가능)
2. 시간 범위 고르기
3. 쿼리 쓰기
4. 실행 → 표. 시간별 집계면 그래프로도 본다

**요금은 뒤진 로그 양만큼** 나온다. log group과 시간 범위를 필요한 만큼만 고른다. 자주 쓰는 쿼리는 이름을 붙여 저장하고, 대시보드에 붙일 수 있다([지표·알람·대시보드](/aws-cloudwatch/metrics-alarms-dashboards.md)).

## 문법: 컨베이어 벨트

명령을 `|`로 잇는다. 로그가 왼쪽에서 오른쪽으로 지나가며 단계마다 걸러지고 정리된다. **순서가 중요하다**: `filter`를 `stats` 앞에 둬야 거른 뒤 계산한다.

| 명령 | 하는 일 | 예 |
|---|---|---|
| `fields` | 보고 싶은 칸 고르기 | `fields @timestamp, job, op` |
| `filter` | 조건에 맞는 줄만 | `filter op = "mapping" and latency_ms > 10000` |
| `stats` | 묶어서 계산 | `stats count(), avg(latency_ms) by op` |
| `sort` | 정렬 | `sort @timestamp desc` |
| `limit` | 개수 제한 | `limit 20` |

`@`가 붙은 칸은 CloudWatch가 자동으로 붙인다: `@timestamp`(시각), `@message`(줄 전체 글자), `@logStream`(어느 컨테이너). 나머지는 JSON 필드에서 자동 인식된다. 우리가 넣은 `msg`(사건 이름)와 `@message`(줄 전체)는 다르다.

## 예시 데이터

| 시각 | service | job | op | input | cache_read | cache_write | output | latency_ms | cost_usd |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 10:00:01 | svc-b | j1 | mapping_warmup | 10 | 0 | 68,002 | 0 | 2,100 | 0.4676 |
| 10:00:09 | svc-b | j1 | mapping | 1,200 | 68,002 | 0 | 812 | 8,200 | 0.0663 |
| 10:00:10 | svc-b | j1 | mapping | 1,200 | 68,002 | 0 | 790 | 9,100 | 0.0657 |
| 10:00:15 | svc-b | j1 | verification | 900 | 0 | 0 | 150 | 3,000 | 0.0091 |
| 10:05:02 | svc-a | j2 | extract_warmup | 30 | 0 | 7,110 | 1 | 1,500 | 0.0196 |
| 10:05:30 | svc-a | j2 | extract | 400 | 7,110 | 0 | 2,100 | 26,000 | 0.0255 |
| 10:05:31 | svc-a | j2 | extract | 400 | 0 | 7,110 | 2,050 | 41,000 | 0.0430 |

(svc-b는 Opus 단가, svc-a는 Sonnet 단가로 계산한 값이다.)

## 질문 1. op별로 돈과 시간을 얼마나 썼나

```text
filter msg = "llm_call"
| stats count() as calls, sum(cost_usd) as cost, avg(latency_ms) as avg_ms by service, op
| sort cost desc
```

| service | op | calls | cost | avg_ms |
|---|---|---:|---:|---:|
| svc-b | mapping_warmup | 1 | 0.4676 | 2,100 |
| svc-b | mapping | 2 | 0.1321 | 8,650 |
| svc-a | extract | 2 | 0.0685 | 33,500 |
| svc-a | extract_warmup | 1 | 0.0196 | 1,500 |
| svc-b | verification | 1 | 0.0091 | 3,000 |

예열 한 번(캐시 쓰기)이 가장 비싸지만, 뒤따르는 본 호출은 캐시를 읽어 싸진다. 예열이 비용을 줄이는 구조가 표에 드러난다.

## 질문 2. 캐시가 제대로 맞았나

```text
filter msg = "llm_call"
| stats sum(cache_read_tokens) * 100 / (sum(input_tokens) + sum(cache_read_tokens) + sum(cache_write_tokens)) as hit_pct by op
```

| op | hit_pct |
|---|---:|
| mapping | 98.3 |
| extract | 47.3 |

extract는 예열을 했는데도 두 번째 호출이 캐시를 읽지 못하고 **새로 썼다**(cache_write 7,110). 예열 요청과 실제 요청이 조금 달라 캐시 키가 어긋났다는 신호다. `stats` 안 계산식 문법은 실제 로그에서 실행해 확인한다.

## 질문 3. 그 job에 무슨 일이 있었나 (trace 화면 대신)

```text
filter job = "j2"
| fields @timestamp, op, cache_read_tokens, cache_write_tokens, latency_ms, msg
| sort @timestamp asc
```

`msg` 조건 없이 job으로만 거르면 그 job의 호출·재시도·경고·실패가 시간순으로 모두 나온다. 모든 로그에 job을 붙여 둔 덕분이다([문맥 전달](/aws-cloudwatch/structured-logging-python.md)).

## 자주 쓸 질문

```text
# 시간대별 비용 추이 (그래프로 보기)
filter msg = "llm_call" | stats sum(cost_usd) by bin(1h)

# op별 95% 지점 지연 (100번 중 95번은 이보다 빠름)
filter msg = "llm_call" | stats pct(latency_ms, 95) by op

# 실패만
filter msg = "llm_call" and outcome != "ok" | stats count() by op, outcome

# SDK 재시도 횟수
filter msg like /Retrying request/ | stats count() by op
```

`bin(1h)`은 1시간 단위로 묶기다.
