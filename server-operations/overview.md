---
type: Overview
title: 단일 서버 운영
description: 작은 AI API를 EC2 한 대에 Docker로 올려 운영할 때 알아야 할 것(업데이트, 데이터 보존, 상태 확인, 알람)을 다루는 섹션의 범위와 페이지 목록.
tags:
- server-operations
- ec2
- overview
timestamp: '2026-12-01T00:00:00+09:00'
---

# 개요

`server-operations/`는 EC2 한 대에 Docker compose로 API, worker, PostgreSQL을 올린 작은 AI 서비스를 운영할 때 필요한 지식을 다룬다. ECS나 Kubernetes 없이 서버 한 대로 충분한 규모를 전제로 한다.

관찰성(로그, 쿼리, 알람의 CloudWatch 구현)은 [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 섹션에 있다. 이 섹션은 그 밖의 운영 판단을 다룬다.

# 페이지

서버를 새로 올리거나 구조를 바꿀 때는 **[서버 배포 단계별 점검](/server-operations/deployment-lifecycle.md)부터** 본다. 나머지 페이지는 그 점검표의 단계를 자세히 보는 페이지다. 처음 다시 공부할 때는 [학습 Q&A](/server-operations/learner-questions.md)의 "막힌 지점"부터 읽는다.

| 페이지 | 내용 | 점검표의 단계 |
|---|---|---|
| [서버 배포 단계별 점검](/server-operations/deployment-lifecycle.md) | 0 요구사항 → 10 재검토까지 항목마다 규칙·이유·확인 방법과 함정 | 전체 |
| [상태 확인과 알람](/server-operations/health-checks-and-alerting.md) | 세 질문(`/health`·`/ready`·worker), 검사·기록·조치의 차이, 성공한 healthcheck 기록 빼기, 감시 네 층, 알람 원칙 | 3·7·8 |
| [OS 업데이트와 이미지 재빌드](/server-operations/os-and-image-patching.md) | 업데이트할 두 층(OS, 이미지), 교체하면 데이터가 사라지는 이유, 네 가지 방식과 고르는 질문 | 4·9 |
| [점검 사례: 한 EC2의 두 LLM 서비스](/server-operations/single-ec2-llm-service-case-study.md) | 점검표를 실제 서버에 적용한 결과, 직접 잰 근거, 다음 할 일 | 전체 |
| [학습 Q&A](/server-operations/learner-questions.md) | 공부하며 던진 질문 16개와 막힌 지점 | - |

# 앞으로 채울 주제

- 배포 이력 기록과 결과별 이미지 추적
- 장애 대응 runbook과 사후 분석 양식의 실제 예
