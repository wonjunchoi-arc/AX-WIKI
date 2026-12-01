# 비동기 작업 큐 선택 기준 최종 정리

**2026년 8월 6일 기준**으로 정리하면, 큐 선택은 “무엇이 가장 빠른가”가 아니라 다음 순서로 결정하는 것이 가장 안전합니다.

1. 작업 유실을 허용할 수 있는가?
2. 작업 등록과 PostgreSQL 데이터 변경을 반드시 한 트랜잭션으로 묶어야 하는가?
3. 큐가 애플리케이션 내부 기능인가, 서비스 간 경계인가?
4. 작업이 길고 적은가, 짧고 많은가?
5. 트래픽 폭증을 큐가 흡수해야 하는가?
6. 별도 인프라를 운영할 인력이 있는가?
7. 중복 실행과 순서 변경을 애플리케이션이 감당할 수 있는가?

---

## 1. 한눈에 보는 선택 기준

| 조건                                          | 우선 선택                          |
| ------------------------------------------- | ------------------------------ |
| 프로세스 종료 시 작업이 사라져도 됨                        | 인메모리 큐                         |
| 기존 PostgreSQL을 사용하고 DB 변경과 작업 등록을 함께 커밋해야 함 | PostgreSQL 큐                   |
| 짧은 작업이 매우 많고 낮은 지연이 중요함                     | Redis 기반 작업 큐                  |
| AWS 서비스 사이를 분리하고 burst를 흡수해야 함              | AWS SQS                        |
| 결과 상태·검색·사용자별 제한이 복잡함                       | PostgreSQL                     |
| 여러 독립 서비스가 같은 이벤트를 소비함                      | Redis Streams, SQS 또는 Kafka 계열 |
| 별도 큐 인프라를 운영하고 싶지 않음                        | PostgreSQL 또는 SQS              |
| 정확한 순서가 필요함                                 | PostgreSQL 설계 또는 SQS FIFO      |
| 단순 실시간 알림이며 유실을 허용함                         | Redis Pub/Sub                  |
| 작업 유실이 허용되지 않음                              | Redis Pub/Sub과 단순 인메모리 큐는 제외   |

---

# 2. 인메모리 큐

예:

```python
queue = asyncio.Queue(maxsize=100)
```

## 언제 골라야 하는가

다음 조건이 모두 또는 대부분 맞을 때 선택합니다.

* producer와 consumer가 같은 프로세스에 있다.
* 서버 재시작 시 작업이 사라져도 된다.
* 작업을 원본 데이터에서 다시 만들 수 있다.
* 외부 사용자가 `job_id`로 결과를 나중에 조회할 필요가 없다.
* 개발·테스트·임시 버퍼 용도다.
* 별도의 큐 서버를 두고 싶지 않다.

`asyncio.Queue`는 async/await 코드 내부의 producer-consumer 처리를 위한 큐이며, 여러 프로세스나 서버가 공유하는 영속 메시징 시스템은 아닙니다. Python 문서도 `asyncio.Queue`를 async 코드용이며 thread-safe하지 않은 구조로 설명합니다. ([Python documentation][1])

## 왜 선택하는가

가장 큰 이유는 **단순성과 낮은 지연**입니다.

```text
API 코드
  └─ 메모리 Queue
       └─ 같은 프로세스의 consumer
```

네트워크 호출, 직렬화, DB 트랜잭션이 없으므로 처리 경로가 짧습니다.

### 적합한 예시

* WebSocket으로 전송할 메시지를 잠깐 모아 batching
* 애플리케이션 로그를 1초간 모았다가 한 번에 기록
* 동일 프로세스 안에서 이미지 10장을 병렬 리사이징
* Gemini 4회 호출을 `asyncio.gather()`로 묶어 실행
* 실패해도 다음 주기에 다시 생성되는 캐시 갱신 작업

특히 현재 프로젝트의 Gemini 4회 동시 호출은 “외부 영속 큐”보다 worker 내부의 `asyncio.gather()`나 스레드풀로 관리할 수 있는 하위 작업입니다.

## 단점

### 작업 유실

프로세스가 종료되면 큐도 사라집니다.

```text
작업 접수
→ 메모리 큐 저장
→ 배포 또는 OOM
→ 작업과 상태 모두 유실
```

### 여러 인스턴스가 큐를 공유하지 못함

API 서버를 3개 실행하면 각 서버가 독립된 큐를 갖게 됩니다.

