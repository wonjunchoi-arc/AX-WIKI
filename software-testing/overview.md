---
type: Overview
title: 테스트와 CI
description: 테스트 코드가 실제 코드를 어떻게 검사하는지, TDD와 CI가 각각 무엇인지, 무엇을 잡고 무엇을 못 잡는지를 다루는 섹션의 범위와 페이지 목록.
tags:
- software-testing
- ci
- tdd
- overview
timestamp: '2026-12-01T00:00:00+09:00'
---

# 개요

`software-testing/`은 작은 API 서비스에 테스트와 CI(GitHub Actions)를 붙이면서 배운 것을 다룬다. 출발점은 "이미지를 빌드하기 전에 테스트를 돌리게 하자"는 작업이었다. 그 과정에서 "테스트 코드는 실제 코드가 아닌데 어떻게 실제 동작을 검사하나", "로컬에서 돌렸는데 왜 CI에서 또 돌리나" 같은 질문이 나왔다.

배포 흐름 전체(빌드, 배포, 상태 확인)는 [단일 서버 운영](/server-operations/overview.md) 섹션에 있다. 이 섹션은 그중 "들어가는 문"인 테스트와 CI만 다룬다.

# 페이지

처음 볼 때는 [학습 Q&A](/software-testing/learner-questions.md)의 "막힌 지점" 표부터 읽는다.

| 페이지 | 내용 |
|---|---|
| [테스트와 CI: 실제 코드를 어떻게 검사하나](/software-testing/tests-and-ci.md) | 테스트는 실제 코드를 부르는 별도 프로그램, 준비→실행→확인, 대역(가짜 부품), TDD 순서, 테스트 설계 원칙, CI가 로컬과 다른 세 가지, CI가 잡으려면 필요한 두 조건, 커버리지 |
| [학습 Q&A](/software-testing/learner-questions.md) | 공부하며 던진 질문 15개와 막힌 지점 |

# 앞으로 채울 주제

- 배포 뒤에야 드러나는 실수(예: 모델 ID 오타)를 어디서 잡나. 테스트·CI 밖의 장치(첫 job 실패, 알람)와 이어지는 부분
- `main` 보호 규칙(필수 검사)과 PR 테스트 결과로 머지를 막는 방법
