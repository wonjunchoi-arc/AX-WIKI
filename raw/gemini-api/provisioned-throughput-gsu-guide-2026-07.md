# Gemini Provisioned Throughput 이해와 GSU 산정 가이드

> 작성 기준: 2026-07-28
> 대상 환경: Google Cloud Gemini Enterprise Agent Platform·Vertex AI Gemini API
> 주요 사용 모델: `gemini-3.1-pro-preview`, `gemini-3.5-flash`

---

## 1. 한눈에 보는 핵심

Provisioned Throughput은 Gemini 모델 자체나 서버를 통째로 빌리는 상품이 아니다.

> **특정 Gemini 모델의 처리량을 GSU 단위로 일정 기간 예약하는 고정 비용 구독 상품이다.**

GSU는 모델이 처리할 수 있는 **초당 조정 토큰 처리 능력**을 나타낸다.

```text
필요 GSU
= 요청 1건의 조정 토큰
× 초당 요청 수(QPS)
÷ 해당 모델의 GSU당 초당 처리량
```

여기서 반드시 구분해야 하는 개념은 다음 세 가지다.

| 개념     | 의미                                    |
| ------ | ------------------------------------- |
| 응답시간   | 요청을 보내고 결과를 받을 때까지 걸린 시간              |
| QPS    | 초당 새로 시작되는 요청 수                       |
| 롤링 윈도우 | Google이 최근 일정 시간의 처리량 사용량을 검사하는 내부 구간 |

**응답이 20초 걸렸다고 해서 20초분 GSU를 사용하는 것은 아니다.**

Provisioned Throughput 구매량은 응답시간보다 **요청당 조정 토큰과 실제 요청 발생 속도**를 기준으로 계산한다.

공식 문서:

* [Provisioned Throughput 개요](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput?hl=ko)
* [Provisioned Throughput 요구사항 계산](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/measure-provisioned-throughput?hl=ko)
* [지원 모델과 모델별 소진율](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/supported-models?hl=ko)
* [Provisioned Throughput 사용 및 롤링 윈도우](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/use-provisioned-throughput?hl=ko)

---

# 2. Provisioned Throughput이란

Google은 Provisioned Throughput을 다음과 같이 정의한다.

> 지원되는 생성형 AI 모델의 처리량을 예약하는 고정 비용·고정 기간 구독

구매할 때는 다음 항목을 지정한다.

```text
Google Cloud 프로젝트
모델
모델 버전
리전 또는 글로벌 위치
GSU 수
약정 기간
```

따라서 Provisioned Throughput은 단순히 "Gemini API 한도를 올리는 것"과는 다르다.

일반 Pay-as-you-go는 공용 처리 용량을 사용하지만, Provisioned Throughput은 구매한 모델에 대해 일정 처리량을 예약한다. Google은 실시간 생성형 AI 애플리케이션, 지속적으로 높은 처리량이 필요한 중요 워크로드, 예측 가능한 성능과 비용이 필요한 서비스에 Provisioned Throughput을 권장한다.

## 쉽게 비유하면

### Pay-as-you-go

```text
공용도로를 이용한다.
사용한 만큼 비용을 낸다.
트래픽 상황에 따라 이용 가능한 용량이 달라질 수 있다.
```

### Provisioned Throughput

```text
특정 모델의 전용 처리 차선을 일정 기간 예약한다.
실제로 적게 사용해도 예약 비용은 낸다.
예약한 차선을 초과하면 초과 트래픽 처리 정책이 적용된다.
```

다만 "전용 처리 차선"이라는 표현은 이해를 위한 비유다. 물리적인 서버 한 대나 모델 인스턴스 전체를 독점하는 것이 아니라, **처리 용량을 예약하는 것**이다.

---

# 3. GSU란

GSU는 **Generative AI Scale Unit**의 약자다.

> 특정 모델이 제공하는 초당 처리량을 구매하기 위한 단위

GSU는 토큰 충전권이 아니다.

```text
잘못된 이해

1 GSU 구매
→ 토큰 100만 개 지급
→ 사용할 때마다 잔액 차감
```

실제 개념은 다음과 같다.

```text
올바른 이해

1 GSU 구매
→ 약정 기간 동안
→ 특정 모델의 초당 처리 능력을 예약
```

사용하지 않은 처리량이 다음 날이나 다음 달까지 계속 쌓이는 것도 아니다. 일정한 처리 속도를 예약하는 개념이며, Google은 동적 롤링 윈도우 안에서 순간적인 버스트를 허용한다.

## 모델마다 1 GSU의 크기가 다르다

2026-07-28 기준 주요 모델은 다음과 같다.

| 모델                     | 1 GSU당 초당 처리량 | 최소 구매 단위 |
| ---------------------- | ------------: | -------: |
| Gemini 3.1 Pro Preview |   500 조정 토큰/초 |    1 GSU |
| Gemini 3.5 Flash       |   675 조정 토큰/초 |    1 GSU |