```text
API A → Queue A
API B → Queue B
API C → Queue C
```

부하 분산, 중복 방지, 작업 재분배를 별도로 구현해야 합니다.

### 정상 배포가 어려움

배포 전에 큐를 비우고 worker가 종료될 때까지 기다리는 drain 절차가 필요합니다. 강제 종료되면 남은 작업은 사라집니다.

### 상태 조회 기능이 없음

`pending`, `running`, `done`, `failed`, 재시도 횟수, 결과 보존 등을 직접 메모리 구조로 구현해야 합니다.

## 비용

### 직접 인프라 비용

```text
추가 서비스 비용: 약 $0
```

기존 애플리케이션의 RAM과 CPU를 사용하기 때문입니다.

### 숨은 비용

* 서버 replica마다 메모리가 중복 사용됨
* 배포 시 drain 로직 필요
* 작업 유실로 외부 API가 중복 호출될 수 있음
* 장애 복구와 결과 조회 기능을 직접 구현해야 함

따라서 **청구서 비용은 가장 낮지만 작업의 중요도가 높아질수록 장애 비용이 커집니다.**

## 선택 결론

> “서버가 지금 죽어도 큐에 있던 작업을 잃어도 괜찮은가?”

**그렇다면 인메모리 큐를 사용해도 됩니다.**
현재 PDF 추출 작업처럼 처리 결과를 반드시 돌려줘야 하는 작업에는 적합하지 않습니다.

---

# 3. PostgreSQL 작업 큐

예:

```sql
SELECT id
FROM ai_jobs
WHERE status = 'pending'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

## 언제 골라야 하는가

다음 조건에서 가장 적합합니다.

* PostgreSQL을 이미 사용하고 있다.
* 작업 생성이 기존 DB 데이터 변경과 연결돼 있다.
* 작업 상태와 결과를 SQL로 조회해야 한다.
* 초당 수천 개의 매우 짧은 작업보다, 상대적으로 긴 작업이 적당한 수로 들어온다.
* 새로운 Redis나 메시지 브로커를 운영하고 싶지 않다.
* 사용자별 동시 작업 수, 우선순위, idempotency 등을 관계형 제약조건으로 관리해야 한다.
* 애플리케이션과 worker가 동일한 데이터베이스를 신뢰한다.

PostgreSQL 공식 문서도 `SKIP LOCKED`가 일반 조회에는 적합하지 않지만, 여러 consumer가 접근하는 queue-like table에서 lock contention을 피하기 위해 사용할 수 있다고 명시합니다. ([PostgreSQL][2])

## 왜 선택하는가

### 이유 1. DB 변경과 작업 생성을 원자적으로 묶을 수 있다

예를 들어 문서 등록 후 AI 분석을 실행한다고 가정합니다.

```sql
BEGIN;

INSERT INTO documents (...);
INSERT INTO ai_jobs (...);

COMMIT;
```

결과는 둘 중 하나입니다.

```text
문서와 작업이 모두 저장됨
문서와 작업이 모두 취소됨
```

Redis나 SQS를 따로 사용하면 다음 dual-write 문제가 발생합니다.

```text
DB 저장 성공 → 큐 전송 실패
DB 저장 실패 → 큐 전송 성공
```

이를 해결하려면 PostgreSQL에 outbox 테이블을 두고, 별도 publisher가 Redis나 SQS에 전달하는 transactional outbox 패턴이 필요합니다. 즉 전용 큐를 도입하면서도 PostgreSQL 테이블이 하나 더 생길 수 있습니다.

### 이유 2. 작업 상태와 결과를 같은 저장소에서 관리할 수 있다

```text
id
tenant_id
status
attempt_count
input_ref
result_json
error_code
created_at
started_at
finished_at
```

다음과 같은 질의를 바로 할 수 있습니다.

```sql
SELECT *
FROM ai_jobs
WHERE tenant_id = ?
  AND status IN ('pending', 'running')
