---
type: Guide
title: 'AWS 컴퓨팅 기초: EC2 구성·생명주기·선택·비용'
description: EC2 서버를 이루는 부품(AMI·인스턴스 타입·EBS·ENI·IAM role 등), Stop·Terminate 때 데이터가 어떻게 되는지, 인스턴스 계열과 비용 지불 방식, EC2·ECS·Fargate·Lambda의 관리 책임 차이를 정리.
tags:
- aws
- ec2
- compute
- ebs
- pricing
- lambda
- fargate
timestamp: '2026-12-03T00:00:00+09:00'
---

# AWS 컴퓨팅 기초: EC2 구성·생명주기·선택·비용

> [AWS 기초](/aws-basics/overview.md) 2단원. IAM에서 권한의 구조를 이해했던 것처럼, 컴퓨팅에서도 서버의 **구성**뿐 아니라 **생명주기, 실행 방식, 관리 책임**까지 이해하는 것이 목적이다.

## 1. EC2 서버의 구성 요소

```text
AWS 계정
 ├─ AMI (초기 OS·소프트웨어) ─┐
 ├─ Instance Type (CPU·RAM·GPU 사양) ─┴─▶ EC2 인스턴스
 │                                          ├ Application · Python · Docker
 │                                          ├ Operating System
 │                                          └ CPU · RAM · GPU(선택)
 └─ 인스턴스에 붙는 것: EBS(디스크) · IAM role(AWS 접근 권한) · ENI(네트워크 연결)
```

| 개념 | 역할 |
|---|---|
| EC2 | 가상 서버 |
| AMI | 서버의 초기 운영체제와 소프트웨어 이미지 |
| Instance Type | CPU, RAM, GPU 같은 하드웨어 사양 |
| EBS | 서버에 연결하는 디스크 |
| Snapshot | EBS 디스크 백업 |
| ENI | 서버의 가상 네트워크 인터페이스 |
| Key Pair | SSH 접속 등에 쓰는 인증 수단 |
| IAM Role | 서버가 쓸 AWS 권한 ([EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)) |
| User Data | 서버를 처음 켤 때 자동으로 실행하는 초기화 스크립트 |

* **AMI와 instance type은 서버를 만들 때의 재료**이고, EBS·ENI·IAM role은 **만든 서버에 붙는 것**이다. 그래서 같은 AMI로 사양만 다른 서버를 여러 대 만들 수 있다.
* Key Pair는 SSH용이다. 접속을 IAM 정책으로 관리하고 기록도 남기려면 Session Manager를 쓴다([서버 배포 단계별 점검](/server-operations/deployment-lifecycle.md) 2단계).

## 2. 서버의 생명주기

```text
        Pending (생성 중)
            │
            ▼
   ┌──── Running (실행 중) ────┐
   │ Stop        ▲ Start      │ Terminate
   ▼             │            ▼
 Stopped (중지) ─┘       Terminated (삭제)
```

EC2의 주요 상태만 단순화한 그림이다(Stopping, Shutting-down 같은 중간 상태는 뺐다).

| 행동 | 서버 | RAM 데이터 | EBS 데이터 |
|---|---|---|---|
| Reboot | 재부팅 | 초기화 | 유지 |
| Stop | 중지 | 초기화 | 유지 |
| Start | 다시 실행 | 새로 할당 | 유지 |
| Terminate | 삭제 | 소멸 | 볼륨의 삭제 설정에 따라 다름 |

* **Terminate 때 EBS:** 볼륨마다 "인스턴스 삭제 시 함께 삭제"(`DeleteOnTermination`) 설정이 있다. 기본값은 **root 볼륨은 삭제**이고, 나중에 따로 붙인 볼륨은 **유지**다. 그래서 데이터가 root 볼륨에 있으면 서버를 지우거나 새 서버로 교체할 때 함께 사라진다([OS 업데이트와 이미지 재빌드](/server-operations/os-and-image-patching.md)).
* **Stop 때 비용:** 일반적인 EBS 기반 EC2는 Stopped 상태에서 컴퓨팅 비용이 나가지 않는다. 하지만 EBS처럼 남아 있는 리소스에는 비용이 계속 든다.
* **EBS가 아닌 디스크:** 일부 타입에 붙는 instance store(서버에 직접 붙은 임시 디스크)는 EBS와 달리 Stop이나 Terminate 때 내용이 사라진다. 재부팅 때는 남는다.
* **Stop → Start하면 공인 IP가 바뀐다.** 보통 다른 물리 서버에서 다시 켜지기 때문이다. 고정 주소가 필요하면 Elastic IP를 붙인다.

## 3. 컴퓨팅 자원의 선택: 인스턴스 계열

모든 앱에 같은 서버를 쓰지 않는다. **워크로드의 특성에 맞춰 하드웨어를 고른다**는 개념만 이해하면 되고, 세부 타입을 외울 필요는 없다.