따라서 Gemini 3.5 Flash의 처리량은 **625가 아니라 675 조정 토큰/초**다.

```text
Gemini 3.1 Pro 2 GSU
= 500 × 2
= 초당 1,000 조정 토큰

Gemini 3.5 Flash 2 GSU
= 675 × 2
= 초당 1,350 조정 토큰
```

GSU 가격은 같더라도 모델마다 처리할 수 있는 양은 다르다.

---

# 4. 실제 토큰과 조정 토큰

GSU를 계산할 때는 API 응답에 표시되는 실제 토큰을 그대로 더하지 않는다.

Google은 모델별 **소진율 또는 Burndown Rate**를 적용한다.

이 문서에서는 소진율 적용 후의 값을 다음과 같이 부른다.

```text
조정 토큰
가중 토큰
소진 조정 토큰
```

세 표현은 같은 개념을 가리킨다.

## Gemini 3.5 Flash

| 토큰 종류     | 조정 비율 |
| --------- | ----: |
| 일반 입력 토큰  |    1배 |
| 캐시 입력 토큰  |  0.1배 |
| 출력 텍스트 토큰 |    6배 |

계산식:

```text
조정 토큰
= 일반 입력 토큰
+ 캐시 입력 토큰 × 0.1
+ 출력 토큰 × 6
```

## Gemini 3.1 Pro Preview

입력 컨텍스트가 20만 토큰 이하인 경우:

| 토큰 종류    | 조정 비율 |
| -------- | ----: |
| 일반 입력 토큰 |    1배 |
| 캐시 입력 토큰 |  0.1배 |
| 출력 응답 토큰 |    6배 |
| 출력 추론 토큰 |    6배 |

계산식:

```text
조정 토큰
= 일반 입력 토큰
+ 캐시 입력 토큰 × 0.1
+ 출력 응답 토큰 × 6
+ 출력 추론 토큰 × 6
```

입력 컨텍스트가 20만 토큰을 초과하면 다음과 같이 증가한다.

| 토큰 종류       | 조정 비율 |
| ----------- | ----: |
| 일반 입력 토큰    |    2배 |
| 캐시 입력 토큰    |  0.2배 |
| 출력 응답·추론 토큰 |    9배 |

모델별 처리량과 소진율은 변경될 수 있으므로 구매 전 [지원 모델 공식 표](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/supported-models?hl=ko)를 다시 확인해야 한다.

---

# 5. 출력 토큰의 영향이 큰 이유

다음과 같은 Gemini 3.1 Pro 요청이 있다고 가정한다.

```text
입력 토큰: 3,868
출력·추론 토큰: 8,000
```

실제 토큰 합계는 다음과 같다.

```text
3,868 + 8,000
= 11,868 실제 토큰
```

하지만 Provisioned Throughput 계산은 다음과 같다.

```text
입력:
3,868 × 1
= 3,868

출력·추론:
8,000 × 6
= 48,000

총 조정 토큰:
3,868 + 48,000
= 51,868
```

실제 토큰은 약 1만 2천 개지만, Provisioned Throughput에서는 약 **5만 2천 조정 토큰**을 사용한 것으로 계산된다.

따라서 입력 토큰만 보고 GSU를 산정하면 필요한 용량을 크게 과소평가할 수 있다.

특히 사고 토큰이 많이 발생하는 Pro 모델은 호출별 출력 변동을 함께 측정해야 한다.

---

# 6. Google 공식 GSU 계산식

Google 공식 문서에서는 다음 순서로 필요한 GSU를 계산한다.

## 1단계: 요청 1건의 조정 토큰 계산

```text
요청당 조정 토큰
= Σ(입력 단위 × 해당 입력 소진율)
+ Σ(출력 단위 × 해당 출력 소진율)
```

## 2단계: 초당 필요 처리량 계산

```text
초당 필요 처리량
= 요청당 조정 토큰 × QPS
```

## 3단계: 필요한 GSU 계산

```text
필요 GSU
= 초당 필요 처리량
÷ 모델의 GSU당 초당 처리량
```

구매 단위가 정수라면 최종 결과를 올림한다.

Google 공식 예시는 다음과 같다.

```text
쿼리당 조정 입력 토큰: 4,500
쿼리당 조정 출력 토큰: 1,200

쿼리당 총 조정 토큰:
4,500 + 1,200
= 5,700

QPS:
초당 10건

초당 총 처리량:
5,700 × 10
= 57,000

1 GSU당 처리량:
3,360

필요 GSU:
57,000 ÷ 3,360
= 16.96

최종 구매:
17 GSU
```

Google 공식 산정 과정에는 개별 요청의 응답시간이 직접 들어가지 않는다. 모델, 요청당 입력·출력 크기, QPS를 사용한다.

---

# 7. QPS란

