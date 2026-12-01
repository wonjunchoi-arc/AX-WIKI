---
type: Guide
title: API 설계 기초: 명세(OpenAPI)부터 안전한 연동까지
description: 초보자가 API를 팀 간 계약으로 이해하고, OpenAPI·HTTP·비동기 작업·오류·보안·호환성 원칙을 적용하도록 돕는 실무 입문서.
tags:
- api-design
- api-contract
- openapi
- http
- api-security
- compatibility
timestamp: '2026-07-23T00:00:00+09:00'
---

# API 설계 기초: 명세(OpenAPI)부터 안전한 연동까지

> 기준 자료 확인일: 2026-07-23. 이 문서는 특정 프로젝트의 API가 아니라, 시스템 간 API를 설계하고 전달하는 일반 원칙을 설명한다.

## API는 기능 목록이 아니라 계약이다

API(Application Programming Interface)는 프로그램이 다른 프로그램의 기능과 데이터를 사용할 수 있게 하는 약속이다. 예를 들어 백엔드가 OCR 서비스에 PDF를 보내고 결과를 받으려면, 양쪽은 다음을 같은 뜻으로 이해해야 한다.

* 어떤 URL과 HTTP method를 쓰는가?
* 어떤 데이터와 형식을 보내는가?
* 성공·진행 중·실패할 때 무엇을 받는가?
* 오래 걸리는 작업은 어떻게 조회하는가?
* 오류가 나면 재시도해도 되는가?
* API가 바뀌어도 기존 호출은 계속 동작하는가?

이 약속이 모호하면 서버가 정상이어도 연동은 실패한다. 따라서 API 명세는 부가 문서가 아니라, 제공자와 소비자가 함께 지켜야 하는 **계약서**다.

## OpenAPI와 Swagger

**OpenAPI**는 HTTP API의 URL, 인증, 요청, 응답, 오류를 YAML 또는 JSON으로 정의하는 표준이다. **Swagger UI**는 그 OpenAPI 문서를 사람이 읽고 직접 호출해볼 수 있게 보여주는 화면이다. 즉 Swagger는 계약 원본이 아니라 계약을 보여주는 도구다.

```text
OpenAPI 명세 파일
       ├─ Swagger UI 문서
       ├─ 클라이언트 코드 생성
       ├─ 요청·응답 검증
       └─ 계약 테스트
```

API 제공자는 문서·구현·테스트가 서로 다른 약속을 하지 않도록 OpenAPI 파일을 단일 기준으로 관리하는 것이 좋다.

