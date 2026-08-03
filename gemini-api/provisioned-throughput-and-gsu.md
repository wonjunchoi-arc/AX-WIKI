---
type: Guide
title: Gemini Provisioned Throughput과 GSU 산정
description: Google Cloud Vertex AI Gemini API의 Provisioned Throughput 상품 개념, GSU(Generative AI Scale Unit) 산정 공식, QPS·롤링 윈도우·초과 트래픽 처리·가격·모니터링을 정리한 가이드.
resource: https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput?hl=ko
tags:
- gemini-api
- vertex-ai
- provisioned-throughput
- capacity-planning
timestamp: '2026-07-29T00:00:00+09:00'
---

# 개요

Provisioned Throughput은 Gemini 모델 서버나 인스턴스를 통째로 빌리는 상품이 아니라, **특정 Gemini 모델의 처리량을 GSU 단위로 일정 기간 예약하는 고정 비용 구독 상품**이다. 원본 가이드 전문은 [/raw/gemini-api/provisioned-throughput-gsu-guide-2026-07.md](/raw/gemini-api/provisioned-throughput-gsu-guide-2026-07.md)에 보관되어 있다. 이 문서는 그 중 일반 개념·계산법·운영 정책을 정리한다. 실제 프로젝트 파이프라인에 적용한 계산은 [OCR·매핑 파이프라인 GSU 산정 사례](ocr-mapping-pipeline-gsu-case-study.md) 참고.

핵심 공식 하나만 기억한다면 다음이다.

```text
필요 GSU
= 요청 1건의 조정 토큰 × 초당 요청 수(QPS)
÷ 해당 모델의 GSU당 초당 처리량
```

그리고 반드시 구분해야 하는 세 개념:

| 개념     | 의미                                    |
| ------ | ------------------------------------- |
| 응답시간   | 요청을 보내고 결과를 받을 때까지 걸린 시간 (공식의 직접 변수 아님) |
| QPS    | 초당 **새로 시작되는** 요청 수                    |
| 롤링 윈도우 | Google이 최근 일정 시간의 처리량 사용량을 검사하는 내부 구간 |

**응답이 20초 걸렸다고 해서 20초분 GSU를 쓰는 게 아니다** — Provisioned Throughput은 응답시간이 아니라 요청당 조정 토큰과 실제 요청 발생 속도로 계산된다.

# Pay-as-you-go와의 차이

| | Pay-as-you-go | Provisioned Throughput |
|---|---|---|
| 비유 | 공용도로, 사용한 만큼 지불 | 특정 모델의 처리 용량을 일정 기간 예약 |
| 용량 | 트래픽 상황에 따라 변동 | 구매한 만큼 예약(사용 안 해도 비용 발생) |
| 적합한 경우 | 사용량이 적거나 불규칙 | 실시간 서비스, 지속적으로 높은 트래픽, 예측 가능한 성능·비용이 필요한 워크로드 |

구매 시 지정하는 항목: Google Cloud 프로젝트, 모델, 모델 버전, 리전 또는 글로벌 위치, GSU 수, 약정 기간. "전용 처리 차선"이라는 비유는 이해를 돕기 위한 것일 뿐, 실제로는 서버 한 대나 모델 인스턴스를 통째로 독점하는 게 아니라 **처리 용량을 예약**하는 것이다.

# GSU: Generative AI Scale Unit

GSU는 토큰을 미리 사두는 충전권이 아니라, **약정 기간 동안 특정 모델의 초당 처리 능력을 예약**하는 단위다. 사용하지 않은 처리량이 다음 날·다음 달로 이월되지 않으며, 대신 동적 롤링 윈도우 안에서 순간적인 버스트는 허용된다.

모델마다 1 GSU가 나타내는 처리량이 다르다 (2026-07-28 기준):

| 모델 | 1 GSU당 초당 처리량 | 최소 구매 단위 |
|---|---:|---:|
| Gemini 3.1 Pro Preview | 500 조정 토큰/초 | 1 GSU |
| Gemini 3.5 Flash | 675 조정 토큰/초 | 1 GSU |

GSU 가격이 모델 간에 같더라도, 같은 GSU 수로 처리할 수 있는 조정 토큰량은 모델마다 다르다. 최신 값은 구매 전 [지원 모델 공식 표](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/supported-models?hl=ko)에서 재확인해야 한다.

# 조정 토큰(소진율) — 실제 토큰을 그대로 더하지 않는다

Google은 모델별 **소진율(Burndown Rate)**을 적용한 뒤의 값으로 GSU를 계산한다. 이 값을 조정 토큰·가중 토큰·소진 조정 토큰이라 부르며 모두 같은 개념이다.