QPS는 `Queries Per Second`, 즉 **초당 새로 시작되는 요청 수**다.

응답 완료 수가 아니라 요청 시작 수를 기준으로 이해해야 한다.

## 요청이 60초마다 한 번 시작되는 경우

```text
QPS = 1 ÷ 60
= 약 0.0167
```

## 요청이 30초마다 한 번 시작되는 경우

```text
QPS = 1 ÷ 30
= 약 0.0333
```

## 매초 한 건을 시작하는 경우

```text
QPS = 1
```

## 동시에 5건을 보내는 경우

짧은 순간에는 5개의 요청이 거의 동시에 도착한다.

장기 평균 QPS가 낮더라도 이런 버스트가 있으면 동적 롤링 윈도우 안에서 사용 가능한 처리량을 초과할 수 있다.

---

# 8. 응답시간과 QPS의 관계

응답시간은 GSU 공식의 직접 변수는 아니다.

하지만 시스템이 순차 처리 방식이라면 응답시간이 다음 요청 시작 간격을 결정하므로 QPS에 간접적인 영향을 줄 수 있다.

## 사례 A: 순차 처리

요청 하나가 20초 걸리고, 이전 응답이 끝난 뒤에만 다음 요청을 보낸다.

```text
0초: 요청 1 시작
20초: 요청 1 완료, 요청 2 시작
40초: 요청 2 완료, 요청 3 시작
```

결과적으로 20초마다 요청 1건이 시작된다.

```text
QPS = 1 ÷ 20
= 0.05
```

이 계산에서 20초를 사용하는 이유는 GSU가 20초 동안 적립되기 때문이 아니다.

> 실제 요청 시작 간격이 20초이기 때문에 QPS 계산에 사용되는 것이다.

## 사례 B: 비동기·동시 처리

응답은 20초 걸리지만 요청을 매초 하나씩 보낸다.

```text
0초: 요청 1 시작
1초: 요청 2 시작
2초: 요청 3 시작
3초: 요청 4 시작
...
```

이 경우:

```text
응답시간 = 20초
QPS = 1
```

20초가 지나면 동시에 실행 중인 요청이 약 20개가 될 수 있다.

따라서 같은 응답시간이라도 요청을 보내는 방식에 따라 필요한 GSU는 크게 달라진다.

## 사례 C: 워커 5개가 순차 처리

문서 한 건을 처리하는 데 평균 40초가 걸리고, 워커가 5개라면:

```text
문서 처리율
= 5개 워커 ÷ 40초
= 초당 0.125건
```

즉 약 8초마다 문서 한 건이 시작되는 처리량과 같다.

```text
문서 QPS = 0.125
```

---

# 9. 롤링 윈도우란

롤링 윈도우는 모델이 답변을 생성하는 시간이 아니다.

> Google이 최근 일정 시간 동안 사용한 조정 토큰 총량이 구매한 처리량 안에 있는지 검사하는 내부 할당량 적용 구간이다.

Google은 고정된 1초 제한만 적용하지 않고, 모델 유형과 구매한 GSU 수에 따라 동적으로 조절되는 윈도우를 사용한다.

| GSU 규모                      | 공식 문서상 윈도우 예시 |
| --------------------------- | ------------: |
| 소규모, 3 GSU 이하               |     약 40~120초 |
| 중간 규모, 3 GSU 초과·약 50 GSU 미만 |       약 5~30초 |
| 대규모, 약 50 GSU 이상            |        약 1~5초 |

정확한 경계와 윈도우 길이는 모델에 따라 다르며 Google이 자동으로 조정할 수 있다. 이 윈도우는 Agent Platform 내부 시간을 기준으로 하며, 개별 요청 시점이나 응답시간과 무관하다.

## 롤링의 의미

윈도우가 120초라고 가정하면 계산 구간이 계속 움직인다.

```text
현재 시각 12:02:00
→ 12:00:00~12:02:00 사용량 확인

현재 시각 12:02:01
→ 12:00:01~12:02:01 사용량 확인

현재 시각 12:02:02
→ 12:00:02~12:02:02 사용량 확인
```

시간이 지날 때마다 오래된 사용량은 빠지고 새로운 사용량이 들어온다.

## 1 GSU 예시

Gemini 3.1 Pro 1 GSU는 초당 500 조정 토큰이다.

Google이 120초 윈도우를 적용한다고 가정하면:

```text
500 × 120초
= 60,000 조정 토큰
```

최근 다른 요청이 거의 없다면 5만 5천 조정 토큰의 큰 요청 하나를 처리할 여지가 있다.

하지만 곧바로 같은 크기의 요청이 하나 더 들어오면 최근 120초 사용량이 한도를 초과할 수 있다.

이 예시는 이해를 위한 가정이다. 실제 윈도우가 반드시 120초라는 뜻은 아니다.

---

# 10. 요청이 들어오면 Google이 하는 일

