---
type: Guide
title: 'Trace와 로그: 무엇이 다르고 언제 trace를 더하나'
description: OpenTelemetry trace(span)와 로그의 차이, 로그 없이 trace만 쓸 때의 손실, AWS에서 trace를 쓰는 현재 방식(X-Ray SDK 지원 종료, OTel, Transaction Search), 도입 시 주의점.
tags:
- aws
- cloudwatch
- opentelemetry
- x-ray
- tracing
timestamp: '2026-11-24T00:00:00+09:00'
---

# Trace와 로그: 무엇이 다르고 언제 trace를 더하나

> [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 5단원(선택).

## 용어

| 용어 | 뜻 |
|---|---|
| span | 일 하나의 시작~끝 기록 (막대 하나) |
| parent | 나를 부른 **바로 위** span 하나 |
| root span | 맨 위 span (parent 없음). 예: job |
| trace | root부터 모든 가지까지 **나무 전체** |

흔한 혼동: "큰 함수(job)를 trace로 둔다"가 아니라, 큰 함수는 **root span**이고 trace는 나무 전체의 이름이다.

## trace가 보여 주는 것

```text
job j2                               ├──────────────────────── 43초 ──┤
 ├─ extract_warmup                    ├─1.5초─┤
 ├─ extract (실행 1)                          ├────── 26초 ──────┤
 ├─ extract (실행 2)                          ├────────── 41초 ──────────┤
 └─ (대기)                                    ▒▒ 동시 호출 한도 대기
```

로그의 job 추적 쿼리(시간순 목록)로는 잘 안 보이지만 그림으로 바로 보이는 것: 동시에 돈 호출, 기다린 시간, 가장 오래 걸린 가지. 그리고 서비스 A → B → C를 **건너가는** 요청을 하나로 잇는 것(traceparent 전달).

## 로그와 span은 다른 길로, 다른 곳에 저장된다

```text
[로그]  앱 → stderr → dockerd(호스트, awslogs) → 우리 log group
[span]  앱 안 OTel 패키지가 모아 둠 → 앱이 직접 전송 → aws/spans log group + trace 화면
```

| | 로그 | span |
|---|---|---|
| 무엇이 남나 | 앱이 출력한 **모든 줄** | **감싼 구간**의 시작·끝·부모·속성 |
| 보내는 주체 | 호스트의 dockerd | 앱 안의 OTel 패키지 |
| 언제 보내나 | 줄을 찍는 즉시 | span이 **닫힐 때** |
| 앱이 죽으면 | 죽기 직전 줄까지 남음 | 못 보낸 span은 사라짐 |

같은 값(토큰, 지연)이 로그와 span에 겹쳐 들어가지만, 호출량이 적으면 비용 부담은 작다. 로그에 `trace_id`를 붙이면 둘을 오갈 수 있다.

## 로그 없이 span만으로는 부족하다

span 안에는 **span event**(그 시점의 메모, 예외 기록)를 붙일 수 있다. 그래도 빠지는 것이 있다.

1. **span 밖의 일**: 프로세스 시작, 설정 오류, 작업 대기 중 오류, 웹 요청 기록.
2. **끝나야 보인다**: 25분짜리 job은 25분간 아무것도 안 보이고, **멈춰서 끝나지 않는 job은 span이 영원히 안 온다.** 가장 알고 싶은 순간에 기록이 없다. 프로세스 전체를 감싸는 긴 span도 같은 이유로 안 된다.
3. **앱이 죽으면 버퍼째 사라진다.**
4. **앱에 달린 전송 경로**: 패키지·권한·네트워크가 모두 정상이어야 도착한다. 고장을 보는 도구가 고장에 약하다.
5. **표본 추출**: 양이 많으면 일부만 남기는 경우가 흔해 비용 합계 같은 숫자가 빠진다.
6. **라이브러리 로그**: SDK가 찍는 로그는 span에 자동으로 들어가지 않는다. 넣으려면 Python 로그를 OTel로 보내는 연결 장치가 필요한데, 그것은 결국 "로그를 OTel 길로 보내는 것"이다.

**정리**: 로그는 "무슨 일이 있었나"를 전부, 즉시 남기는 **바닥**이고, span은 "일들이 서로 어떻게 이어져 있었나"를 보여 주는 **구조**다. job → 호출 몇 개처럼 **얕은 나무가 한 서비스 안에서** 끝나면 로그의 job·op 필드만으로 관계가 충분히 표현되어 span은 "겹침·대기를 그림으로 보는" 편의에 가깝다. 여러 서비스를 건너는 추적이 필요해지면 span은 로그로 어려운 일을 해 준다. 로그 필드에 부모 번호·시작·끝을 넣어 흉내 낼 수는 있지만, 그것은 span을 손으로 다시 만드는 것이다.

## AWS에서 trace를 쓰는 현재 방식 (2026-11 기준)

* X-Ray 전용 SDK·daemon은 2026-02-25부터 유지보수 모드, **2027-02-25 지원 종료**. AWS는 **OpenTelemetry**로 옮기라고 권한다([X-Ray SDK·daemon 지원 종료 일정](https://docs.aws.amazon.com/xray/latest/devguide/xray-daemon-eos.html), [OTel 이전 안내](https://docs.aws.amazon.com/xray/latest/devguide/xray-sdk-migration.html)).
* **Transaction Search**를 켜면 span이 `aws/spans` log group에 저장되어 Logs Insights로도 검색할 수 있다.
* AWS 배포판(ADOT)은 수집기 없이 앱에서 CloudWatch OTLP 엔드포인트로 **직접** 보낼 수 있다. 서버 메모리가 빠듯해도 부담이 적다.
* CloudWatch에는 LLM span(`gen_ai.*` 속성)을 모아 보여 주는 생성형 AI 화면이 있다([AI agent 텔레메트리 보내기](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-send-ai-agent-telemetry.html)).

## 도입할 때 주의점

1. **자동 계측과 원문**: LLM 자동 계측은 프롬프트·응답 원문을 다룰 수 있다. 원문을 남기지 않기로 했다면 꺼져 있는지 확인한다([원문 기록 범위](/aws-cloudwatch/llm-call-log-design.md)).
2. **자동 계측 대상**: AWS 자동 계측은 주로 boto3 경유 Bedrock 호출을 잡는다. 다른 SDK(예: anthropic SDK)로 부르면 LLM span으로 안 잡힐 수 있으므로, 호출 경계에서 **직접 span**을 만든다. 로그의 `llm_call`을 찍는 자리와 같다.
3. **작업 큐를 건너는 문맥**: API가 job을 DB 큐에 넣고 worker가 꺼내는 구조라면, HTTP 헤더처럼 자동으로 이어지지 않는다. job 행에 `traceparent`를 저장하고 worker가 꺼내 이어야 한다.
4. **보내는 자격 증명**: span은 **앱이** 보내므로 앱 프로세스의 AWS 자격 증명을 쓴다. 컨테이너가 다른 계정 role로 갈아타는 프로필(예: 모델 호출용)을 기본으로 쓰면 span이 엉뚱한 계정으로 가거나 거부된다. span 전송에는 서버 role을 쓰도록 따로 설정한다([IAM 기초](/aws-cloudwatch/aws-iam-basics.md)의 "출입증 주인의 계정에 쌓인다").

## 언제 더하나

미리 스위치(꺼 둔 span 코드)를 만들어 두면 안 쓰는 코드가 검증 없이 남고, 인프라 작업(Transaction Search 켜기, trace 권한)은 어차피 그때 해야 한다. 로그가 흐르는 것을 확인한 뒤, **지표·알람 단계와 함께** 인프라 요청을 묶어 도입하는 것이 순서상 자연스럽다. 로그의 필드 설계와 문맥 구조를 그대로 재사용하므로 코드 작업은 서비스당 수십 줄 수준이다.