ORDER BY created_at;
```

Redis나 SQS만으로 이런 조회 기능을 만들기는 불편하므로 일반적으로 별도의 DB가 다시 필요합니다.

### 이유 3. 중복 방지가 강하다

`Idempotency-Key`에 unique constraint를 걸면 애플리케이션 코드가 놓친 race condition도 DB가 차단합니다.

현재 프로젝트 역시 애플리케이션 사전 조회와 DB unique constraint를 이중으로 사용하고 있습니다.

### 이유 4. 긴 외부 API 작업에서는 큐 속도가 병목이 아니다

현재 작업은 Gemini 호출에 1~2분이 걸리고, 동시 Gemini 호출도 최대 4개입니다. 이 경우 큐에서 job을 가져오는 데 걸리는 수 밀리초는 전체 처리시간에 거의 영향을 주지 않습니다.

## 적합한 예시

* PDF·문서 AI 분석
* 보고서 생성
* 이메일 발송
* 사용자 업로드 파일 변환
* 주문 생성 후 후속 처리
* 관리자 승인 이후 시작되는 작업
* 사용자에게 진행 상태와 결과를 보여주는 SaaS
* 작업 수는 많지 않지만 한 건의 비용이 큰 작업

## 단점

### polling 부하

worker가 1초마다 조회한다면 worker 하나당 다음과 같습니다.

```text
하루: 86,400회
30일: 2,592,000회
```

대부분이 빈 조회라면 불필요한 DB CPU와 connection 사용이 발생할 수 있습니다.

개선 방법:

* polling 간격에 exponential backoff 적용
* PostgreSQL `LISTEN/NOTIFY`로 worker를 깨우되 DB row를 진실의 원천으로 유지
* 한 번에 여러 건 claim
* pending job이 없을 때 polling 간격 증가

### UPDATE가 많은 테이블 특성

작업 하나가 다음 상태를 거칠 수 있습니다.

```text
pending → running → pending → running → done
```

빈번한 UPDATE와 DELETE는 dead tuple, WAL, vacuum 부하를 발생시킵니다. 따라서 큐 테이블의 autovacuum, 인덱스 수, 보존 기간을 관리해야 합니다.

### 주 데이터베이스와 장애 영역이 같다

큐 부하가 커지면 주문·사용자·서비스 데이터가 있는 주 DB까지 영향을 받을 수 있습니다.

```text
큐 폭증
→ ai_jobs UPDATE 증가
→ DB CPU / I/O 증가
→ 일반 API 쿼리도 느려짐
```

### 큐 기능을 직접 구현해야 한다

다음을 직접 관리해야 합니다.

* retry와 backoff
* lease와 heartbeat
* dead-letter 상태
* timeout
* poison job
* priority
* metrics
* cleanup
* graceful shutdown

현재 프로젝트에는 이미 이 기능의 상당 부분이 구현돼 있습니다. worker 장애 시 lease를 만료시키고 작업을 다시 `pending`으로 돌리는 구조입니다.

## 비용

### 기존 PostgreSQL이 있는 경우

```text
별도 큐 서비스 고정비: $0
```

다만 실제 비용은 다음 리소스로 반영됩니다.

* DB instance CPU와 메모리
* 스토리지
* WAL 및 백업 증가
* connection 수
* 프로비저닝된 IOPS
* Multi-AZ 복제 비용

RDS for PostgreSQL은 인스턴스 시간, 스토리지, 프로비저닝된 IOPS, 백업, 데이터 전송 등을 기준으로 비용이 결정됩니다. 별도로 “큐 요청 1건당” 과금되는 구조는 아닙니다. ([Amazon Web Services, Inc.][3])

### 현재 프로젝트의 예상 비용 성격

현재는 활성 작업 최대 10개, 결과 보존 24시간이므로 큐 row 자체의 저장공간은 매우 작을 가능성이 높습니다.

따라서 당장의 주요 비용은 스토리지가 아니라:

```text
1초 polling
상태 UPDATE
heartbeat UPDATE
인덱스 및 vacuum
```

입니다.

별도 Redis를 추가하는 것보다 기존 RDS의 여유 용량 안에서 처리된다면 PostgreSQL이 더 저렴합니다. 반대로 큐 때문에 DB instance를 한 단계 키워야 한다면 전용 큐와 비용을 다시 비교해야 합니다.

## 선택 결론

> “작업 등록과 비즈니스 데이터를 같은 DB 트랜잭션으로 묶고 싶은가?”

**그렇다면 PostgreSQL이 가장 자연스럽습니다.**

현재 프로젝트에는 가장 적합한 선택입니다.

---

# 4. Redis 기반 작업 큐

먼저 “Redis 큐”를 구분해야 합니다.

```text
Redis Pub/Sub       → 유실 허용 실시간 방송
Redis Streams       → 보존·재처리 가능한 이벤트 스트림
BullMQ / Sidekiq    → Redis 기반 background job framework
Celery + Redis      → Python task queue의 Redis broker
```

## 중요한 구분

### Redis Pub/Sub

Redis Pub/Sub은 at-most-once입니다. subscriber가 연결되지 않았거나 처리 중 오류가 발생하면 메시지는 영구적으로 사라집니다. Redis 공식 문서도 더 강한 전달 보장이 필요하면 Streams를 검토하라고 설명합니다. ([Redis][4])

따라서 durable background job에는 일반적으로 사용하지 않습니다.

### Redis Streams 또는 작업 큐 프레임워크

Redis Streams는 consumer group, pending entries, acknowledgment, 재할당 기능을 제공합니다. 처리되지 않은 메시지를 `XCLAIM` 또는 `XAUTOCLAIM`으로 다른 consumer가 가져갈 수 있습니다. ([Redis][5])

BullMQ 같은 framework도 lock을 갱신하지 못한 stalled job을 다시 waiting 상태로 옮겨 재처리하는 기능을 제공합니다. ([BullMQ API Documentation][6])

## 언제 골라야 하는가

* 작업 한 건이 짧고 초당 작업 수가 많다.
* 매우 낮은 enqueue/dequeue 지연이 중요하다.
* delayed job, retry, rate limit 같은 기능을 framework로 사용하고 싶다.
* PostgreSQL 큐의 UPDATE와 polling 부하를 분리해야 한다.
* 이미 Redis를 안정적으로 운영하고 있다.
* Node.js의 BullMQ, Ruby의 Sidekiq처럼 검증된 생태계를 사용한다.
* DB와 큐의 트랜잭션 원자성이 절대적이지 않거나 outbox를 도입할 수 있다.

## 왜 선택하는가

### 이유 1. 고빈도·짧은 작업에 적합하다

작업이 1~2분 걸리는 AI 작업이 아니라 다음과 같은 경우입니다.

```text
썸네일 생성: 100ms
알림 데이터 조립: 20ms
캐시 갱신: 5ms
웹훅 전송 준비: 50ms
```

이런 작업이 초당 수천 개씩 들어오면 PostgreSQL row UPDATE와 vacuum보다 Redis 작업 큐가 더 자연스럽습니다.

### 이유 2. 성숙한 작업 큐 framework를 사용할 수 있다

BullMQ, Sidekiq 같은 framework는 보통 다음을 제공합니다.

* delayed job
* retry와 backoff
* concurrency 설정
* stalled job 복구
* scheduled job
* metrics 또는 관리 UI
* 작업 우선순위
* rate limiting

직접 만든 PostgreSQL 큐보다 애플리케이션 코드가 줄어들 수 있습니다.

### 이유 3. PostgreSQL 부하를 격리할 수 있다

```text
비즈니스 데이터 → PostgreSQL
background jobs → Redis
```

작업 폭증이 발생해도 주 DB의 transaction 처리에 직접적인 영향을 덜 줍니다.

## 적합한 예시

* 초당 수천 개의 짧은 이미지 변환
* 대량 이메일 준비
* 웹훅 전달
* 실시간 알림 fan-out
* 짧은 cache warming 작업
* delayed/repeatable job이 많은 서비스
* Sidekiq 또는 BullMQ를 이미 사용하는 애플리케이션

## 단점

### DB와 큐의 dual-write 문제

```text
PostgreSQL COMMIT 성공
Redis enqueue 실패
```

또는 그 반대가 생길 수 있습니다.

중요한 작업이라면 다음 구조가 필요합니다.

```text
PostgreSQL transaction
  ├─ 비즈니스 데이터
  └─ outbox row

