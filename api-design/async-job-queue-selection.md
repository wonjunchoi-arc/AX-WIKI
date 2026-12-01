---
type: Guide
title: 비동기 작업 큐 선택 기준
description: 인메모리 큐, PostgreSQL 큐, Redis 기반 큐, AWS SQS 중 무엇을 쓸지 "가장 빠른 것"이 아니라 유실 허용 여부·트랜잭션 원자성·서비스 경계·작업 길이/빈도 순서로 결정하는 프레임워크.
tags:
- api-design
- async-job
- queue
- postgresql
- redis
- aws-sqs
timestamp: '2026-08-06T00:00:00+09:00'
---

# 개요

[API 설계 기초](api-design-basics.md)의 "오래 걸리는 작업: 비동기 Job 패턴"은 클라이언트가 Job을 어떻게 접수·조회하는지, 즉 **API 계약** 관점을 다룬다. 이 문서는 그 Job을 서버 내부에서 어떤 큐 기술로 적재·소비할지, 즉 **구현 선택** 관점을 다룬다.

큐 선택은 "무엇이 가장 빠른가"가 아니라 다음 순서로 결정하는 것이 안전하다.

1. 작업 유실을 허용할 수 있는가?
2. 작업 등록과 (보통 PostgreSQL인) 비즈니스 데이터 변경을 반드시 한 트랜잭션으로 묶어야 하는가?
3. 큐가 애플리케이션 내부 기능인가, 서비스 간 경계인가?
4. 작업이 길고 적은가, 짧고 많은가?
5. 트래픽 폭증을 큐가 흡수해야 하는가?
6. 별도 인프라를 운영할 인력이 있는가?
7. 중복 실행과 순서 변경을 애플리케이션이 감당할 수 있는가?

이 프레임워크를 실제 프로젝트(PDF AI 분석, Gemini 호출 1~2분, 동시 작업 소수)에 적용한 결과는 [비동기 작업 큐 선택 사례](async-job-queue-case-study.md)에 정리했다.

# 1. 한눈에 보는 선택 기준

| 조건 | 우선 선택 |
|---|---|
| 프로세스 종료 시 작업이 사라져도 됨 | 인메모리 큐 |
| 기존 PostgreSQL을 사용하고 DB 변경과 작업 등록을 함께 커밋해야 함 | PostgreSQL 큐 |
| 짧은 작업이 매우 많고 낮은 지연이 중요함 | Redis 기반 작업 큐 |
| AWS 서비스 사이를 분리하고 burst를 흡수해야 함 | AWS SQS |
| 결과 상태·검색·사용자별 제한이 복잡함 | PostgreSQL |
| 여러 독립 서비스가 같은 이벤트를 소비함 | Redis Streams, SQS 또는 Kafka 계열 |
| 별도 큐 인프라를 운영하고 싶지 않음 | PostgreSQL 또는 SQS |
| 정확한 순서가 필요함 | PostgreSQL 설계 또는 SQS FIFO |
| 단순 실시간 알림이며 유실을 허용함 | Redis Pub/Sub |
| 작업 유실이 허용되지 않음 | Redis Pub/Sub과 단순 인메모리 큐는 제외 |

# 2. 인메모리 큐

예: `queue = asyncio.Queue(maxsize=100)`

`asyncio.Queue`는 async/await 코드 내부의 producer-consumer 처리를 위한 큐이며, 여러 프로세스나 서버가 공유하는 영속 메시징 시스템이 아니다. Python 공식 문서도 이를 async 코드용이며 thread-safe하지 않은 구조로 설명한다.

## 언제 골라야 하는가

다음 조건이 모두 또는 대부분 맞을 때 선택한다.

* producer와 consumer가 같은 프로세스에 있다.
* 서버 재시작 시 작업이 사라져도 된다.
* 작업을 원본 데이터에서 다시 만들 수 있다.
* 외부 사용자가 `job_id`로 결과를 나중에 조회할 필요가 없다.
* 개발·테스트·임시 버퍼 용도다.
* 별도의 큐 서버를 두고 싶지 않다.

## 왜 선택하는가

가장 큰 이유는 **단순성과 낮은 지연**이다. `API 코드 → 메모리 Queue → 같은 프로세스의 consumer`로 이어지는 경로에는 네트워크 호출, 직렬화, DB 트랜잭션이 없다.