**Gemini 3.5 Flash**

| 토큰 종류 | 조정 비율 |
|---|---:|
| 일반 입력 토큰 | 1배 |
| 캐시 입력 토큰 | 0.1배 |
| 출력 텍스트 토큰 | 6배 |

**Gemini 3.1 Pro Preview (입력 컨텍스트 20만 토큰 이하)**

| 토큰 종류 | 조정 비율 |
|---|---:|
| 일반 입력 토큰 | 1배 |
| 캐시 입력 토큰 | 0.1배 |
| 출력 응답 토큰 | 6배 |
| 출력 추론 토큰 | 6배 |

**Gemini 3.1 Pro Preview (입력 컨텍스트 20만 토큰 초과)**

| 토큰 종류 | 조정 비율 |
|---|---:|
| 일반 입력 토큰 | 2배 |
| 캐시 입력 토큰 | 0.2배 |
| 출력 응답·추론 토큰 | 9배 |

출력 토큰의 가중치(6배)가 커서, 출력·추론 토큰이 많은 요청은 실제 토큰 합계보다 조정 토큰이 훨씬 크다. 예를 들어 입력 3,868 + 출력·추론 8,000인 요청은 실제 토큰 합계가 11,868이지만, 조정 토큰은 `3,868 + 8,000×6 = 51,868`로 약 4.4배 커진다. **입력 토큰만 보고 GSU를 산정하면 필요 용량을 크게 과소평가**하게 되므로, 특히 사고(reasoning) 토큰이 많은 Pro 계열 모델은 호출별 출력 변동을 함께 측정해야 한다.

# 공식 GSU 계산식 (3단계)

```text
1단계 — 요청당 조정 토큰
= Σ(입력 단위 × 입력 소진율) + Σ(출력 단위 × 출력 소진율)

2단계 — 초당 필요 처리량
= 요청당 조정 토큰 × QPS

3단계 — 필요 GSU
= 초당 필요 처리량 ÷ 모델의 GSU당 초당 처리량   (정수 단위면 올림)
```

Google 공식 예시:

```text
쿼리당 조정 입력 토큰 4,500 + 조정 출력 토큰 1,200 = 5,700
QPS 10 → 초당 총 처리량 57,000
1 GSU당 처리량 3,360 → 57,000 ÷ 3,360 = 16.96 → 17 GSU 구매
```

이 계산에는 개별 요청의 응답시간이 직접 들어가지 않는다. 모델, 요청당 입력·출력 크기, QPS만 사용한다.

# QPS: 초당 새로 시작되는 요청 수

QPS(Queries Per Second)는 응답 **완료** 수가 아니라 요청 **시작** 수 기준이다.

```text
60초마다 1건 시작 → QPS ≈ 0.0167
30초마다 1건 시작 → QPS ≈ 0.0333
매초 1건 시작 → QPS = 1
```

동시에 여러 건을 보내면 짧은 순간에 요청이 몰리므로, 장기 평균 QPS가 낮아도 동적 롤링 윈도우 안에서 처리량을 순간적으로 초과할 수 있다.

## 응답시간은 공식의 직접 변수가 아니지만 QPS에 간접 영향을 줄 수 있다

시스템이 **순차 처리**(이전 응답이 끝나야 다음 요청 시작)라면, 응답시간이 곧 다음 요청까지의 간격이 된다.

```text
사례 A — 순차 처리: 응답 20초 → 20초마다 1건 시작 → QPS = 1/20 = 0.05
```
여기서 20초를 쓰는 이유는 GSU가 20초 동안 적립돼서가 아니라, **실제 요청 시작 간격이 20초이기 때문**이다.

```text
사례 B — 비동기·동시 처리: 응답은 20초 걸리지만 매초 새 요청을 시작 → QPS = 1
```
이 경우 20초가 지나면 동시 실행 중인 요청이 약 20개가 될 수 있다. 즉 **같은 응답시간이라도 요청을 보내는 방식(순차 vs 동시)에 따라 필요 GSU가 크게 달라진다.**

```text
사례 C — 워커 5개가 순차 처리, 문서 1건 평균 40초
→ 처리율 = 5 ÷ 40 = 초당 0.125건 (문서 QPS = 0.125)
```

# 롤링 윈도우

롤링 윈도우는 모델이 답변을 생성하는 시간이 아니라, **Google이 최근 일정 시간 동안 사용한 조정 토큰 총량이 구매한 처리량 안에 있는지 검사하는 내부 할당량 구간**이다. 고정된 1초 제한이 아니라 모델 유형과 구매한 GSU 수에 따라 동적으로 조절된다.