outbox publisher
  └─ Redis enqueue
```

### persistence 설정에 따라 작업을 잃을 수 있다

Redis는 다음 persistence 모드를 제공합니다.

* persistence 없음
* RDB snapshot
* AOF
* RDB + AOF

Redis 공식 문서는 RDB만 사용하면 장애 시 최근 몇 분의 데이터를 잃을 수 있다고 설명하고, PostgreSQL에 가까운 수준의 데이터 안전성이 필요하다면 RDB와 AOF를 함께 사용하는 일반 지침을 제시합니다. ([Redis][7])

Redis Streams 역시 기본 비동기 replication에서는 failover 시 일부 데이터가 누락될 가능성이 있으며, 중요한 메시지라면 강한 AOF 설정과 replication 전략을 검토해야 합니다. ([Redis][8])

### 캐시 Redis와 큐 Redis를 같이 쓰면 위험하다

캐시의 eviction 정책이 큐 데이터에도 적용되면 작업이 조용히 삭제될 수 있습니다.

Sidekiq 유지보수 문서는 작업용 Redis에 `noeviction`을 설정하고, 가능하면 cache Redis와 작업 Redis를 분리하라고 권장합니다. ([GitHub][9])

### 메모리 비용

작업이 쌓이면 전체 backlog가 메모리를 사용합니다.

```text
작업 1개 직렬화 크기 5KB
대기 작업 1,000,000개
→ 순수 payload만 약 5GB
```

실제 Redis 내부 오버헤드와 replication까지 포함하면 더 많은 메모리가 필요합니다.

### 별도 운영 대상 증가

* persistence
* replica
* failover
* backup
* memory saturation
* eviction
* hot key
* network latency
* version upgrade

를 관리해야 합니다.

## 비용

### 자체 운영 Redis

필요한 비용:

```text
Redis VM
+ 디스크
+ replica
+ backup
+ 모니터링
+ 운영 인력
```

개발 환경의 단일 Redis는 저렴하지만, production durability를 요구하면 replica와 failover를 추가해야 합니다.

### AWS ElastiCache Serverless

AWS의 ElastiCache Serverless는 데이터 저장량을 GB-hour로, 요청 처리를 ECPU로 과금합니다. Valkey는 최소 데이터 측정량이 100MB이며, Redis OSS Serverless는 최소 1GB로 측정됩니다. ([Amazon Web Services, Inc.][10])

AWS는 ElastiCache Serverless for Valkey가 약 **월 $6부터 시작 가능**하다고 안내합니다. 실제 production 비용은 저장 데이터, ECPU, 리전, 네트워크 사용량에 따라 증가합니다. ([Amazon Web Services, Inc.][11])

추가 비용 가능성:

* 서로 다른 AZ 간 데이터 전송
* 백업 저장
* replica 또는 Multi-AZ
* 저장 데이터 증가
* ECPU 사용 증가

ElastiCache는 같은 리전의 서로 다른 AZ에서 EC2와 통신할 경우 리전 내 데이터 전송 요금이 발생할 수 있습니다. ([Amazon Web Services, Inc.][10])

## 선택 결론

> “작업이 짧고 매우 많으며, 낮은 지연과 검증된 job framework가 중요한가?”

그렇다면 Redis 기반 큐가 적합합니다.

다만 현재 프로젝트처럼 작업이 1~2분이고 동시 작업이 4개인 환경에서는 Redis의 속도 이점이 거의 드러나지 않습니다. 오히려 PostgreSQL과 Redis를 동시에 운영해야 하는 비용이 추가됩니다.

---

# 5. AWS SQS

## 언제 골라야 하는가

* AWS에서 여러 서비스가 작업을 생산하고 소비한다.
* producer와 consumer를 독립적으로 배포·확장해야 한다.
* 순간적으로 작업이 크게 몰린다.
* 큐 서버를 직접 운영하고 싶지 않다.
* ECS, Lambda, EKS worker와 연결한다.
* 큐를 애플리케이션 내부 기능이 아니라 서비스 간 계약으로 사용한다.
* PostgreSQL과 worker의 장애 영역을 분리해야 한다.
* 여러 AWS 계정 또는 서비스에서 메시지를 주고받는다.

## 왜 선택하는가

### 이유 1. 관리형 서비스다

Redis처럼 서버 용량, replication, failover, patch를 직접 관리하지 않아도 됩니다.

```text
API → SQS → ECS worker
             ├─ worker 1
             ├─ worker 2
             └─ worker N
