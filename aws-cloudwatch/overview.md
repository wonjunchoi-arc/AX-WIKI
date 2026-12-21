---
type: Overview
title: AWS CloudWatch 관찰성
description: LLM 서비스의 호출 기록(토큰·지연·비용·실패)을 Langfuse·Phoenix 대신 AWS CloudWatch로 관찰하기 위한 학습 경로와 페이지 목록.
tags:
- aws
- cloudwatch
- observability
- overview
timestamp: '2026-11-24T00:00:00+09:00'
---

# 개요

`aws-cloudwatch/`는 LLM 서비스를 운영할 때 호출 단위 기록(어떤 작업이 어떤 모델을 불렀고, 토큰·캐시·지연·비용이 얼마였고, 재시도·폴백이 있었는지)을 **AWS CloudWatch만으로** 관찰하는 방법을 다룬다. Langfuse·Arize Phoenix 같은 LLM 전용 관찰 도구를 따로 띄우지 않고, 이미 쓰는 AWS 안에서 해결하려는 경우를 전제로 한다.

CloudWatch는 도구 하나가 아니라 여러 기능의 묶음이다. 그래서 순서를 정해 공부한다. 로그가 CloudWatch에 도착해야 나머지를 확인할 수 있으므로, **로그 수집 경로와 그 경로의 권한(IAM)**이 첫 단원이다.

# Phoenix 기능과 CloudWatch 기능 대응

| Phoenix에서 보던 것 | CloudWatch에서 쓰는 기능 |
|---|---|
| 호출마다 남는 기록(토큰·지연·모델) | **CloudWatch Logs**: 한 줄에 JSON 하나씩 남기는 구조화 로그 |
| UI에서 필터하고 집계하기 | **Logs Insights** 쿼리(`filter`, `stats`, `sort`) |
| 비용·캐시 적중 추이 그래프 | **Metrics**(EMF로 로그에서 생성)와 **Dashboards** |
| 이상할 때 알림 | **Alarms** |
| job → 호출 span 트리(워터폴) | **X-Ray / Transaction Search**(OpenTelemetry span 수신). 선택 사항 |

Phoenix에서 하던 일의 대부분은 "구조화 로그 + Logs Insights"로 해결된다. span 트리는 그다음 단계다.

# 학습 순서

0. 큰 그림: log group·log stream·log event와 위 대응표
1. **로그가 CloudWatch까지 가는 길**: 컨테이너 출력 → Docker logging driver → CloudWatch Logs, 그 경로의 IAM 권한, 보관 기간
2. **구조화 로그**: Python logging 구조, JSON 한 줄, 문맥 전달(ContextVar·Filter), 필드·비용·원문 기록 범위
3. **Logs Insights 쿼리**
4. **지표·알람·대시보드** (dimension 개수와 비용 함정 포함)
5. (선택) **trace**: OpenTelemetry → X-Ray, 로그와의 차이

2026-11-24 기준 1~5단원 설명을 마쳤다. 공부하며 막혔던 질문은 [학습 Q&A](/aws-cloudwatch/learner-questions.md)에 순서대로 모았다. 처음 다시 볼 때는 그 페이지부터 읽는다.

**로그가 바닥, trace는 위층**이다. 로그는 무슨 일이든 즉시 전부 남기고, trace는 감싼 구간들이 어떻게 이어졌는지를 그림으로 보여 준다. 한 서비스 안의 얕은 작업(job → 호출 몇 개)은 로그 필드만으로 관계가 충분히 표현된다.

# 페이지 목록

* [CloudWatch 학습 Q&A: 막혔던 질문과 답](/aws-cloudwatch/learner-questions.md) - 공부하며 던진 질문 33개를 순서대로, 막힌 지점(오개념·빠진 전제)과 풀어 준 설명과 함께.
* [컨테이너 로그를 CloudWatch Logs로 보내기](/aws-cloudwatch/container-logs-to-cloudwatch.md) - stdout/stderr, Docker logging driver(json-file vs awslogs), log group·stream·event, 보관 기간, non-blocking 모드.
* IAM 권한(계정·user·role·정책, Policy·Group·Role, SCP와 앱 권한)은 [AWS 기초](/aws-basics/overview.md) 섹션 1단원으로 옮겼다. 시작은 [AWS IAM 기초](/aws-basics/aws-iam-basics.md).
* [EC2 role과 IMDS, 그리고 서버 보안](/aws-cloudwatch/ec2-instance-role-and-imds.md) - 서버가 role 출입증을 받는 방법(IMDS), 서버에서 코드가 돌면 role이 된다는 점, 네 겹의 방어.
* [Python 구조화 로그: JSON 한 줄과 문맥 전달](/aws-cloudwatch/structured-logging-python.md) - logger·LogRecord·handler·formatter, JSON formatter, ContextVar와 handler Filter로 동시 실행 job의 문맥을 모든 로그에 붙이기.
* [LLM 호출 로그 설계: 필드·비용·원문 기록 범위](/aws-cloudwatch/llm-call-log-design.md) - 한 호출 = 한 줄 원칙, `llm_call` 필드, 비용 계산 시점, 원문을 남길 때의 이득과 위험.
* [Logs Insights: 쌓인 로그에 질문하기](/aws-cloudwatch/logs-insights-queries.md) - 파이프 문법, op별 비용·캐시 적중률·job 추적 쿼리 예시.
* [CloudWatch 지표·알람·대시보드](/aws-cloudwatch/metrics-alarms-dashboards.md) - metric filter·EMF, dimension 비용 함정, 저트래픽 알람 설정, 시작 세트.
* [Trace와 로그: 무엇이 다르고 언제 trace를 더하나](/aws-cloudwatch/traces-vs-logs.md) - span과 로그의 저장 경로 차이, trace만으로 부족한 이유, X-Ray SDK 지원 종료와 OTel, 도입 주의점.
* [여러 계정의 CloudWatch: 계정마다 따로 있는 창고와 하나로 보기](/aws-cloudwatch/multi-account-cloudwatch.md) - CloudWatch는 계정·리전마다 따로 있다는 점, 서버 계정과 모델 계정에 각각 쌓이는 것, 앱 로그가 대신하는 범위, 두 계정을 한 화면에서 보는 방법.
* [CloudWatch Logs 도입 사례: 한 EC2의 두 LLM 서비스](/aws-cloudwatch/cloudwatch-logs-setup-case-study.md) - docker compose로 운영하는 두 스택에 적용하는 결정 사항(보존 90일, 원문 없음), Terraform·compose 초안, 관리자 요청, 0~5단계 구현 계획.
* [사용자 선택 피드백으로 추천 품질 측정하기](/llm-judge/user-choice-feedback-data.md) - (llm-judge 섹션) 로그가 아닌 DB에 둘 데이터: 추천 기록과 사용자 선택의 짝.