* [OpenAPI Specification 최신 공식 명세](https://spec.openapis.org/oas/latest.html)
* [OpenAPI Initiative: What is OpenAPI?](https://www.openapis.org/what-is-openapi)

## 권장 작업 방식: Contract-First

**Contract-First**는 코드를 먼저 만들고 나중에 문서를 덧붙이는 대신, API 명세를 먼저 합의한 후 제공자와 소비자가 그 계약에 맞춰 구현하는 방식이다.

```text
1. OpenAPI로 요청·응답·오류·인증을 설계한다.
2. API 제공자와 소비자가 명세를 리뷰한다.
3. 양쪽이 병렬로 구현한다.
4. 실제 서버가 명세를 지키는지 자동 테스트한다.
5. 변경은 명세부터 고치고 호환성을 검토한다.
```

이 방법은 구현 전에 애매한 부분을 드러내고, 팀이 독립적으로 개발할 수 있게 한다. 명세를 작성하는 것만으로 충분하지는 않다. 실제 서버 응답이 명세와 일치하는지 확인하는 **계약 테스트**까지 있어야 계약이 유지된다.

## 설계 전에 결정할 질문

URL과 JSON부터 만들기 전에 아래를 정한다.

| 질문 | 예시 |
| --- | --- |
| 누가 호출하는가? | 웹 백엔드, 모바일 앱, 내부 배치 |
| 무엇을 제공하는가? | 문서 업로드, OCR, 결과 조회 |
| 즉시 끝나는가? | 조회는 즉시, OCR은 수십 초 이상 |
| 누가 데이터를 보관하는가? | 백엔드는 DB·객체 저장소, AI는 처리 |
| 실패하면 어떻게 하는가? | 입력 오류는 수정, 일시 장애는 재시도 |
| 무엇을 보호해야 하는가? | 개인정보, 파일 원문, 인증 정보 |
| 어느 기간까지 호환해야 하는가? | v1 소비자 보호, 폐기 공지 |

API는 데이터베이스 테이블이나 특정 화면을 그대로 외부에 노출하는 장치가 아니다. 내부 구현이 바뀌어도 API 계약은 안정적으로 유지되는 편이 좋다.

## URL과 HTTP method: 리소스를 먼저 생각한다

API는 보통 다루는 대상, 즉 **리소스(명사)** 를 먼저 정한다. 문서와 작업을 다룬다면 다음처럼 표현할 수 있다.

```text
POST /v1/documents
GET  /v1/documents/{document_id}
GET  /v1/jobs/{job_id}
```

반대로 아래처럼 URL 안에 구현 동작을 길게 늘어놓으면 일관성을 유지하기 어렵다.

```text
POST /uploadPdfAndRunOcr
GET  /getOcrResultByDocumentId
```

HTTP method는 동작의 큰 의미를 표현한다.

| Method | 의미 | 예시 |
| --- | --- | --- |
| `GET` | 조회 | `GET /v1/jobs/{job_id}` |
| `POST` | 생성 또는 명확한 행동 실행 | `POST /v1/extractions` |
| `PATCH` | 일부 수정 | `PATCH /v1/studies/{id}` |
| `PUT` | 전체 대체 | `PUT /v1/settings/{id}` |
| `DELETE` | 삭제 | `DELETE /v1/documents/{id}` |

모든 기능을 억지로 REST 형태로 만들 필요는 없다. 취소처럼 명확한 행동은 일반 HTTP method를 유지하면서 action endpoint로 표현할 수 있다.

```text
POST /v1/jobs/{job_id}:cancel
```

핵심은 URL과 method를 보면 소비자가 무엇을 요청하는지 예상할 수 있게 만드는 것이다.

* [Google AIP-121: Resource-oriented design](https://google.aip.dev/121)
* [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)

## 데이터 모델: 필수·선택·null의 의미를 정한다

요청과 응답은 JSON 예시만으로 끝내지 말고 각 필드의 타입, 필수 여부, 허용값, 의미를 스키마로 정의한다.

아래 두 응답은 계약상 서로 다를 수 있다.

```json
{ "name": "홍길동", "age": null }
```

```json
{ "name": "홍길동" }
```

첫 번째는 `age`라는 필드는 존재하지만 값이 없다는 뜻일 수 있고, 두 번째는 해당 필드를 제공하지 않았다는 뜻일 수 있다. 이 의미는 API마다 명시해야 한다.

데이터 모델에서 확인할 것:

* 필수 필드와 선택 필드
* `null` 허용 여부와 필드 생략의 차이
* 문자열 길이·형식, 숫자 단위·범위
* 배열이 비어 있을 수 있는지
* enum 허용값과 알 수 없는 값 처리
* 서버가 만드는 필드와 호출자가 보내는 필드
* 날짜·시간의 형식과 시간대

시간대가 있는 정확한 시각과 날짜만 필요한 값은 분리한다.

```json
{
  "created_at": "2026-07-23T10:30:00Z",
  "start_date": "2026-07-23"
}
```

`created_at`은 UTC 시각이고, `start_date`는 시간대와 무관한 달력 날짜다. ISO 8601/RFC 3339 형식과 UTC(`Z`) 사용 여부를 명세에 적는 것이 안전하다.

* [Google AIP-142: Time and duration](https://google.aip.dev/142)
* [Google AIP-148: Standard fields](https://google.aip.dev/148)

## 목록 조회: 페이지네이션을 미리 설계한다

목록이 지금은 작아도 나중에는 커질 수 있다. 모든 결과를 한 번에 반환하면 느려지고 비용이 커진다. 목록 API에는 보통 페이지 크기와 다음 페이지 토큰을 둔다.

```http
GET /v1/jobs?page_size=50&page_token=next-token
```

```json
{
  "jobs": [{ "job_id": "job_001", "status": "done" }],
  "next_page_token": "next-token"
}
```

* `page_size`: 한 번에 받을 최대 개수
* `page_token`: 이전 응답에서 받은 다음 페이지 조회용 값
* `next_page_token`: 다음 페이지가 없으면 생략하거나 `null`
* 필터와 정렬이 필요하면 그 형식과 기본 정렬 기준을 문서화

* [Google AIP-132: List와 pagination](https://google.aip.dev/132)

## 오래 걸리는 작업: 비동기 Job 패턴

OCR, LLM 호출, 대량 변환처럼 오래 걸리는 처리는 HTTP 요청을 계속 붙잡아 두기보다 Job으로 접수하고 나중에 조회하는 편이 좋다.

```text
클라이언트 ── POST /v1/extractions ──► 서버
클라이언트 ◄─ 202 Accepted + job_id ── 서버
클라이언트 ── GET /v1/jobs/{job_id} ─► 서버
                 pending → running → done | failed
```

`202 Accepted`는 작업의 성공이 아니라 **작업 접수**를 뜻한다.

```http
POST /v1/extractions
```

```http
202 Accepted
Location: /v1/jobs/job_001
```

```json
{
  "job_id": "job_001",
  "status": "pending",
  "status_url": "/v1/jobs/job_001"
}
```

Job API에는 상태, 결과, 오류, 보관 기간, 취소 가능 여부, 폴링 간격, 중복 요청 처리 방식을 함께 정한다.

이 Job을 서버 내부에서 어떤 큐 기술(인메모리, PostgreSQL, Redis, SQS)로 적재·소비할지는 별개의 구현 선택이다. [비동기 작업 큐 선택 기준](async-job-queue-selection.md)에서 다룬다.

* [RFC 9110: 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.3)
* [Google AIP-151: Long-running operations](https://google.aip.dev/151)

## 재시도 안전성: Idempotency-Key

POST 요청 뒤 네트워크가 끊기면 클라이언트는 서버가 요청을 처리했는지 알 수 없다. 같은 요청을 다시 보내면 Job이 두 번 생기거나 비용이 두 번 발생할 수 있다.

이때 클라이언트는 재시도할 POST마다 고유한 값을 보낸다.

```http
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
```

서버는 같은 key와 같은 요청이 다시 오면 새 작업을 만들지 않고, 이전 요청의 결과 또는 이전 `job_id`를 반환한다.

원칙:

* key는 UUID4처럼 충돌 가능성이 매우 낮은 값을 사용한다.
* 같은 key에 다른 요청 내용을 보내면 오류로 처리한다.
* key 보관 기간을 문서화한다.
* 단순 조회인 `GET`에는 보통 필요하지 않다.

* [Google AIP-155: Request identification](https://google.aip.dev/155)
* [Stripe: Idempotent requests](https://docs.stripe.com/api/errors/handling?lang=curl)

## 오류: HTTP 상태와 프로그램용 정보를 함께 제공한다

사람만 읽을 수 있는 오류 문장 하나로는 자동화된 클라이언트가 안전하게 행동하기 어렵다. HTTP status, 안정적인 오류 코드, 재시도 가능 여부, 사람이 읽는 설명을 구분한다.

```json
{
  "type": "https://api.example.com/problems/rate-limited",
  "title": "Too many requests",
  "status": 429,
  "detail": "Try again after 30 seconds.",
  "code": "rate_limited",
  "retryable": true,
  "request_id": "req_001"
}
```

| 요소 | 역할 |
| --- | --- |
| HTTP status | HTTP 클라이언트와 프록시가 이해하는 큰 분류 |
| `code` | 코드가 분기하는 안정적인 값 |
| `retryable` | 자동 재시도 가능 여부 |
| `detail` | 개발자가 원인을 파악하는 설명 |
| `request_id` | 로그와 운영 문의를 연결하는 추적 ID |

클라이언트는 `detail` 문장을 분석해서 로직을 만들면 안 된다. `code`와 `retryable`을 사용한다.

| 상황 | 예시 | 권장 처리 |
| --- | --- | --- |
| 요청 형식 오류 | `400 invalid_schema` | 재시도하지 않고 입력 수정 |
| 인증 실패 | `401 unauthorized` | 인증 정보 확인 |
| 권한 부족 | `403 forbidden` | 권한 설정 확인 |
| 리소스 없음 | `404 not_found` | ID·보관 기간 확인 |
| 요청 과다 | `429 rate_limited` | `Retry-After` 또는 백오프 후 재시도 |
| 외부 서비스 일시 장애 | `503 upstream_unavailable` | 제한된 횟수 재시도 |
| 서버 설정·버그 | `500 internal_error` | 운영 알림과 조사 |

* [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
* [Google AIP-193: Errors](https://google.aip.dev/193)
* [Google AIP-194: Automatic retry configuration](https://google.aip.dev/194)

## 보안: 인증만으로는 충분하지 않다

**인증(Authentication)** 은 “누구인가?”를 확인하고, **인가(Authorization)** 는 “이 리소스나 기능을 사용할 권한이 있는가?”를 확인한다.

```http
GET /v1/documents/document_123
Authorization: Bearer <token>
```

위 요청에서 서버는 token이 유효한지뿐 아니라, 그 주체가 `document_123`을 읽을 수 있는지도 확인해야 한다.

기본 원칙:

* HTTPS를 사용한다.
* API key·token·비밀번호를 로그와 오류 응답에 남기지 않는다.
* URL query string에 비밀값을 넣지 않는다.
* 업로드 파일의 크기·형식·내용을 검증한다.
* 외부 API가 보낸 데이터도 신뢰하지 말고 검증한다.
* timeout과 rate limit을 둔다.
* 응답에는 필요한 데이터만 넣고 개인정보·내부 설정을 노출하지 않는다.
* 리소스 ID만 바꿔 다른 사람의 데이터를 읽을 수 없도록 매 요청 권한을 확인한다.

* [RFC 6750: OAuth 2.0 Bearer Token Usage](https://datatracker.ietf.org/doc/html/rfc6750)
* [OWASP API Security Top 10 2023](https://owasp.org/API-Security/)

## 변경 관리: API는 배포 후에도 계약이다

API를 공개하면 다른 시스템의 코드가 그 계약에 의존한다. 다음 변경은 대체로 호환 가능하다.

* 새 endpoint 추가
* 선택 응답 필드 추가
* 새 enum 값 추가 — 소비자는 알 수 없는 값을 안전하게 처리해야 한다.

반대로 다음은 기존 소비자를 깨뜨릴 수 있다.

* 기존 필드 삭제 또는 이름 변경
* 필드 타입 변경
* 기존 선택 필드를 필수로 변경
* 기존 응답의 의미 변경
* URL 또는 HTTP method 변경

권장 절차:

```text
명세 변경 → 이전 명세와 diff → breaking change 판단
→ 소비자와 migration 일정 합의 → 필요 시 새 major version 제공
→ 이전 버전 폐기일 공지
```

버전 번호는 장식이 아니라 호환성 약속이다.

* [Google AIP-180: Backwards compatibility](https://google.aip.dev/180)
* [Google Cloud: API versioning](https://docs.cloud.google.com/endpoints/docs/openapi/versioning-an-api)

## 명세를 실제로 검증하고 운영한다

Swagger 화면이 있어도 실제 응답이 명세와 다르면 계약은 깨진다. 배포 전후에 다음을 확인한다.

* OpenAPI 문법 검사
* 정상 요청과 오류 응답의 계약 테스트
* 인증·권한·파일 업로드 테스트
* timeout·rate limit·재시도 테스트
* 이전 클라이언트와의 호환성 테스트
* request ID로 로그를 추적할 수 있는지 확인

API를 전달할 때의 최소 묶음:

```text
1. openapi.yaml 또는 openapi.json
2. Swagger UI 링크
3. 연동 가이드와 성공·실패 예시
4. 테스트 환경 Base URL과 인증 방법
5. 변경 이력과 폐기 일정
```

## 설계 체크리스트

### 계약과 데이터

* [ ] OpenAPI가 단일 기준인가?
* [ ] 모든 endpoint의 요청·성공·실패 응답이 정의됐는가?
* [ ] 필수·선택·null의 의미가 명확한가?
* [ ] 날짜·시간, 배열, enum, 페이지네이션 규칙이 있는가?

### 안정성과 오류

* [ ] 오래 걸리는 작업이 Job 상태 모델을 사용하는가?
* [ ] 재시도 가능한 POST에 Idempotency-Key가 있는가?
* [ ] timeout, rate limit, 재시도 규칙이 문서화됐는가?
* [ ] 오류가 HTTP status와 기계용 code를 함께 제공하는가?

### 보안과 변화

* [ ] 인증과 리소스별 인가를 모두 확인하는가?
* [ ] 비밀값·개인정보가 로그와 오류 응답에서 보호되는가?
* [ ] 호환성·버전·폐기 절차가 있는가?
* [ ] 실제 서버를 명세와 비교하는 계약 테스트가 있는가?

## 핵심 참고 자료

* [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
* [OpenAPI Initiative: What is OpenAPI?](https://www.openapis.org/what-is-openapi)
* [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
* [RFC 9457: Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
* [Google API Design Guide](https://docs.cloud.google.com/apis/design)
* [Google AIP-121: Resource-oriented design](https://google.aip.dev/121)
* [Google AIP-132: Standard methods: List](https://google.aip.dev/132)
* [Google AIP-151: Long-running operations](https://google.aip.dev/151)
* [Google AIP-155: Request identification](https://google.aip.dev/155)
* [Google AIP-180: Backwards compatibility](https://google.aip.dev/180)
* [Google AIP-193: Errors](https://google.aip.dev/193)
* [OWASP API Security Top 10](https://owasp.org/API-Security/)
