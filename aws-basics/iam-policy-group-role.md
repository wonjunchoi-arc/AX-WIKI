---
type: Guide
title: 'IAM Policy·Group·Role: 셋이 각각 왜 있나'
description: Policy는 권한 규칙, Group은 여러 user에게 권한을 한 번에 주는 묶음, Role은 사람이나 서버가 필요할 때 맡는 신원이라는 점을 "왜 필요한가" 순서로 정리하고 비교표와 한 장 그림으로 묶은 페이지.
tags:
- aws
- iam
- policy
- group
- role
- assume-role
timestamp: '2026-12-03T00:00:00+09:00'
---

# IAM Policy·Group·Role: 셋이 각각 왜 있나

> [AWS IAM 기초](/aws-basics/aws-iam-basics.md)가 "권한이 어디에 붙고 AssumeRole이 어떻게 동작하나"를 다룬다면, 이 페이지는 **Policy, Group, Role이 각각 무슨 문제를 풀려고 있는가**를 순서대로 정리한다. AssumeRole의 동작 원리는 기초 페이지의 5절과 7절을 따른다.

## 한 장 그림

![AWS IAM 핵심 개념 한 장 정리](/aws-basics/images/iam-overview.png)

**그림을 읽을 때 주의할 점** (그림 자체는 고치지 않았다):

* **`AssumeRoleB` 정책의 화살표 방향이 틀렸다.** 그림에서는 "Role에 권한 부여" 화살표가 Role로 들어간다. 하지만 "계정 B의 role을 맡아도 된다"(`sts:AssumeRole`)는 권한은 **맡으러 가는 쪽, 즉 계정 A의 user(또는 그 user가 속한 group)** 에 붙는다. role 쪽에 붙는 것은 그 role의 permissions policy(맡은 뒤 할 수 있는 일)와 trust policy(누가 맡을 수 있나)다.
* **DataReaderRole이 두 계정에 다 그려져 있다.** 계정 간 접근이라면 role은 **빌려주는 계정(B)에만** 있다. 계정 A 안의 Role 상자는 "같은 계정 안에서 맡는 role"의 예로만 읽는다.
* 원본 그림의 개인 이메일과 계정 번호는 `my-iam-user`, 계정 A·B로 가렸다.

## 1. Policy: 무엇을 할 수 있는가

Policy는 **어떤 작업을 허용하거나 거부하는지 적은 문서(JSON)** 다. 스스로 무언가를 실행하지는 않는다.

| Policy | 내용 | 허용하는 작업 |
|---|---|---|
| Policy A | S3 조회 | 파일 읽기, 파일 목록 조회 |
| Policy B | EC2 관리 | 서버 생성, 서버 종료 |
| Policy C | RDS 조회 | DB 인스턴스 조회, DB 상태 확인 |

이 문서를 IAM user에 직접 붙이면 그 user가 권한을 갖는다.

```text
Policy A (S3 조회) ─┐
                    ├─▶ 내 IAM user: S3 조회 + EC2 관리 가능
Policy B (EC2 관리) ─┘
```

**그러면 user에게 policy만 붙이면 되는데 group은 왜 필요할까?**

## 2. Group: 여러 user의 권한을 한 번에 관리

AI 엔지니어 10명, 백엔드 엔지니어 20명이 있다고 하자. 30명에게 policy를 하나씩 붙이면 관리하기 어렵다. 그래서 group을 만든다.

| | AI Engineer Group | Backend Group |
|---|---|---|
| 붙은 policy | S3 조회, Bedrock 사용, GPU 서버 관리 | EC2 관리, RDS 관리, ECS 배포 |
| 속한 user | 나, AI 개발자 A, AI 개발자 B | 백엔드 개발자 A, B, C |

* 새 AI 엔지니어가 들어오면 AI Engineer Group에 **넣기만** 하면 된다.
* group에 policy를 하나 더 붙이면 그 group의 **모든 user**에게 바로 적용된다.
* group에는 **IAM user만** 들어갈 수 있다. role이나 다른 group은 넣을 수 없다.

즉 group은 **여러 user를 묶어 공통 권한을 편하게 관리하는 수단**이다. group 자체는 로그인하거나 무언가를 호출하는 신원이 아니다.

**그러면 role은 왜 필요할까?**

## 3. Role: 필요할 때 다른 신원으로 작업하기

평소에는 계정 A에서 일하지만, 가끔 계정 B의 데이터를 조회해야 한다고 하자. 계정 B에 내 IAM user를 새로 만드는 대신, 계정 B에 권한을 가진 **role**을 만들어 두고 필요할 때 맡는다.

```text
🏢 계정 A                                   🏢 계정 B
👤 내 IAM user                              🎫 DataReader role
   평소 권한: EC2 조회·S3 조회·AI 모델 개발      Trust policy: "계정 A의 지정된 user는 맡아도 된다"  🔑2
   + sts:AssumeRole 허용 (대상: B의 role) 🔑1    Permissions policy: 계정 B의 S3 데이터 조회
          │
          └── AssumeRole(역할 전환) ──▶ 임시 인증 정보 발급 → DataReader role의 권한으로 작업
```