요청을 받는 시점에는 최종 출력 토큰 수를 아직 알 수 없다.

Google은 다음 순서로 처리한다.

```text
1. 요청 수신

2. 입력 토큰과 예상 출력 토큰을 이용해
   예상 조정 토큰 계산

3. 현재 롤링 윈도우의 남은 처리량과 비교

4. 용량 안에 들어가면
   Provisioned Throughput으로 처리

5. 용량을 넘으면
   설정에 따라 Pay-as-you-go 또는 429 처리

6. 응답 완료 후 실제 출력 토큰 확인

7. 예상 사용량과 실제 사용량의 차이를 보정
```

따라서 다음 설명은 잘못됐다.

```text
응답에 20초가 걸림
→ 20초 동안 GSU가 쌓임
→ 쌓인 GSU로 요청을 처리
```

더 정확한 설명은 다음과 같다.

```text
요청이 들어옴
→ 현재 롤링 윈도우의 남은 용량으로
   예상 요청 크기를 수용할 수 있는지 판단
→ 응답 완료 후 실제 출력량으로 보정
```

Google은 요청 수신 시 예상 출력 크기로 수용 여부를 결정하고, 실제 응답 크기가 확인되면 차이를 할당량에 반영한다고 설명한다.

---

# 11. 현재 OCR 파이프라인: Gemini 3.1 Pro

현재 OCR은 다음 두 단계로 이루어진다.

```text
1. 스키마 초안 생성
2. 추출
```

두 단계 모두 `gemini-3.1-pro-preview`를 사용한다.

## 11.1 스키마 초안 생성

내부 실측값:

| 항목       |           토큰 |
| -------- | -----------: |
| 입력       |        3,868 |
| 출력·사고 토큰 | 7,039~10,057 |

조정 토큰:

```text
최소:
3,868 + 7,039 × 6
= 46,102

최대:
3,868 + 10,057 × 6
= 64,210
```

스키마 초안 호출 1회는 약 **46,102~64,210 조정 토큰**을 사용한다.

## 11.2 추출

내부 실측값:

| 항목       |          토큰 |
| -------- | ----------: |
| 입력       |       5,338 |
| 출력·사고 토큰 | 1,503~5,966 |

조정 토큰:

```text
최소:
5,338 + 1,503 × 6
= 14,356

최대:
5,338 + 5,966 × 6
= 41,134
```

추출 호출 1회는 약 **14,356~41,134 조정 토큰**을 사용한다.

## 11.3 문서 한 건의 OCR 전체

```text
스키마 초안 + 추출

최소:
46,102 + 14,356
= 60,458

최대:
64,210 + 41,134
= 105,344
```

문서 한 건을 OCR 처리할 때 약 **60,458~105,344 조정 토큰**을 사용한다.

---

# 12. OCR 문서 유입 속도별 필요 GSU

Gemini 3.1 Pro는 1 GSU당 초당 500 조정 토큰이다.

```text
필요 GSU
= 문서당 조정 토큰
× 초당 문서 유입량
÷ 500
```

| 문서 시작 속도  |           산식 결과 |    최소 구매량 |
| --------- | --------------: | --------: |
| 120초마다 1건 |   1.01~1.76 GSU |     2 GSU |
| 60초마다 1건  |   2.02~3.51 GSU |   3~4 GSU |
| 30초마다 1건  |   4.03~7.02 GSU |   5~8 GSU |
| 10초마다 1건  | 12.09~21.07 GSU | 13~22 GSU |

이 표에서 "60초마다 1건"은 문서 한 건의 응답시간이 60초라는 뜻이 아니다.

> 새로운 문서 처리가 평균 60초마다 한 번 시작된다는 뜻이다.

---

# 13. OCR 응답시간 35~46초의 해석

현재 실측 응답시간은 다음과 같다.

```text
스키마 초안: 15~20초
추출: 20~26초
```

완전히 순차 실행하면 문서 한 건을 완료하는 데 약 35~46초가 걸린다.

하지만 다음은 알 수 없다.

```text
스키마 초안 출력이 가장 많았을 때
실제 응답시간이 몇 초였는가

추출 출력이 가장 많았을 때
실제 응답시간이 몇 초였는가
```

토큰 범위와 응답시간 범위가 각각 존재하더라도 두 값의 대응 관계를 모르면 정확한 GSU를 계산할 수 없다.

따라서 다음처럼 독립적인 최대·최소값을 임의로 결합하는 것은 보수적인 추정일 뿐이다.

```text
가장 많은 토큰
÷ 가장 짧은 응답시간
```

정확한 계산을 위해서는 요청별로 다음 값을 같은 로그에 기록해야 한다.

```text
request_id
model
stage
request_started_at
request_completed_at
input_token_count
cached_input_token_count
output_response_token_count
output_reasoning_token_count
request_type
```

---

# 14. Gemini 3.5 Flash 전체 프롬프트 매핑