| GSU 규모 | 공식 문서상 윈도우 예시 |
|---|---:|
| 소규모, 3 GSU 이하 | 약 40~120초 |
| 중간 규모, 3 GSU 초과 ~ 50 GSU 미만 | 약 5~30초 |
| 대규모, 약 50 GSU 이상 | 약 1~5초 |

정확한 경계는 모델에 따라 다르고 Google이 자동 조정할 수 있다. 창이 계속 움직이며(예: 12:02:00에는 12:00:00~12:02:00, 1초 뒤엔 12:00:01~12:02:01을 확인), 오래된 사용량은 빠지고 새 사용량이 들어온다.

## 요청 처리 흐름

Google은 요청을 받는 시점에 최종 출력 토큰 수를 알 수 없으므로 다음 순서로 처리한다.

```text
1. 요청 수신
2. 입력 토큰 + 예상 출력 토큰으로 예상 조정 토큰 계산
3. 현재 롤링 윈도우의 남은 처리량과 비교
4. 용량 안이면 Provisioned Throughput으로 처리
5. 용량 초과면 설정에 따라 Pay-as-you-go 또는 429
6. 응답 완료 후 실제 출력 토큰 확인
7. 예상 사용량과 실제 사용량의 차이를 보정
```

"응답에 20초 걸림 → 20초 동안 GSU가 쌓임 → 쌓인 GSU로 처리"라는 이해는 틀렸다. 실제로는 "요청 수신 시점의 예상 크기로 수용 여부를 즉시 판단하고, 완료 후 실제 크기로 보정"하는 방식이다.

# 초과 트래픽 처리 방식

| 헤더 (`X-Vertex-AI-LLM-Request-Type`) | 동작 | 적합한 경우 |
|---|---|---|
| (미지정, 기본값) | GSU 우선 사용, 초과분은 요청 **전체**가 Pay-as-you-go로 spillover | 서비스 연속성이 가장 중요할 때 |
| `dedicated` | GSU만 사용, 초과 시 HTTP 429 | 추가 과금 차단 필요, 백엔드 큐·429 재시도 정책 운영 가능할 때 |
| `shared` | 처음부터 Pay-as-you-go, GSU 우회 | 개발 환경, 프롬프트 실험, 부하 테스트, 운영 GSU를 소비하면 안 되는 트래픽 |

요청의 절반만 Provisioned Throughput으로, 나머지 절반만 Pay-as-you-go로 나눠 처리하는 방식이 아니다 — **용량을 초과한 요청은 통째로 spillover 처리**된다.

# 가격 (2026-07-28 기준, USD)

**글로벌 GSU**

| 약정 기간 | GSU당 가격 | 약정 전체 비용 |
|---|---:|---:|
| 1주 | $1,200/주 | $1,200 |
| 1개월 | $2,700/월 | $2,700 |
| 3개월 | $2,400/월 | $7,200 |
| 1년 | $2,000/월 | $24,000 |

**비글로벌 GSU**

| 약정 기간 | GSU당 가격 |
|---|---:|
| 1주 | $1,320/주 |
| 1개월 | $2,970/월 |
| 3개월 | $2,640/월 |
| 1년 | $2,200/월 |

모델별 GSU는 서로 다른 풀이라 비용만 단순 합산될 뿐 처리량이 공유되지 않는다. 예: Pro 4 GSU + Flash 1 GSU를 1개월 글로벌 약정으로 사면 `$2,700×4 + $2,700×1 = $13,500/월`이지만, Pro 전용 4 GSU와 Flash 전용 1 GSU는 서로의 여유 용량을 빌려 쓸 수 없다. 최신 가격은 [Google Cloud Agent Platform 가격표](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing?hl=ko) 참고.

# Provisioned Throughput은 할인 상품이 아니다

주목적은 토큰 단가 할인이 아니라 **처리량 예약, 피크 트래픽 대응, 성능 예측 가능성, 중요 프로덕션 워크로드 보호, 월별 비용 예측**이다. 사용량이 적거나 불규칙하면 Pay-as-you-go가 더 저렴할 수 있다 — Provisioned Throughput은 쓰지 않는 시간에도 약정 비용이 발생하기 때문이다. 구매 전 확인할 조건: 지속적으로 높은 트래픽이 있는가, 공용 용량으로 서비스가 불안정한가, 처리량 보장이 반드시 필요한가, 고정 비용이 사용량 기반보다 합리적인가.

# 구매 전 측정 로그