```

queue depth를 기준으로 worker를 자동 확장하기에 적합합니다.

### 이유 2. burst를 흡수하기 좋다

예를 들어 평소에는 분당 100건이지만 특정 시점에 100만 건이 들어와도 producer는 SQS에 적재하고, worker는 처리 가능한 속도로 소비할 수 있습니다.

### 이유 3. 서비스 경계를 명확하게 만든다

```text
문서 업로드 서비스
   └─ SQS extract-job

AI 추출 서비스
   └─ consume extract-job
```

두 서비스가 같은 PostgreSQL 테이블 구조를 직접 공유하지 않아도 됩니다.

### 이유 4. worker 장애 시 자동 재전달 구조가 있다

consumer가 메시지를 가져오면 visibility timeout 동안 다른 consumer에게 보이지 않습니다. 처리 후 삭제하지 못하고 timeout이 지나면 메시지가 다시 나타나 다른 worker가 처리할 수 있습니다. ([AWS Documentation][12])

현재 프로젝트의 lease와 heartbeat를 SQS visibility timeout과 `ChangeMessageVisibility`로 일부 대체할 수 있습니다.

## 적합한 예시

* 파일 업로드 후 여러 ECS worker가 변환
* 주문 이벤트를 여러 AWS 서비스에 전달
* Lambda 기반 비동기 처리
* 대규모 이메일 또는 알림 전송
* 트래픽 burst가 큰 수집 시스템
* 서비스별 독립 배포와 autoscaling
* SaaS 규모가 커져 AI worker를 별도 서비스로 분리하는 경우

## 단점

### at-least-once이므로 중복 처리될 수 있다

SQS Standard는 메시지 사본을 여러 서버에 저장하며, 드물게 삭제된 메시지 사본이 다시 전달될 수 있습니다. AWS는 consumer를 멱등하게 설계하라고 명시합니다. ([AWS Documentation][13])

따라서 여전히 필요합니다.

```text
job_id
idempotency_key
조건부 결과 저장
중복 외부 API 호출 방지
```

SQS를 도입한다고 중복 방지 로직이 사라지는 것은 아닙니다.

### Standard Queue는 순서를 보장하지 않는다

작업 순서가 중요하면 FIFO queue나 애플리케이션 수준의 sequence 검증이 필요합니다.

FIFO는 순서를 제공하지만 메시지 그룹별로 앞 메시지가 완료되어야 다음 메시지가 진행됩니다. 잘못된 grouping은 처리량을 낮출 수 있습니다. ([AWS Documentation][12])

### PostgreSQL 상태 저장소가 여전히 필요하다

SQS에는 메시지가 있지만 사용자가 다음과 같이 조회할 작업 상태는 별도 저장해야 합니다.

```json
{
  "job_id": "...",
  "status": "running",
  "progress": 75,
  "result": null
}
```

따라서 실제 구조는 보통 다음과 같습니다.

```text
PostgreSQL ai_jobs
       │
       ├─ 사용자 상태 조회
       └─ 작업 결과 저장