내부 실측값:

| 항목    |     토큰 |
| ----- | -----: |
| 입력    | 13,847 |
| 출력    |  1,690 |
| 실제 합계 | 15,537 |

Provisioned Throughput 조정 토큰:

```text
입력:
13,847 × 1
= 13,847

출력:
1,690 × 6
= 10,140

총 조정 토큰:
13,847 + 10,140
= 23,987
```

전체 프롬프트 매핑 1회는 약 **23,987 조정 토큰**을 사용한다.

Gemini 3.5 Flash는 1 GSU당 초당 675 조정 토큰이다.

| 매핑 요청 시작 속도 |    산식 결과 | 최소 구매량 |
| ----------- | -------: | -----: |
| 120초마다 1건   | 0.30 GSU |  1 GSU |
| 60초마다 1건    | 0.59 GSU |  1 GSU |
| 30초마다 1건    | 1.18 GSU |  2 GSU |
| 10초마다 1건    | 3.55 GSU |  4 GSU |

---

# 15. Gemini 3.5 Flash element 단위 매핑

AMPR spec 기준 내부 실측값:

```text
캐시 입력:
9,009토큰

호출당 평균 query:
355토큰

호출당 평균 output:
28토큰
```

캐시를 사용한 호출 1회의 평균 조정 토큰:

```text
캐시:
9,009 × 0.1
= 900.9

query:
355 × 1
= 355

output:
28 × 6
= 168

합계:
900.9 + 355 + 168
= 약 1,424 조정 토큰
```

element 하나마다 동일 캐시를 사용해 5회 병렬 호출한다.

```text
element 1개
= 1,424 × 5
= 약 7,120 조정 토큰
```

6개 element를 모두 각각 5회 호출한 내부 실측 기준 합계는 약 다음과 같다.

```text
6개 element × 5회 호출
= 약 42,682 조정 토큰
```

| 6개 element 묶음 시작 속도 |    산식 결과 | 최소 구매량 |
| ------------------- | -------: | -----: |
| 120초마다 1묶음          | 0.53 GSU |  1 GSU |
| 60초마다 1묶음           | 1.05 GSU |  2 GSU |
| 30초마다 1묶음           | 2.11 GSU |  3 GSU |
| 10초마다 1묶음           | 6.32 GSU |  7 GSU |

캐시 사용은 Pay-as-you-go 비용만 줄이는 것이 아니다.

Gemini 3.5 Flash에서는 캐시 입력 토큰이 Provisioned Throughput에서도 0.1배로 계산되므로 필요한 GSU 처리량도 줄어든다.

---

# 16. 여러 단계를 사용하는 경우의 계산

## 같은 모델을 사용하는 단계

스키마 초안과 추출은 모두 Gemini 3.1 Pro를 사용한다.

따라서 두 단계는 같은 Pro용 Provisioned Throughput 풀을 사용한다.

```text
Pro 초당 총 처리량
= 스키마 초안 조정 토큰 × 스키마 초안 QPS
+ 추출 조정 토큰 × 추출 QPS
```

문서마다 스키마 초안 1회와 추출 1회가 발생하고 안정 상태에서 호출 수가 같다면:

```text
Pro 초당 총 처리량
= 문서당 Pro 조정 토큰
× 초당 문서 시작 수
```

## 서로 다른 모델을 사용하는 단계

OCR은 Gemini 3.1 Pro, 매핑은 Gemini 3.5 Flash를 사용한다.

이 경우 GSU를 따로 계산해야 한다.

```text
Gemini 3.1 Pro 필요 GSU
= Pro 요청의 초당 조정 토큰 ÷ 500

Gemini 3.5 Flash 필요 GSU
= Flash 요청의 초당 조정 토큰 ÷ 675
```

Pro용 GSU에 남는 용량이 있어도 Flash 요청이 그 용량을 사용할 수 없다.

Provisioned Throughput 주문은 프로젝트, 모델, 모델 버전, 위치를 기준으로 구성된다.

---

# 17. 동시에 요청을 보내면 어떻게 되는가

동시에 요청 여러 개가 들어오면 Google은 각 요청의 예상 조정 토큰을 현재 사용 가능한 처리량과 비교한다.

예를 들어 현재 윈도우에 남은 처리량이 60,000 조정 토큰이고 다음 요청이 동시에 들어왔다고 가정한다.

```text
요청 A: 예상 30,000
요청 B: 예상 30,000
요청 C: 예상 30,000
```

A와 B가 먼저 용량을 사용하면 C는 남은 Provisioned Throughput을 초과할 수 있다.

이때 처리 방식은 요청 설정에 따라 달라진다.

---

# 18. 초과 트래픽 처리 방식

## 18.1 기본 설정

별도 헤더를 지정하지 않으면 Provisioned Throughput을 먼저 사용한다.

구매한 처리량을 초과하면 **요청 전체가 Pay-as-you-go로 넘어간다.**

