---
type: Overview
title: AWS 기초
description: AWS의 기본 구성 요소(권한, 컴퓨팅, 네트워크)를 순서대로 공부하는 섹션의 범위, 학습 순서, 페이지 목록.
tags:
- aws
- iam
- ec2
- vpc
- overview
timestamp: '2026-12-03T00:00:00+09:00'
---

# 개요

AWS 서비스를 하나씩 쓰기 전에 알아야 할 기본 구성 요소를 단원 순서대로 정리하는 섹션이다. 특정 서비스의 운영 지식은 각 섹션에 있다: CloudWatch 관찰성은 [aws-cloudwatch/](/aws-cloudwatch/overview.md), EC2 한 대 운영 판단은 [server-operations/](/server-operations/overview.md).

## 학습 순서

| 단원 | 주제 | 페이지 | 상태 |
|---|---|---|---|
| 1 | IAM (권한) | [IAM 기초](/aws-basics/aws-iam-basics.md), [Policy·Group·Role](/aws-basics/iam-policy-group-role.md), [권한의 층](/aws-basics/iam-permission-layers.md) | 완료 |
| 2 | 컴퓨팅 (EC2 등) | [AWS 컴퓨팅 기초](/aws-basics/ec2-compute-basics.md) | 완료 |
| 3 | VPC (네트워크) | 서버가 어디에 놓이고 외부·다른 서버와 어떻게 통신하나 | 다음 |
| 나중 | Auto Scaling, Load Balancing, 컨테이너 오케스트레이션, 서버리스 | | 미정 |

## 페이지 목록

* [AWS IAM 기초: 계정·user·role·정책](/aws-basics/aws-iam-basics.md) - 권한은 계정이 아니라 IAM 신원에 붙는다, AssumeRole과 계정 간 이동.
* [IAM Policy·Group·Role: 셋이 각각 왜 있나](/aws-basics/iam-policy-group-role.md) - 세 개념이 각각 푸는 문제와 비교표.
* [AWS 권한의 층: SCP부터 앱 사용자까지](/aws-basics/iam-permission-layers.md) - SCP 상한선, 앱 role과 앱 사용자 권한의 구분.
* [AWS 컴퓨팅 기초: EC2 구성·생명주기·선택·비용](/aws-basics/ec2-compute-basics.md) - EC2를 이루는 부품, Stop·Terminate 때 RAM·EBS 데이터, 인스턴스 계열, 비용 지불 방식, EC2·Fargate·Lambda의 관리 책임 차이.