SQS
       └─ worker에게 작업 전달
```

### outbox가 필요할 수 있다

```text
DB INSERT 성공
SQS SendMessage 실패
```

를 방지하려면:

```text
PostgreSQL
  ├─ ai_jobs
  └─ outbox

outbox publisher
  └─ SQS
```

구조를 사용해야 합니다.

즉 PostgreSQL 큐보다 구성요소가 늘어날 수 있습니다.

### 긴 작업은 visibility timeout 관리가 필요하다

현재 작업이 보통 1~2분이어도 일부 PDF가 10분 이상 걸릴 수 있다면 worker가 visibility timeout을 주기적으로 연장해야 합니다. 그렇지 않으면 작업 도중 메시지가 다시 나타나 다른 worker가 중복 실행할 수 있습니다.

### 외부 API와 로컬 개발 복잡도가 증가한다

* IAM 권한
* AWS SDK
* 로컬 SQS emulator
* DLQ
* CloudWatch
* visibility timeout
* queue policy
* KMS
* outbox publisher

등을 관리해야 합니다.

## 비용

AWS SQS는 최소 요금이 없고, 매월 첫 100만 요청을 무료로 제공합니다. 모든 `SendMessage`, `ReceiveMessage`, `DeleteMessage`, visibility 변경 등의 API 동작이 요청으로 계산됩니다. 메시지는 batch로 최대 10개까지 처리할 수 있으며, payload는 64KB 단위로 요청 수가 계산됩니다. ([Amazon Web Services, Inc.][14])

AWS의 공식 가격 예시에서 기본 요금은 다음과 같이 제시됩니다.

```text
Standard: 약 $0.40 / 100만 요청
FIFO:     약 $0.50 / 100만 요청
```

대규모 사용량에는 단계별 할인이 적용될 수 있으며, 실제 서울 리전 청구액은 AWS Pricing Calculator에서 최종 확인해야 합니다. ([Amazon Web Services, Inc.][15])

### 작업 한 건의 최소 요청

일반적인 작업은 최소 다음 세 요청을 사용합니다.

```text
SendMessage
ReceiveMessage
DeleteMessage
```

따라서 작업 하나당 최소 3 requests입니다.

긴 작업에서 visibility를 두 번 연장하면:

```text
Send
Receive
ChangeVisibility
ChangeVisibility
Delete