```text
용량 안의 요청
→ dedicated

용량을 초과한 요청
→ spillover
→ Pay-as-you-go 과금
```

한 요청의 절반만 Provisioned Throughput으로 처리하고 나머지만 Pay-as-you-go로 보내는 방식이 아니다. 초과한 요청 전체가 spillover 처리된다.

## 18.2 Provisioned Throughput만 사용

HTTP 헤더:

```http
X-Vertex-AI-LLM-Request-Type: dedicated
```

구매한 용량을 초과하면 Pay-as-you-go로 넘어가지 않고 HTTP 429 오류가 발생한다.

적합한 경우:

```text
추가 과금을 차단해야 하는 경우
백엔드 큐가 있는 경우
429 재시도 정책을 운영할 수 있는 경우
```

## 18.3 Pay-as-you-go만 사용

HTTP 헤더:

```http
X-Vertex-AI-LLM-Request-Type: shared
```

Provisioned Throughput을 우회하고 처음부터 Pay-as-you-go로 처리한다.

적합한 경우:

```text
개발 환경
프롬프트 실험
부하 테스트용 별도 트래픽
운영 GSU를 소비하면 안 되는 작업
```

Google은 `dedicated`와 `shared` 헤더를 통해 요청별로 처리 방식을 제어하도록 제공한다.

---

# 19. 운영 정책 권장안

## 서비스 연속성이 가장 중요한 경우

```text
기본 동작 사용
→ GSU 우선
→ 초과분 Pay-as-you-go spillover
```

장점:

* 요청 실패를 줄일 수 있다.
* 예상보다 트래픽이 많아도 서비스가 계속된다.

단점:

* 추가 Pay-as-you-go 비용이 발생할 수 있다.

## 예산 통제가 가장 중요한 경우

```text
dedicated 사용
→ GSU 초과 시 429
→ 큐 또는 재시도
```

장점:

* 예상하지 못한 Pay-as-you-go 비용을 차단할 수 있다.

단점:

* 큐와 재시도 처리가 없으면 사용자 요청이 실패한다.

## 개발·실험 트래픽

```text
shared 사용
→ 운영 GSU 우회
```

운영 GSU 사용량과 실험용 트래픽을 분리할 수 있다.

---

# 20. 글로벌 GSU 가격

2026-07-28 Google 공식 가격 기준:

| 약정 기간 | 글로벌 GSU 1개 가격 | 약정 전체 비용 |
| ----- | ------------: | -------: |
| 1주    |      $1,200/주 |   $1,200 |
| 1개월   |      $2,700/월 |   $2,700 |
| 3개월   |      $2,400/월 |   $7,200 |
| 1년    |      $2,000/월 |  $24,000 |

비글로벌 엔드포인트는 다음과 같다.

| 약정 기간 | 비글로벌 GSU 1개 가격 |
| ----- | -------------: |
| 1주    |       $1,320/주 |
| 1개월   |       $2,970/월 |
| 3개월   |       $2,640/월 |
| 1년    |       $2,200/월 |

가격은 USD 기준이며, 실제 결제 통화는 Cloud Billing SKU에 따라 표시된다.

공식 가격:

* [Google Cloud Agent Platform 가격표](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing?hl=ko)

## 비용 예시

Gemini 3.1 Pro 4 GSU와 Gemini 3.5 Flash 1 GSU를 1개월 글로벌 약정으로 구매하면:

```text
Pro 4 GSU:
$2,700 × 4
= $10,800/월

Flash 1 GSU:
$2,700 × 1
= $2,700/월

전체:
$13,500/월
```

여기서 5 GSU를 하나의 공용 풀처럼 사용하는 것은 아니다.

```text
Pro 전용: 4 GSU
Flash 전용: 1 GSU
```

비용만 합산하면 5 GSU지만 처리량은 모델별로 분리된다.

---

# 21. Provisioned Throughput은 비용 할인 상품인가

Provisioned Throughput의 주목적은 토큰 단가를 할인받는 것이 아니다.

주요 목적은 다음과 같다.

```text
처리량 예약
피크 트래픽 대응
성능 예측 가능성 확보
중요 프로덕션 워크로드 보호
월별 비용 예측
```

사용량이 적거나 불규칙하면 Pay-as-you-go가 더 저렴할 수 있다.

Provisioned Throughput은 사용하지 않은 시간에도 약정 비용이 발생하기 때문이다.

따라서 다음 조건이 확인된 뒤 구매해야 한다.

```text
지속적으로 높은 트래픽이 있는가
공용 Pay-as-you-go 용량으로 서비스가 불안정한가
처리량을 반드시 보장해야 하는가
고정 비용이 사용량 기반 비용보다 합리적인가
```

---

# 22. 구매 전 측정해야 할 로그

정확한 GSU 계산을 위해 각 요청에 다음 정보를 저장한다.