* role에는 policy가 두 종류 붙는다. **trust policy**는 "누가 이 role을 맡을 수 있나", **permissions policy**는 "이 role로 무엇을 할 수 있나"다.
* 계정 간이면 **열쇠가 두 개** 필요하다. 계정 B role의 trust policy(🔑2)만으로는 부족하고, 계정 A의 user에게도 `sts:AssumeRole` 허용(🔑1)이 있어야 한다. 자세한 내용은 [AWS IAM 기초 7절](/aws-basics/aws-iam-basics.md)을 본다.
* role을 맡으면 **임시 인증 정보**를 받는다. 몇 시간 뒤 만료된다.
* role은 다른 계정에 갈 때만 쓰는 것이 아니다. **같은 계정 안에서도** 쓴다(4절).

## 4. Group과 Role의 결정적 차이: 신원을 유지하나, 바꾸나

평소에는 AI 엔지니어로 일하지만 가끔 인프라 관리를 해야 한다고 하자. 관리 업무를 할 때 Infrastructure role로 전환한다. (아래는 가상의 policy를 적용한 예시다.)

| 작업 | 평소 IAM user | Infrastructure role로 전환 후 |
|---|---|---|
| AI 모델 실행 | ✅ 가능 | ❌ 불가능 |
| 학습 데이터 조회 | ✅ 가능 | ❌ 불가능 |
| 서버 생성 | ❌ 불가능 | ✅ 가능 |
| 네트워크 설정 변경 | ❌ 불가능 | ✅ 가능 |
| IAM 사용자 관리 | ❌ 불가능 | ✅ 가능 |

**role을 맡으면 내 권한에 role 권한이 더해지는 것이 아니라, 그 세션 동안은 role의 권한만으로 일한다.** 그래서 role로 전환한 상태에서는 평소에 되던 AI 모델 실행도 안 된다. 다시 하려면 role에서 빠져나와 원래 신원으로 돌아간다.

| | Group | Role |
|---|---|---|
| 신원 | 내 user 신원을 **그대로 유지** | 다른 신원을 **임시로 맡음** |
| 권한 | group의 공통 권한이 내 권한에 **합쳐짐** | 맡은 동안 role의 권한**만** 씀 |

## 5. Role은 사람뿐 아니라 서버도 쓴다

EC2에 올린 Python 앱이 S3 데이터를 읽어야 한다고 하자.

```text
🖥️ EC2 서버 (Python 앱 실행 중)
     │ role 사용
     ▼
🎫 IAM role: EC2DataAccess
     Trust policy: EC2 서비스가 맡을 수 있음
     Permissions policy: S3 읽기
     │ 임시 인증 정보로 접근
     ▼
🪣 S3 (데이터 읽기)
```

* 서버에 IAM user의 비밀번호나 Access Key를 저장하지 않아도 된다. 키가 유출될 걱정이 적다.
* group은 IAM user만 들어갈 수 있지만, **role은 사람·애플리케이션·AWS 서비스 모두** 맡을 수 있다.
* 서버가 role의 임시 인증 정보를 받는 방법(instance profile, IMDS)은 [EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)에 있다.

## 6. 세 개념 비교

| 구분 | Policy | Group | Role |
|---|---|---|---|
| 본질 | 권한 규칙 | user 집합 | 맡을 수 있는 신원 |
| 존재 목적 | 권한 정의 | 공통 권한 관리 | 임시 권한 사용 |
| policy를 붙일 수 있나 | 해당 없음 | 가능 | 가능 |
| 여러 사람이 쓰나 | 여러 곳에 재사용 | 여러 user가 가입 | 여러 신원이 맡을 수 있음 |
| 서버에서 쓰나 | 신원이 아니라 직접 못 씀 | 불가능 | 가능 |
| 다른 계정 접근 | 권한 정의에 쓰임 | 직접 전환 불가 | 가능 |
| 권한이 적용되는 때 | 신원에 붙어 요청을 평가할 때 | group에 속해 있는 동안 | role을 맡았을 때 |

## 7. 한 줄로 정리

**Policy는 권한을 정의하려고, Group은 여러 사람에게 권한을 편하게 주려고, Role은 사람이나 시스템이 다른 신원의 권한을 임시로 쓰려고 있다.**

> 기억법: **Policy** = 권한 규칙 / **User** = 로그인 주체 / **Group** = user 묶음 / **Role** = 필요할 때 맡는 신원

이 셋의 **위**(조직의 SCP)와 **아래**(앱 사용자의 권한)는 [AWS 권한의 층: SCP부터 앱 사용자까지](/aws-basics/iam-permission-layers.md)에서 이어진다.

## 자주 하는 오해

* "policy가 작업을 한다" → policy는 허용·거부를 적은 **문서**다. 작업하는 것은 그 policy가 붙은 user나 role이다.
* "role을 맡으면 내 권한에 role 권한이 더해진다" → 맡은 동안은 **role의 권한만** 쓴다. 평소 권한은 role에서 나와야 다시 쓸 수 있다.
* "group에 들어가면 다른 계정에 갈 수 있다" → group은 같은 계정 안 user에게 권한을 묶어 줄 뿐, 신원을 바꾸지 않는다. 다른 계정에 가려면 그 계정의 role을 맡는다.
* "계정 간 role은 상대 계정 trust policy만 있으면 된다" → 맡으러 가는 쪽에도 `sts:AssumeRole` 허용이 있어야 한다. 열쇠는 두 개다.
* "서버도 group에 넣으면 된다" → group에는 IAM user만 들어간다. 서버는 **role**을 쓴다.