총 5 requests/job
```

### 월 10,000건

```text
3~5 requests × 10,000 jobs
= 30,000~50,000 requests
```

월 100만 무료 범위 안이므로 queue 요청 비용은 사실상 $0일 수 있습니다.

### 월 1,000,000건

```text
최소: 3,000,000 requests
연장 포함: 약 5,000,000 requests
```

무료 100만 건을 제외하면 Standard 기준 대략:

```text
2,000,000 × $0.40 / 1,000,000 = $0.80
4,000,000 × $0.40 / 1,000,000 = $1.60
```

즉 SQS 자체 요청 비용은 비교적 매우 낮습니다.

그러나 다음 비용은 별도입니다.

* KMS 요청
* S3 payload 저장
* worker ECS/EC2/Lambda
* cross-region 데이터 전송
* CloudWatch 로그
* NAT Gateway를 통한 접근
* PostgreSQL 및 outbox publisher

특히 PDF 자체를 SQS에 넣기보다는 S3 경로만 메시지에 넣어야 합니다.

```json
{
  "job_id": "abc",
  "input_ref": "s3://bucket/file.pdf"
}
```

## 선택 결론

> “이 작업 큐가 하나의 애플리케이션 내부 기능인가, 독립 서비스 사이의 경계인가?”

독립 서비스 사이의 경계이고 AWS에서 운영한다면 SQS가 적합합니다.

---

# 6. 비용과 복잡도 최종 비교

| 항목          | 인메모리   | PostgreSQL  | Redis              | SQS                   |
| ----------- | ------ | ----------- | ------------------ | --------------------- |
| 직접 큐 비용     | 없음     | 기존 DB면 없음   | Redis/Valkey 비용    | 요청량 기반, 매우 낮음         |
| 최소 인프라      | 앱 프로세스 | PostgreSQL  | Redis 서버           | AWS 서비스               |
| 작업 영속성      | 없음     | 높음          | 설정에 따라 다름          | 높음                    |
| 프로세스 장애 복구  | 불가     | lease 직접 구현 | framework 지원 가능    | visibility timeout    |
| 다중 worker   | 제한적    | 가능          | 가능                 | 가능                    |
| DB와 원자적 등록  | 불가     | 가장 쉬움       | outbox 필요          | outbox 필요             |
| 초고빈도 짧은 작업  | 부적합    | 한계 가능       | 적합                 | 적합                    |
| 긴 AI 작업     | 유실 위험  | 적합          | 가능하지만 과할 수 있음      | 서비스 분리 시 적합           |
| 상태·결과 조회    | 직접 구현  | 가장 쉬움       | 별도 DB가 보통 필요       | 별도 DB 필요              |
| 운영 난이도      | 처음엔 낮음 | 중간          | 중간~높음              | 낮음~중간                 |
| vendor 종속   | 없음     | 낮음          | 낮음~중간              | AWS 종속                |
| 대표 숨은 비용    | 작업 유실  | DB 부하       | 메모리·HA·persistence | outbox·IAM·CloudWatch |
| 현재 프로젝트 적합도 | 낮음     | 매우 높음       | 낮음~중간              | 향후 확장 시 높음            |

---

# 7. 현재 프로젝트에 대한 최종 결정

현재 시스템은 다음 특성을 가집니다.

* 작업 1건이 1~2분
* 활성 작업 최대 10개
* Gemini 동시 호출 최대 4개
* API와 worker가 분리됨
* 사용자가 `job_id`로 상태와 결과를 조회함
* idempotency가 중요함
* worker 장애 후 재시도가 필요함
* lease와 heartbeat를 이미 구현함
* 작업 등록과 admission control이 PostgreSQL 트랜잭션에 묶여 있음

## 현재 선택

```text
PostgreSQL Queue 유지
```

### 선택 이유

1. 작업 속도의 병목은 큐가 아니라 Gemini다.
2. 현재 작업 수가 매우 작다.
3. 작업 상태와 결과를 어차피 PostgreSQL에 저장해야 한다.
4. idempotency와 활성 작업 제한을 DB 트랜잭션으로 처리하고 있다.
5. Redis를 도입하면 PostgreSQL과 Redis를 둘 다 운영해야 한다.
6. SQS를 도입하면 PostgreSQL, outbox, publisher, SQS가 필요할 수 있다.
7. 현재 lease와 retry 구조가 이미 구현돼 있다.

## 지금 개선할 부분

큐를 바꾸기 전에 다음을 개선하는 것이 우선입니다.

```text
1초 고정 polling
→ pending이 없으면 1, 2, 4, 8초 backoff