| 필드                        | 설명                                  |
| ------------------------- | ----------------------------------- |
| `request_id`              | 요청 식별자                              |
| `model`                   | 실제 호출한 모델 ID                        |
| `stage`                   | draft-schema, extraction, mapping 등 |
| `request_started_at`      | 요청 시작 시각                            |
| `request_completed_at`    | 응답 완료 시각                            |
| `latency_ms`              | 응답시간                                |
| `input_tokens`            | 일반 입력 토큰                            |
| `cached_input_tokens`     | 캐시 적중 토큰                            |
| `output_response_tokens`  | 최종 응답 토큰                            |
| `output_reasoning_tokens` | 사고·추론 토큰                            |
| `adjusted_tokens`         | 소진율 적용 후 조정 토큰                      |
| `request_type`            | dedicated, spillover, shared        |
| `status_code`             | 200, 429 등                          |

특히 다음을 분리해야 한다.

```text
응답시간
요청 시작 속도
동시 실행 요청 수
조정 토큰
```

---

# 23. 권장 GSU 산정 절차

## 1단계: 모델별로 로그 분리

```text
Gemini 3.1 Pro
Gemini 3.5 Flash
```

서로 다른 모델을 한 번에 합산하지 않는다.

## 2단계: 요청별 조정 토큰 계산

```text
adjusted_tokens
= input_tokens × input_burndown
+ cached_tokens × cache_burndown
+ output_tokens × output_burndown
```

## 3단계: 피크 QPS 측정

평균 하루 호출 수만 보면 안 된다.

다음 값을 확인한다.

```text
피크 1분의 요청 시작 수
피크 5분의 요청 시작 수
동시에 시작된 최대 요청 수
단계별 QPS
```

## 4단계: 모델별 필요 GSU 계산

```text
Pro GSU
= Pro 초당 조정 토큰 ÷ 500

Flash GSU
= Flash 초당 조정 토큰 ÷ 675
```

## 5단계: 여유 용량 추가

운영 환경에서는 계산값과 정확히 동일한 GSU만 구매하면 출력 토큰 변동이나 순간 트래픽 증가에 취약하다.

내부 운영 권장 방식:

```text
계산된 GSU
+ 20~30% 여유 용량
```

20~30%는 Google 공식 의무 기준이 아니라 운영 안정성을 위한 내부 권장치다.

## 6단계: 실제 트래픽으로 검증

가능하면 다음 순서로 확인한다.

```text
Pay-as-you-go 부하 테스트
→ 요청당 조정 토큰 측정
→ 피크 QPS 측정
→ GSU 추정기와 자체 계산 비교
→ 단기 약정 검토
→ spillover·429·사용률 확인
```

Google Cloud 콘솔의 GSU 추정 도구는 Provisioned Throughput 주문 과정에서 사용할 수 있다.

---

# 24. 모니터링 지표

Cloud Monitoring에서는 다음 지표를 확인한다.

| 지표                           | 의미              |
| ---------------------------- | --------------- |
| `dedicated_gsu_limit`        | 구매한 전용 GSU 한도   |
| `dedicated_token_limit`      | 초당 전용 조정 토큰 한도  |
| `consumed_token_throughput`  | 소진율을 반영한 실제 처리량 |
| `tokens`                     | 입력·출력 토큰 분포     |
| `token_count`                | 누적 입력·출력 토큰 수   |
| `model_invocation_count`     | 모델 호출 횟수        |
| `model_invocation_latencies` | 전체 모델 호출 지연시간   |
| `first_token_latencies`      | 첫 토큰 반환까지 걸린 시간 |

모니터링 경로 접두사:

```text
aiplatform.googleapis.com/publisher/online_serving
```

예:

```text
aiplatform.googleapis.com/publisher/online_serving/consumed_token_throughput
```

요청 유형은 다음과 같이 분리된다.

| `request_type` | 의미                              |
| -------------- | ------------------------------- |
| `dedicated`    | Provisioned Throughput으로 처리     |
| `spillover`    | GSU 초과 후 Pay-as-you-go 처리       |
| `shared`       | 의도적으로 GSU를 우회해 Pay-as-you-go 처리 |

Google은 Provisioned Throughput 모니터링 기능을 현재 공개 프리뷰로 제공하고 있다.

---

# 25. 대시보드 사용률이 낮은데 spillover가 발생하는 이유

실제 할당량 검사는 밀리초 수준에서 이루어지며, 동적 롤링 윈도우와 비교된다.

반면 Cloud Monitoring 대시보드는 최소 1분 단위로 값을 평균화한다.

따라서 다음 상황이 가능하다.

```text
특정 1초에 요청이 대량 유입
→ 롤링 윈도우 한도 초과
→ spillover 또는 429 발생

하지만 해당 사용량을 1분 평균으로 표시
→ 대시보드 사용률은 70%로 보임
```