| 계열 | 특징 | 쓰는 곳 |
|---|---|---|
| T | 순간적인 CPU 사용량 증가에 대응(평소엔 낮게 쓰다가 잠깐 높게) | 개발·테스트 |
| M | CPU와 메모리의 균형 | 일반 백엔드 |
| C | CPU 연산 최적화 | 대량 연산, 데이터 처리 |
| R | 메모리 최적화 | 대용량 메모리 처리 |
| G | GPU 연산 | AI 추론, 그래픽 |
| P | 고성능 GPU 연산 | 딥러닝 학습 |
| I | 스토리지 I/O 최적화 | 고속 데이터 처리 |

## 4. 컴퓨팅 비용 지불 방식

| 방식 | 개념 | 맞는 상황 |
|---|---|---|
| On-Demand | 쓴 만큼 지불 | 개발, 실험 |
| Savings Plans | 1년·3년 동안 시간당 일정 사용 금액을 약정하고 할인 | 장기 운영 |
| Reserved Instances | 정해진 조건(인스턴스 타입·리전 등)의 사용을 약정하고 할인 | 계속 켜 두는 서버 |
| Spot Instances | AWS의 남는 컴퓨팅 자원을 싸게 사용 | 중단돼도 되는 AI 학습, 배치 처리 |

* **Spot은 AWS가 용량을 회수하면 중단된다.** 회수 2분 전에 알림이 온다. 그래서 중간 저장(체크포인트)을 하고 다시 시작할 수 있는 작업에만 쓴다.

## 5. EC2만 컴퓨팅 서비스인 것은 아니다

앱을 어떤 방식으로 실행하느냐에 따라 **누가 어디까지 관리하는지**가 달라진다.

| 층 | EC2 (가상 서버) | ECS + Fargate (관리형 컨테이너) | Lambda (서버리스 함수) |
|---|---|---|---|
| 애플리케이션 | 🔵 개발자 | 🔵 개발자 | 🔵 개발자 |
| 실행 환경¹ | 🔵 개발자 | 🔵 개발자 | 🟠 AWS |
| 운영체제 | 🔵 개발자 | 🟠 AWS | 🟠 AWS |
| 가상화 | 🟠 AWS | 🟠 AWS | 🟠 AWS |
| 물리 서버 | 🟠 AWS | 🟠 AWS | 🟠 AWS |

¹ Lambda 관리형 런타임 기준의 개념도다. 앱 코드, 의존성, 보안 설정 등은 Lambda에서도 여전히 개발자가 관리한다. Fargate에서는 실행 환경이 개발자가 만든 컨테이너 이미지 안에 있다.

| 서비스 | 실행 단위 | 특징 |
|---|---|---|
| EC2 | 가상 서버 | 서버를 직접 관리 |
| ECS | 컨테이너 | 컨테이너 실행과 오케스트레이션 |
| EKS | Kubernetes Pod | 관리형 Kubernetes |
| Fargate | 컨테이너 | 컨테이너를 돌릴 서버를 직접 관리하지 않음(ECS·EKS의 실행 방식) |
| Lambda | 함수 | 요청·이벤트가 올 때 실행 |
| AWS Batch | 배치 작업 | 대규모 작업의 스케줄링과 실행 |

컨테이너와 서버리스는 나중에 따로 자세히 다룬다. EC2 한 대 위 Docker compose와 ECS의 차이(상태 확인 실패 시 재시작 여부)는 [상태 확인과 알람](/server-operations/health-checks-and-alerting.md)에 있다.

## 6. 컴퓨팅 학습 체크리스트

- [ ] EC2 · AMI · Instance Type: 서버 생성과 구성
- [ ] EBS · Snapshot: 데이터 저장과 백업
- [ ] Lifecycle: 서버 시작 · 중지 · 삭제
- [ ] Key Pair · User Data: 서버 접속과 초기화
- [ ] IAM Role: 서버의 AWS 접근 권한
- [ ] Instance Family: 워크로드별 하드웨어 선택
- [ ] Pricing Model: 컴퓨팅 비용 구조
- [ ] EC2 · ECS · Fargate · Lambda: 실행 방식의 차이

Auto Scaling, Load Balancing, 컨테이너 오케스트레이션은 이 단원에서 다루지 않는다. 다음 단원은 **VPC(네트워크)**다. 서버를 어떻게 만드는지 알았으니, 그 서버가 어디에 놓이고 외부·다른 서버와 어떻게 통신하는지를 본다.

## 자주 하는 오해

* "서버를 Stop하면 데이터가 날아간다" → RAM 내용만 사라진다. EBS 데이터는 남는다(instance store는 예외).
* "서버를 지워도 디스크는 남는다" → root 볼륨은 기본 설정이 함께 삭제다. 남기려면 데이터를 따로 붙인 볼륨에 두거나 스냅샷을 찍는다.
* "Stop해 두면 비용이 0이다" → 컴퓨팅 비용만 멈춘다. EBS 같은 리소스 비용은 계속 나간다.
* "Stop → Start해도 주소는 그대로다" → 공인 IP가 바뀐다. 고정하려면 Elastic IP를 쓴다.
* "Lambda·Fargate면 관리할 게 없다" → OS와 그 아래는 AWS가 맡지만, 앱 코드·의존성·권한 설정은 여전히 개발자 몫이다.
