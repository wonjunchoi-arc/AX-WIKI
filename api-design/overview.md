---
type: Overview
title: API 설계
description: 시스템 간 계약을 설계하고, 안전하게 연동·변경·운영하기 위한 API 설계 지식 모음.
tags:
- api-design
- overview
- software-engineering
timestamp: '2026-07-23T00:00:00+09:00'
---

# 개요

`api-design/`은 특정 프레임워크나 제품의 사용법이 아니라, 시스템과 팀이 안정적으로 연결되기 위한 API 설계 원칙을 다룬다. 이 섹션의 첫 문서인 [API 설계 기초](/api-design/api-design-basics.md)는 OpenAPI 기반 명세, HTTP·리소스 설계, 비동기 작업, 오류·재시도, 보안, 호환성, 계약 테스트를 초보자 관점에서 연결한다. [비동기 작업 큐 선택 기준](/api-design/async-job-queue-selection.md)은 그 비동기 Job을 서버 내부에서 어떤 큐 기술로 구현할지를 다룬다.

# 페이지 목록

* [API 설계 기초: 명세(OpenAPI)부터 안전한 연동까지](api-design-basics.md) - API를 팀 간 계약으로 설계하는 전체 흐름과 실무 체크리스트.
* [비동기 작업 큐 선택 기준](async-job-queue-selection.md) - 인메모리 큐·PostgreSQL 큐·Redis 기반 큐·AWS SQS를 유실 허용 여부·트랜잭션 원자성·서비스 경계·작업 길이/빈도 순서로 선택하는 프레임워크와 비용 비교.
* [비동기 작업 큐 선택 사례](async-job-queue-case-study.md) - PDF·문서 AI 분석 프로젝트에 위 프레임워크를 적용해 PostgreSQL 큐 유지를 결정한 사례와 SQS·Redis로 이전할 구체적 시점.
