---
type: Example
title: 비동기 작업 큐 선택 사례
description: PDF·문서 AI 분석 프로젝트(Gemini 호출 1~2분, 동시 작업 소수)에 큐 선택 프레임워크를 적용해 PostgreSQL 큐 유지를 결정한 사례와, SQS·Redis로 이전할 구체적 시점.
tags:
- api-design
- async-job
- queue
- postgresql
- example
timestamp: '2026-08-06T00:00:00+09:00'
---

# 개요

[비동기 작업 큐 선택 기준](async-job-queue-selection.md)의 의사결정 프레임워크를 실제 프로젝트에 적용한 사례다. 원본은 [/raw/api-design/async-job-queue-selection-2026-08.md](/raw/api-design/async-job-queue-selection-2026-08.md)의 7장에 있다.

# 현재 시스템의 특성

* 작업 1건이 1~2분 걸린다(Gemini 호출).
* 활성 작업이 최대 10개로 적다.
* Gemini 동시 호출도 최대 4개로 적다 — 이 하위 병렬 호출은 `asyncio.gather()`나 스레드풀로 처리할 수 있는 범위이고, 별도의 영속 큐가 필요한 단위가 아니다.
* API와 worker가 분리돼 있다.
* 사용자가 `job_id`로 상태와 결과를 조회한다.
* idempotency가 중요하다 — 애플리케이션 사전 조회와 DB unique constraint(`Idempotency-Key`)를 이중으로 사용한다.
* worker 장애 후 재시도가 필요하다 — worker 장애 시 lease를 만료시키고 작업을 다시 `pending`으로 되돌리는 구조를 이미 구현했다.
* lease와 heartbeat를 이미 구현했다.
* 작업 등록과 admission control(활성 작업 수 제한)이 PostgreSQL 트랜잭션에 묶여 있다.

# 결정: PostgreSQL 큐 유지

## 선택 이유

1. 작업 속도의 병목은 큐가 아니라 Gemini 호출 자체다 — 큐에서 job을 가져오는 데 걸리는 수 밀리초는 1~2분짜리 작업의 전체 처리시간에 거의 영향을 주지 않는다.
2. 현재 작업 수가 매우 작다(활성 최대 10개).
3. 작업 상태와 결과를 어차피 PostgreSQL에 저장해야 한다.
4. idempotency와 활성 작업 제한을 이미 DB 트랜잭션으로 처리하고 있다.
5. Redis를 도입하면 PostgreSQL과 Redis를 둘 다 운영해야 한다.
6. SQS를 도입하면 PostgreSQL, outbox, publisher, SQS가 추가로 필요할 수 있다.
7. 현재 lease와 retry 구조가 이미 구현돼 있어 새 큐로 옮기면 이 구조를 다시 만들어야 한다.

이 판단은 [비동기 작업 큐 선택 기준](async-job-queue-selection.md) 3장("이유 4 — 긴 외부 API 작업에서는 큐 속도가 병목이 아니다")과 정확히 대응한다.

# 지금 개선할 부분

큐 기술을 바꾸기보다 다음 개선이 우선이다.

* **polling**: 1초 고정 polling → pending이 없으면 1, 2, 4, 8초로 backoff.
* **깨우기**: 새 작업 INSERT 시 `LISTEN/NOTIFY`로 worker를 즉시 깨움(단, DB row가 여전히 진실의 원천).
* **인덱스**: `ai_jobs` 인덱스를 pending 작업 claim 조건에 맞게 최소화.
* **정리**: 완료 작업은 24시간 후 batch cleanup.
* **모니터링**: pending count, oldest pending age, 평균 대기시간, retry rate, lease expiration count, DB CPU/WAL/dead tuples.

# 이전 시점 판단 기준

## SQS로 이전할 시점

다음 조건 중 여러 개가 실제로 발생하면 검토한다.

* AI worker가 별도 서비스와 별도 팀으로 분리된다.
* ECS나 Lambda worker를 queue depth에 따라 autoscale한다.
* 순간적으로 수만~수백만 작업이 들어온다.
* 큐 부하가 주 PostgreSQL 성능에 영향을 준다.
* 여러 서비스가 작업을 생산한다.
* AWS 계정이나 리전 간 메시징이 필요하다.
* queue 인프라를 PostgreSQL 장애 영역에서 분리해야 한다.

## Redis로 이전할 시점

다음 조건일 때 검토한다.

* 작업 시간이 초·분 단위가 아니라 수십 밀리초 단위로 짧아진다.
* 초당 수천 개 이상의 job을 처리한다.
* BullMQ, Sidekiq 같은 framework 기능이 필요하다.
* delayed job, repeatable job, rate limiting이 대량으로 필요하다.
* 주 DB의 queue UPDATE와 vacuum이 실제 병목이 된다.
* 전용 Redis를 안정적으로 운영할 수 있다.

# 결론

큐를 SQS나 Redis로 바꾸는 것은 지금 당장의 성능 최적화가 아니라, 향후 서비스 분리·대규모 burst·DB 부하 격리가 실제로 필요해졌을 때 수행하는 아키텍처 전환이다. 일반 선택 기준과 비용 비교는 [비동기 작업 큐 선택 기준](async-job-queue-selection.md)을 참고한다.