새 작업 INSERT
→ LISTEN/NOTIFY로 worker 즉시 깨움

ai_jobs 인덱스
→ pending 작업 claim 조건에 맞게 최소화

완료 작업
→ 24시간 후 batch cleanup

모니터링
→ pending count
→ oldest pending age
→ 평균 대기시간
→ retry rate
→ lease expiration count
→ DB CPU / WAL / dead tuples
```

## SQS로 이전할 시점

다음 조건 중 여러 개가 실제로 발생하면 SQS를 검토합니다.

* AI worker가 별도 서비스와 별도 팀으로 분리된다.
* ECS나 Lambda worker를 queue depth에 따라 autoscale한다.
* 순간적으로 수만~수백만 작업이 들어온다.
* 큐 부하가 주 PostgreSQL 성능에 영향을 준다.
* 여러 서비스가 작업을 생산한다.
* AWS 계정이나 리전 간 메시징이 필요하다.
* queue 인프라를 PostgreSQL 장애 영역에서 분리해야 한다.

## Redis로 이전할 시점

다음 조건일 때 검토합니다.

* 작업 시간이 초·분 단위가 아니라 수십 밀리초 단위로 짧아진다.
* 초당 수천 개 이상의 job을 처리한다.
* BullMQ, Sidekiq 같은 framework 기능이 필요하다.
* delayed job, repeatable job, rate limiting이 대량으로 필요하다.
* 주 DB의 queue UPDATE와 vacuum이 실제 병목이 된다.
* 전용 Redis를 안정적으로 운영할 수 있다.

---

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

**현재 프로젝트의 최종 권고는 PostgreSQL 큐 유지입니다.**
큐를 SQS나 Redis로 바꾸는 것은 지금 당장 성능 최적화가 아니라, 향후 서비스 분리·대규모 burst·DB 부하 격리가 필요할 때 수행하는 아키텍처 전환에 가깝습니다.

[1]: https://docs.python.org/3/library/asyncio-queue.html?utm_source=chatgpt.com "Queues — Python 3.14.6 documentation"
[2]: https://www.postgresql.org/docs/18/sql-select.html?utm_source=chatgpt.com "PostgreSQL: Documentation: 18: SELECT"
[3]: https://aws.amazon.com/ko/rds/postgresql/pricing/?loc=3&pg=pr&utm_source=chatgpt.com "Amazon RDS for PostgreSQL 요금"
[4]: https://redis.io/docs/latest/develop/pubsub/?utm_source=chatgpt.com "Redis Pub/sub | Docs"
[5]: https://redis.io/docs/latest/develop/use-cases/streaming/?utm_source=chatgpt.com "Redis streaming | Docs"
[6]: https://api.docs.bullmq.io/classes/v1.Scripts.html?utm_source=chatgpt.com "Scripts | bullmq - v5.81.1"
[7]: https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/?utm_source=chatgpt.com "Redis persistence | Docs"
[8]: https://redis.io/docs/latest/develop/data-types/streams/?utm_source=chatgpt.com "Redis Streams | Docs"
[9]: https://github.com/sidekiq/sidekiq/wiki/Using-Redis?utm_source=chatgpt.com "Using Redis · sidekiq/sidekiq Wiki · GitHub"
[10]: https://aws.amazon.com/ko/elasticache/pricing/?loc=5&nc=sn "Amazon ElastiCache 요금"
[11]: https://aws.amazon.com/ko/about-aws/whats-new/2024/10/amazon-elasticache-valkey?utm_source=chatgpt.com "Amazon ElastiCache for Valkey 발표 - AWS"
[12]: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html?utm_source=chatgpt.com "Amazon SQS visibility timeout - Amazon Simple Queue Service"
[13]: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html?utm_source=chatgpt.com "Amazon SQS at-least-once delivery - Amazon Simple Queue Service"
[14]: https://aws.amazon.com/sqs/pricing/ "Amazon SQS Pricing"
[15]: https://aws.amazon.com/blogs/aws-cloud-financial-management/aws-price-list-gets-a-natural-language-upgrade-introducing-the-aws-pricing-mcp-server/?utm_source=chatgpt.com "AWS Price List Gets a Natural Language Upgrade: Introducing the AWS Pricing MCP Server | AWS Cloud Financial Management"