즉, 대시보드 평균이 100% 미만이라고 해서 특정 요청 시점에 처리량이 남아 있었다고 단정할 수 없다.

Google은 예상하지 못한 spillover나 429를 분석할 때 대시보드 범위를 12시간 이하로 줄여 1분 단위 데이터를 확인하고, dedicated·spillover·shared 트래픽을 모두 합쳐 보도록 안내한다.

---

# 26. 구매 시 주의사항

Provisioned Throughput은 약정 상품이다.

* 약정 중간에 임의로 취소할 수 없다.
* 구매한 GSU 수를 늘리는 것은 가능하다.
* 모델·모델 버전·리전 변경은 요청할 수 있지만 처리 시간이 필요할 수 있다.
* 주문 처리에는 용량 상황에 따라 몇 분에서 수 주가 걸릴 수 있다.
* 기본적으로 초과 사용량은 Pay-as-you-go로 청구된다.

또한 다음 기술적 제한을 확인해야 한다.

* Provisioned Throughput은 모델 별칭이 아니라 특정 모델 ID를 사용한 직접 호출을 요구한다.
* 일괄 예측 호출은 지원하지 않는다.
* 그라운딩 등 별도 도구의 할당량까지 보장하지 않는다.
* 다른 Agent Platform 제품 내부에서 발생하는 모델 호출까지 자동으로 보장하지 않을 수 있다.

---

# 27. 현재 프로젝트 기준 결론

현재 파이프라인은 크게 다음 두 모델을 사용한다.

```text
Gemini 3.1 Pro
- 스키마 초안 생성
- 추출

Gemini 3.5 Flash
- 전체 프롬프트 매핑
또는
- 캐시 기반 element 단위 5회 병렬 매핑
```

가장 중요한 병목은 Gemini 3.1 Pro OCR이다.

문서 한 건당 조정 토큰:

```text
Gemini 3.1 Pro OCR:
60,458~105,344

Gemini 3.5 Flash 전체 매핑:
23,987

Gemini 3.5 Flash element 6개 × 5회:
약 42,682
```

따라서 다음 값을 먼저 확정해야 한다.

```text
피크 시간에 새 문서가 몇 초마다 들어오는가
동시에 처리할 문서 수는 몇 개인가
전체 프롬프트 매핑과 element 매핑 중 무엇을 운영하는가
초과 요청을 Pay-as-you-go로 허용할 것인가
429와 큐잉 방식으로 제한할 것인가
```

롤링 윈도우의 정확한 길이는 사용자가 사전에 계산할 수 없다.

그러나 구매에 필요한 GSU는 다음 공식으로 계산할 수 있다.

```text
모델별 필요 GSU
= 모델별 요청당 조정 토큰
× 모델별 실제 QPS
÷ 모델별 1 GSU 처리량
```

---

# 28. 최종 요약

## Provisioned Throughput

```text
특정 Gemini 모델의 처리량을
고정 비용·고정 기간으로 예약하는 상품
```

## GSU

```text
특정 모델의 초당 조정 토큰 처리 능력을 나타내는 구매 단위
```

## 조정 토큰

```text
실제 입력·캐시·출력·추론 토큰에
모델별 소진율을 적용한 값
```

## 필요한 GSU

```text
필요 GSU
= 요청당 조정 토큰 × QPS
÷ GSU당 초당 처리량
```

## 응답시간

```text
사용자가 결과를 받을 때까지 걸린 시간

공식 GSU 계산식의 직접 변수는 아님
```

## 롤링 윈도우

```text
Google이 최근 일정 시간의 처리량을 검사하는 내부 구간

응답시간과 다름
사용자가 직접 정하지 않음
모델과 GSU 수에 따라 동적으로 바뀔 수 있음
```

## 초과 처리

```text
기본:
초과 요청 전체가 Pay-as-you-go spillover

dedicated:
초과 시 429

shared:
처음부터 Pay-as-you-go
```

---

# 29. 공식 참고 문서

1. [Provisioned Throughput 개요](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput?hl=ko)
   Provisioned Throughput의 정의와 권장 사용 사례

2. [Provisioned Throughput 요구사항 계산](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/measure-provisioned-throughput?hl=ko)
   조정 토큰, QPS, GSU 공식 계산 예시

3. [지원 모델 및 소진율](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/supported-models?hl=ko)
   모델별 GSU 처리량과 입력·캐시·출력 가중치

4. [Provisioned Throughput 사용](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/use-provisioned-throughput?hl=ko)
   롤링 윈도우, spillover, dedicated·shared 헤더, 모니터링

5. [Provisioned Throughput 구매](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/provisioned-throughput/purchase-provisioned-throughput?hl=ko)
   주문 절차, 약정 조건, 변경 및 취소 정책

6. [Google Cloud Agent Platform 가격표](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing?hl=ko)
   글로벌·비글로벌 GSU 약정 가격과 Pay-as-you-go 모델 가격