적합한 예시:

* WebSocket으로 전송할 메시지를 잠깐 모아 batching
* 애플리케이션 로그를 1초간 모았다가 한 번에 기록
* 동일 프로세스 안에서 이미지 여러 장을 병렬 리사이징
* 여러 개의 LLM/외부 API 호출을 `asyncio.gather()`로 묶어 실행하는 하위 작업
* 실패해도 다음 주기에 다시 생성되는 캐시 갱신 작업

## 단점

* **작업 유실**: 프로세스가 종료되면(배포, OOM) 큐도 함께 사라진다.
* **여러 인스턴스가 큐를 공유하지 못함**: API 서버를 여러 개 실행하면 각 서버가 독립된 큐를 갖는다. 부하 분산, 중복 방지, 작업 재분배를 별도로 구현해야 한다.
* **정상 배포가 어려움**: 배포 전 큐를 비우고 worker가 종료될 때까지 기다리는 drain 절차가 필요하다. 강제 종료되면 남은 작업은 사라진다.
* **상태 조회 기능이 없음**: `pending`/`running`/`done`/`failed`, 재시도 횟수, 결과 보존을 직접 메모리 구조로 구현해야 한다.

## 비용

직접 인프라 비용은 거의 $0(기존 애플리케이션의 RAM/CPU 사용)이지만, 숨은 비용이 크다: replica마다 메모리 중복 사용, 배포 시 drain 로직, 작업 유실로 인한 외부 API 중복 호출, 장애 복구·결과 조회 기능의 직접 구현.

## 선택 결론

> "서버가 지금 죽어도 큐에 있던 작업을 잃어도 괜찮은가?" 그렇다면 인메모리 큐로 충분하다. 처리 결과를 반드시 돌려줘야 하는 작업에는 적합하지 않다.

# 3. PostgreSQL 작업 큐

예:

```sql
SELECT id FROM ai_jobs
WHERE status = 'pending'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

PostgreSQL 공식 문서는 `SKIP LOCKED`가 일반 조회에는 적합하지 않지만, 여러 consumer가 접근하는 queue-like table에서 lock contention을 피하기 위해 사용할 수 있다고 명시한다.

## 언제 골라야 하는가

* PostgreSQL을 이미 사용하고 있다.
* 작업 생성이 기존 DB 데이터 변경과 연결돼 있다.
* 작업 상태와 결과를 SQL로 조회해야 한다.
* 초당 수천 개의 매우 짧은 작업보다, 상대적으로 긴 작업이 적당한 수로 들어온다.
* 새로운 Redis나 메시지 브로커를 운영하고 싶지 않다.
* 사용자별 동시 작업 수, 우선순위, idempotency 등을 관계형 제약조건으로 관리해야 한다.
* 애플리케이션과 worker가 동일한 데이터베이스를 신뢰한다.

## 왜 선택하는가

**이유 1 — DB 변경과 작업 생성을 원자적으로 묶을 수 있다.** 문서 등록과 Job 등록을 같은 트랜잭션(`BEGIN; INSERT INTO documents; INSERT INTO ai_jobs; COMMIT;`)으로 묶으면 결과는 "둘 다 저장" 또는 "둘 다 취소" 둘 중 하나다. Redis나 SQS를 따로 쓰면 "DB 저장 성공 → 큐 전송 실패" 또는 그 반대인 dual-write 문제가 생긴다. 이를 해결하려면 PostgreSQL에 outbox 테이블을 두고 별도 publisher가 Redis/SQS로 전달하는 transactional outbox 패턴이 필요하다 — 전용 큐를 도입하면서도 PostgreSQL 테이블이 하나 더 생기는 셈이다.

**이유 2 — 작업 상태와 결과를 같은 저장소에서 관리할 수 있다.** `id, tenant_id, status, attempt_count, input_ref, result_json, error_code, created_at, started_at, finished_at` 같은 컬럼으로 `WHERE tenant_id = ? AND status IN ('pending','running')` 같은 질의를 바로 할 수 있다. Redis나 SQS만으로는 이런 조회 기능이 불편해 보통 별도 DB가 다시 필요하다.

**이유 3 — 중복 방지가 강하다.** `Idempotency-Key`에 unique constraint를 걸면 애플리케이션 코드가 놓친 race condition도 DB가 차단한다.

**이유 4 — 긴 외부 API 작업에서는 큐 속도가 병목이 아니다.** 작업 하나가 1~2분 걸리는 환경에서는 큐에서 job을 가져오는 데 걸리는 수 밀리초가 전체 처리시간에 거의 영향을 주지 않는다.

적합한 예시: PDF·문서 AI 분석, 보고서 생성, 이메일 발송, 사용자 업로드 파일 변환, 주문 생성 후 후속 처리, 관리자 승인 이후 시작되는 작업, 진행 상태·결과를 보여주는 SaaS, 건수는 적지만 건당 비용이 큰 작업.

## 단점

* **polling 부하**: worker가 1초마다 조회하면 하루 86,400회, 30일 2,592,000회. 대부분이 빈 조회라면 불필요한 DB CPU·connection 사용이 발생한다. 개선: exponential backoff, `LISTEN/NOTIFY`로 worker를 깨우되 DB row는 진실의 원천으로 유지, 한 번에 여러 건 claim, pending이 없을 때 간격 증가.
* **UPDATE가 많은 테이블 특성**: `pending → running → pending → running → done`처럼 상태가 자주 바뀌면 dead tuple, WAL, vacuum 부하가 커진다. autovacuum, 인덱스 수, 보존 기간을 관리해야 한다.
* **주 데이터베이스와 장애 영역이 같다**: 큐 부하가 커지면 주문·사용자 데이터가 있는 주 DB까지 영향을 받을 수 있다.
* **큐 기능을 직접 구현해야 한다**: retry/backoff, lease/heartbeat, dead-letter 상태, timeout, poison job, priority, metrics, cleanup, graceful shutdown.

## 비용

기존 PostgreSQL이 있다면 별도 큐 서비스 고정비는 $0이지만, 실제 비용은 DB instance CPU/메모리, 스토리지, WAL·백업 증가, connection 수, 프로비저닝된 IOPS, Multi-AZ 복제로 반영된다. RDS for PostgreSQL은 인스턴스 시간·스토리지·IOPS·백업·데이터 전송 기준으로 과금되며, "큐 요청 1건당" 별도 과금 구조는 아니다. 활성 작업 수가 적고 보존 기간이 짧다면 큐 row 자체의 저장공간 비용은 작고, 당장의 주요 비용은 polling·상태 UPDATE·heartbeat UPDATE·인덱스/vacuum이다. 이미 여유 용량이 있는 RDS라면 Redis를 추가하는 것보다 PostgreSQL이 더 저렴하다. 반대로 큐 때문에 DB instance를 한 단계 키워야 한다면 전용 큐와 비용을 다시 비교해야 한다.

## 선택 결론

> "작업 등록과 비즈니스 데이터를 같은 DB 트랜잭션으로 묶고 싶은가?" 그렇다면 PostgreSQL이 가장 자연스럽다.

# 4. Redis 기반 작업 큐

"Redis 큐"는 세부적으로 나뉜다.

```text
Redis Pub/Sub       → 유실 허용 실시간 방송
Redis Streams       → 보존·재처리 가능한 이벤트 스트림
BullMQ / Sidekiq    → Redis 기반 background job framework
Celery + Redis      → Python task queue의 Redis broker
```

**Redis Pub/Sub**은 at-most-once다. subscriber가 연결되지 않았거나 처리 중 오류가 나면 메시지는 영구적으로 사라진다. Redis 공식 문서도 더 강한 전달 보장이 필요하면 Streams를 검토하라고 설명한다 — 따라서 durable background job에는 일반적으로 쓰지 않는다.

**Redis Streams 또는 작업 큐 프레임워크**는 consumer group, pending entries, acknowledgment, 재할당 기능을 제공한다. 처리되지 않은 메시지는 `XCLAIM`/`XAUTOCLAIM`으로 다른 consumer가 가져갈 수 있다. BullMQ 같은 framework도 lock을 갱신하지 못한 stalled job을 waiting 상태로 되돌려 재처리하는 기능을 제공한다.

## 언제 골라야 하는가

* 작업 한 건이 짧고 초당 작업 수가 많다.
* 매우 낮은 enqueue/dequeue 지연이 중요하다.
* delayed job, retry, rate limit 같은 기능을 framework로 사용하고 싶다.
* PostgreSQL 큐의 UPDATE·polling 부하를 분리해야 한다.
* 이미 Redis를 안정적으로 운영하고 있다.
* BullMQ, Sidekiq처럼 검증된 생태계를 사용한다.
* DB와 큐의 트랜잭션 원자성이 절대적이지 않거나 outbox를 도입할 수 있다.

## 왜 선택하는가

**이유 1 — 고빈도·짧은 작업에 적합하다.** 썸네일 생성(100ms), 알림 데이터 조립(20ms), 캐시 갱신(5ms), 웹훅 전송 준비(50ms)처럼 초당 수천 개씩 들어오는 작업에는 PostgreSQL row UPDATE·vacuum보다 Redis 작업 큐가 자연스럽다.

**이유 2 — 성숙한 작업 큐 framework를 쓸 수 있다.** BullMQ, Sidekiq는 보통 delayed job, retry/backoff, concurrency 설정, stalled job 복구, scheduled job, metrics/관리 UI, 우선순위, rate limiting을 제공해 직접 만든 PostgreSQL 큐보다 애플리케이션 코드가 줄어들 수 있다.

**이유 3 — PostgreSQL 부하를 격리할 수 있다.** 비즈니스 데이터는 PostgreSQL, background job은 Redis로 나누면 작업 폭증이 주 DB의 트랜잭션 처리에 직접 영향을 덜 준다.

적합한 예시: 초당 수천 개의 짧은 이미지 변환, 대량 이메일 준비, 웹훅 전달, 실시간 알림 fan-out, 짧은 cache warming, delayed/repeatable job이 많은 서비스, 이미 Sidekiq·BullMQ를 쓰는 애플리케이션.

## 단점

* **DB와 큐의 dual-write 문제**: "PostgreSQL COMMIT 성공, Redis enqueue 실패"(또는 반대)가 생길 수 있다. 중요한 작업이라면 PostgreSQL transaction(비즈니스 데이터 + outbox row) → outbox publisher → Redis enqueue 구조가 필요하다.
* **persistence 설정에 따라 작업을 잃을 수 있다**: Redis는 persistence 없음/RDB/AOF/RDB+AOF 모드를 제공한다. Redis 공식 문서는 RDB만 쓰면 장애 시 최근 몇 분의 데이터를 잃을 수 있다고 설명하며, PostgreSQL에 가까운 안전성이 필요하면 RDB+AOF를 함께 쓰라고 안내한다. Redis Streams도 기본 비동기 replication에서는 failover 시 일부 데이터가 누락될 수 있다.
* **캐시 Redis와 큐 Redis를 같이 쓰면 위험하다**: 캐시의 eviction 정책이 큐 데이터에도 적용되면 작업이 조용히 삭제될 수 있다. Sidekiq 문서는 작업용 Redis에 `noeviction`을 설정하고 cache Redis와 분리하라고 권장한다.
* **메모리 비용**: 작업 1개 직렬화 크기 5KB × 대기 작업 1,000,000개 = payload만 약 5GB. 내부 오버헤드·replication을 포함하면 더 많은 메모리가 필요하다.
* **별도 운영 대상 증가**: persistence, replica, failover, backup, memory saturation, eviction, hot key, network latency, version upgrade.

## 비용

자체 운영 Redis는 VM, 디스크, replica, backup, 모니터링, 운영 인력 비용이 필요하다. 개발 환경의 단일 Redis는 저렴하지만 production durability를 요구하면 replica·failover가 추가된다. AWS ElastiCache Serverless는 저장량을 GB-hour로, 요청 처리를 ECPU로 과금하며(Valkey 최소 100MB, Redis OSS Serverless 최소 1GB), Valkey는 월 $6부터 시작 가능하다고 안내되지만 실제 비용은 저장 데이터·ECPU·리전·네트워크 사용량에 따라 늘어난다. AZ 간 데이터 전송, 백업 저장, replica/Multi-AZ, ECPU 사용 증가가 추가 비용 요인이다.

## 선택 결론

> "작업이 짧고 매우 많으며, 낮은 지연과 검증된 job framework가 중요한가?" 그렇다면 Redis 기반 큐가 적합하다. 작업이 분 단위이고 동시 작업 수가 적은 환경에서는 Redis의 속도 이점이 거의 드러나지 않고, 오히려 PostgreSQL과 Redis를 동시에 운영하는 비용이 추가된다.

# 5. AWS SQS

## 언제 골라야 하는가

* AWS에서 여러 서비스가 작업을 생산하고 소비한다.
* producer와 consumer를 독립적으로 배포·확장해야 한다.
* 순간적으로 작업이 크게 몰린다.
* 큐 서버를 직접 운영하고 싶지 않다.
* ECS, Lambda, EKS worker와 연결한다.
* 큐를 애플리케이션 내부 기능이 아니라 서비스 간 계약으로 사용한다.
* 여러 AWS 계정 또는 서비스에서 메시지를 주고받는다.

## 왜 선택하는가

**이유 1 — 관리형 서비스다.** Redis처럼 서버 용량, replication, failover, patch를 직접 관리하지 않아도 되고, queue depth를 기준으로 worker(ECS 등)를 자동 확장하기에 적합하다.

**이유 2 — burst를 흡수하기 좋다.** 평소 분당 100건이던 트래픽이 특정 시점에 100만 건으로 몰려도 producer는 SQS에 적재하고, worker는 처리 가능한 속도로 소비할 수 있다.

**이유 3 — 서비스 경계를 명확하게 만든다.** 문서 업로드 서비스가 SQS에 job을 넣고 AI 추출 서비스가 이를 소비하면, 두 서비스가 같은 PostgreSQL 테이블 구조를 직접 공유하지 않아도 된다.

**이유 4 — worker 장애 시 자동 재전달 구조가 있다.** consumer가 메시지를 가져오면 visibility timeout 동안 다른 consumer에게 보이지 않고, 처리 후 삭제하지 못한 채 timeout이 지나면 메시지가 다시 나타나 다른 worker가 처리할 수 있다. 이는 lease/heartbeat를 SQS visibility timeout과 `ChangeMessageVisibility`로 일부 대체하는 효과를 낸다.

적합한 예시: 파일 업로드 후 여러 ECS worker의 변환, 여러 AWS 서비스로의 주문 이벤트 전달, Lambda 기반 비동기 처리, 대규모 이메일/알림 전송, burst가 큰 수집 시스템, 서비스별 독립 배포·autoscaling, AI worker를 별도 서비스로 분리하는 경우.

## 단점

* **at-least-once이므로 중복 처리될 수 있다**: SQS Standard는 메시지 사본을 여러 서버에 저장하며, 드물게 삭제된 사본이 다시 전달될 수 있다. AWS는 consumer를 멱등하게 설계하라고 명시한다 — `job_id`, `idempotency_key`, 조건부 결과 저장, 중복 외부 API 호출 방지는 SQS를 도입해도 여전히 필요하다.
* **Standard Queue는 순서를 보장하지 않는다**: 순서가 중요하면 FIFO queue나 애플리케이션 수준 sequence 검증이 필요하다. FIFO는 메시지 그룹별로 앞 메시지가 완료돼야 다음이 진행되므로, 잘못된 grouping은 처리량을 낮출 수 있다.
* **PostgreSQL 상태 저장소가 여전히 필요하다**: SQS에는 메시지만 있고, 사용자가 조회할 `job_id`/`status`/`progress`/`result`는 별도 저장해야 한다. 즉 SQS는 "worker에게 작업 전달"만 담당하고, "사용자 상태 조회·결과 저장"은 PostgreSQL이 맡는 구조가 된다.
* **outbox가 필요할 수 있다**: "DB INSERT 성공, SQS SendMessage 실패"를 방지하려면 PostgreSQL(ai_jobs + outbox) → outbox publisher → SQS 구조가 필요해, PostgreSQL 큐보다 구성요소가 늘어날 수 있다.
* **긴 작업은 visibility timeout 관리가 필요하다**: 처리 시간이 긴 작업은 worker가 visibility timeout을 주기적으로 연장해야 하며, 그렇지 않으면 처리 도중 메시지가 다시 나타나 다른 worker가 중복 실행할 수 있다.
* **외부 API·로컬 개발 복잡도 증가**: IAM 권한, AWS SDK, 로컬 SQS emulator, DLQ, CloudWatch, visibility timeout, queue policy, KMS, outbox publisher를 관리해야 한다.

## 비용

AWS SQS는 최소 요금이 없고 매월 첫 100만 요청이 무료다. `SendMessage`, `ReceiveMessage`, `DeleteMessage`, visibility 변경 등 모든 API 동작이 요청으로 계산되며, 메시지는 batch로 최대 10개까지, payload는 64KB 단위로 요청 수가 계산된다. AWS 공식 가격 예시는 Standard 약 $0.40/100만 요청, FIFO 약 $0.50/100만 요청이며 대규모 사용량에는 단계별 할인이 적용될 수 있다(실제 청구액은 AWS Pricing Calculator로 확인).

작업 한 건의 최소 요청은 `SendMessage + ReceiveMessage + DeleteMessage` 3건이며, 긴 작업에서 visibility를 두 번 연장하면 5건/job이 된다. 월 10,000건이면 3~5만 요청으로 무료 범위 안에 들어 큐 요청 비용이 사실상 $0일 수 있고, 월 100만 건이면(연장 포함 약 500만 요청) 무료 100만 건을 제외한 나머지에 Standard 기준 약 $0.80~$1.60이 든다. 즉 SQS 자체 요청 비용은 비교적 매우 낮지만, KMS 요청, S3 payload 저장, worker ECS/EC2/Lambda, cross-region 데이터 전송, CloudWatch 로그, NAT Gateway, PostgreSQL·outbox publisher는 별도 비용이다. 큰 payload(PDF 등)는 SQS에 직접 넣지 말고 S3 경로만 메시지에 담아야 한다(`{"job_id": "abc", "input_ref": "s3://bucket/file.pdf"}`).

## 선택 결론

> "이 작업 큐가 하나의 애플리케이션 내부 기능인가, 독립 서비스 사이의 경계인가?" 독립 서비스 사이의 경계이고 AWS에서 운영한다면 SQS가 적합하다.

# 6. 비용과 복잡도 최종 비교

| 항목 | 인메모리 | PostgreSQL | Redis | SQS |
|---|---|---|---|---|
| 직접 큐 비용 | 없음 | 기존 DB면 없음 | Redis/Valkey 비용 | 요청량 기반, 매우 낮음 |
| 최소 인프라 | 앱 프로세스 | PostgreSQL | Redis 서버 | AWS 서비스 |
| 작업 영속성 | 없음 | 높음 | 설정에 따라 다름 | 높음 |
| 프로세스 장애 복구 | 불가 | lease 직접 구현 | framework 지원 가능 | visibility timeout |
| 다중 worker | 제한적 | 가능 | 가능 | 가능 |
| DB와 원자적 등록 | 불가 | 가장 쉬움 | outbox 필요 | outbox 필요 |
| 초고빈도 짧은 작업 | 부적합 | 한계 가능 | 적합 | 적합 |
| 긴 AI 작업 | 유실 위험 | 적합 | 가능하지만 과할 수 있음 | 서비스 분리 시 적합 |
| 상태·결과 조회 | 직접 구현 | 가장 쉬움 | 별도 DB가 보통 필요 | 별도 DB 필요 |
| 운영 난이도 | 처음엔 낮음 | 중간 | 중간~높음 | 낮음~중간 |
| vendor 종속 | 없음 | 낮음 | 낮음~중간 | AWS 종속 |
| 대표 숨은 비용 | 작업 유실 | DB 부하 | 메모리·HA·persistence | outbox·IAM·CloudWatch |

# 최종 의사결정 규칙

```text
작업 유실 허용
└─ 예 → 인메모리 큐

작업 유실 불가
└─ DB 데이터 변경과 작업 등록을 원자적으로 묶어야 함
   └─ 예 → PostgreSQL 큐

독립 서비스 간 작업 전달이고 AWS 사용
└─ 예 → SQS

짧은 작업이 매우 많고 저지연이 핵심
└─ 예 → Redis 기반 작업 큐

어느 조건도 명확하지 않음
└─ 이미 PostgreSQL이 있다면 PostgreSQL로 시작
```

큐를 SQS나 Redis로 바꾸는 것은 대개 지금 당장의 성능 최적화가 아니라, 서비스 분리·대규모 burst·DB 부하 격리가 실제로 필요해졌을 때 수행하는 아키텍처 전환이다. 구체적으로 어떤 조건이 그 전환을 정당화하는지는 [비동기 작업 큐 선택 사례](async-job-queue-case-study.md)의 "SQS로 이전할 시점"·"Redis로 이전할 시점"을 참고한다.