정확한 산정을 위해 요청마다 다음을 같은 로그에 기록해야 한다: `request_id`, `model`, `stage`, `request_started_at`, `request_completed_at`, `latency_ms`, `input_tokens`, `cached_input_tokens`, `output_response_tokens`, `output_reasoning_tokens`, `adjusted_tokens`, `request_type`(dedicated/spillover/shared), `status_code`. 특히 **응답시간·요청 시작 속도·동시 실행 요청 수·조정 토큰**을 서로 분리해서 봐야 한다.

# 권장 GSU 산정 절차

```text
1. 모델별로 로그 분리 (Pro/Flash를 합산하지 않는다)
2. 요청별 조정 토큰 계산
   adjusted_tokens = input×input_burndown + cached×cache_burndown + output×output_burndown
3. 피크 QPS 측정 (평균이 아니라 피크 1분/5분, 동시 시작 최대치, 단계별 QPS)
4. 모델별 필요 GSU = 모델별 초당 조정 토큰 ÷ 모델별 GSU당 처리량
5. 여유 용량 추가 — 계산값 그대로 사면 출력 변동·순간 트래픽에 취약.
   내부 운영 권장치: 계산된 GSU + 20~30% (Google 공식 의무 기준 아님)
6. 실제 트래픽으로 검증 — 부하 테스트 → 조정 토큰·피크 QPS 측정 →
   Google 콘솔 GSU 추정기와 비교 → 단기 약정 검토 → spillover·429·사용률 확인
```

# 모니터링

Cloud Monitoring 경로 접두사: `aiplatform.googleapis.com/publisher/online_serving`

| 지표 | 의미 |
|---|---|
| `dedicated_gsu_limit` | 구매한 전용 GSU 한도 |
| `dedicated_token_limit` | 초당 전용 조정 토큰 한도 |
| `consumed_token_throughput` | 소진율 반영한 실제 처리량 |
| `tokens` / `token_count` | 입력·출력 토큰 분포 / 누적 토큰 수 |
| `model_invocation_count` | 모델 호출 횟수 |
| `model_invocation_latencies` | 전체 모델 호출 지연시간 |
| `first_token_latencies` | 첫 토큰 반환까지 걸린 시간 |

`request_type`은 `dedicated`(Provisioned Throughput 처리) / `spillover`(GSU 초과 후 Pay-as-you-go) / `shared`(의도적 GSU 우회)로 구분된다. 이 모니터링 기능은 2026-07-28 기준 공개 프리뷰다.

## 함정: 대시보드 사용률이 낮은데 spillover·429가 발생하는 이유

실제 할당량 검사는 밀리초 단위로 동적 롤링 윈도우와 비교되지만, Cloud Monitoring 대시보드는 최소 1분 단위로 평균화한다. 따라서 특정 1초에 요청이 몰려 롤링 윈도우 한도를 초과해도, 1분 평균으로는 사용률이 70%처럼 낮게 보일 수 있다. **대시보드 평균이 100% 미만이라는 게 그 순간 처리량이 남아 있었다는 뜻은 아니다.** 예상 못 한 spillover/429를 분석할 때는 대시보드 범위를 12시간 이하로 줄여 1분 단위로 보고, dedicated·spillover·shared 트래픽을 모두 합쳐서 봐야 한다.

# 구매 시 주의사항

* 약정 상품이라 중간에 임의로 취소할 수 없다. GSU 수를 늘리는 것은 가능.
* 모델·모델 버전·리전 변경은 요청 가능하지만 처리 시간이 필요할 수 있다.
* 주문 처리는 용량 상황에 따라 몇 분~수 주가 걸릴 수 있다.
* 기본적으로 초과 사용량은 Pay-as-you-go로 청구된다.
* 모델 별칭이 아니라 특정 모델 ID를 직접 호출해야 적용된다.
* 일괄 예측(batch prediction) 호출은 지원하지 않는다.
* 그라운딩 등 별도 도구의 할당량이나, 다른 Agent Platform 제품 내부의 모델 호출까지 자동으로 보장하지는 않을 수 있다.

# 참고 문서

* [Provisioned Throughput 개요](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput?hl=ko)
* [Provisioned Throughput 요구사항 계산](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/measure-provisioned-throughput?hl=ko)
* [지원 모델과 모델별 소진율](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/supported-models?hl=ko)
* [Provisioned Throughput 사용 및 롤링 윈도우](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/use-provisioned-throughput?hl=ko)
* [Provisioned Throughput 구매](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/purchase-provisioned-throughput?hl=ko)
* [Google Cloud Agent Platform 가격표](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing?hl=ko)
