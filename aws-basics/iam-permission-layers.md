---
type: Guide
title: 'AWS 권한의 층: SCP부터 앱 사용자까지'
description: SCP는 계정의 권한 상한선이고 IAM policy는 신원의 실제 권한이며, 앱이 쓰는 IAM role과 앱 사용자의 권한은 별개라는 점을 정리. 조직 → 계정 → IAM 신원 → 애플리케이션 → 최종 사용자의 층을 나눠 본다.
tags:
- aws
- iam
- scp
- organizations
- authorization
- least-privilege
timestamp: '2026-12-03T00:00:00+09:00'
---

# AWS 권한의 층: SCP부터 앱 사용자까지

> [IAM Policy·Group·Role](/aws-basics/iam-policy-group-role.md)이 계정 **안의** 신원 이야기라면, 이 페이지는 그 **위**(조직의 SCP)와 **아래**(앱을 쓰는 사람의 권한)를 다룬다. 세 층을 섞지 않고 따로 이해하는 것이 목적이다.

## 1. SCP: 계정이 쓸 수 있는 최대 범위

SCP(Service Control Policy)는 AWS Organizations에서 **멤버 계정이 쓸 수 있는 권한의 상한선**을 거는 정책이다. 권한을 주지는 않고 막기만 한다.

```text
🏛️ Management 계정 (중앙 인프라 관리자)
   SCP: EC2·S3 제한 없음 / Bedrock 금지
        │ 계정 전체의 권한 범위를 제한
        ▼
🏢 계정 A (계정 관리자)
   👤 IAM user   policy: EC2 허용, Bedrock 허용
   🎫 IAM role   policy: S3 허용,  Bedrock 허용

   → user도 role도 Bedrock은 못 쓴다. SCP가 명시적으로 금지했기 때문이다.
   → user는 EC2, role은 S3를 쓸 수 있다. SCP도 막지 않고 IAM policy도 허용했기 때문이다.
```

### 권한이 결정되는 방식: 교집합

```text
최종 권한 = SCP(조직이 허용한 범위) ∩ IAM policy(신원에 부여된 범위)
```

| SCP | IAM policy | 결과 | 위 예시 |
|---|---|---|---|
| 허용 | 허용 | ✅ 가능 | user의 EC2, role의 S3 |
| 금지 | 허용 | ❌ 불가 | user·role의 Bedrock |
| 허용 | 없음 | ❌ 불가 | role의 EC2 |

**SCP가 허용하고, IAM policy도 허용한 것만** 할 수 있다. 어느 쪽이든 명시적 Deny가 있으면 Allow보다 우선해 거부된다.

이것은 다른 제한이 없다고 가정한 기본 구조다. 실제로는 permissions boundary, 리소스 쪽 정책(S3 버킷 정책 등), 세션 정책 같은 층이 더 끼어들 수 있다. 이 위키에서는 필요해질 때 다룬다.

### SCP와 IAM policy 비교

| 구분 | SCP | IAM policy |
|---|---|---|
| 관리 영역 | AWS Organizations | 각 AWS 계정의 IAM |
| 붙는 곳 | 조직 루트, OU, 멤버 계정 | user, group, role |
| 목적 | 최대 권한 범위 제한 | 구체적으로 할 수 있는 일 정의 |
| 권한을 주나 | ❌ 못 준다 | ⭕ 준다 |
| 명시적 Deny | Allow보다 우선 | Allow보다 우선 |

* SCP는 멤버 계정의 **root user에도 적용**된다. 계정 관리자라도 SCP가 막은 것은 못 한다.
* **Management 계정 자체에는 SCP가 적용되지 않는다.** 그래서 Management 계정에서는 일상 작업을 하지 않는 것이 관례다.

## 2. 앱이 쓰는 IAM role과 앱 사용자의 권한은 별개다

AWS에 배포한 앱(EC2·ECS·Lambda 위의 FastAPI 등)은 IAM role로 S3 같은 리소스에 접근한다. 하지만 **앱을 쓰는 사람에게 그 role이 부여되는 것은 아니다.** 사람은 앱에 접근하고, 앱이 자기 role로 AWS에 접근한다.

```text
👤 사용자 A (일반)      👤 사용자 B (관리자)      👤 사용자 C (미인증)
        └────────────────────┼────────────────────┘
                             ▼
① 앱의 인증·인가 (개발자가 코드로 구현)
   A: 조회 허용 / B: 조회·쓰기 / C: 접근 거부
                             ▼
🖥️ EC2 / ECS / Lambda (FastAPI 앱)
                             │ 앱이 자기 role 사용
                             ▼
② IAM role과 policy (AWS 권한 관리자가 설정)
   S3 읽기 ✅ / S3 쓰기 ✅ / S3 삭제 ❌
                             ▼
🪣 S3
```

| 구분 | ① 앱 권한 | ② AWS IAM 권한 |
|---|---|---|
| 관리 대상 | 서비스 이용자 | AWS에 접근하는 신원 |
| 핵심 질문 | 이 **사용자**가 무엇을 할 수 있나 | 이 **앱**이 AWS에서 무엇을 할 수 있나 |
| 설정 방법 | JWT, OAuth, RBAC 등 | IAM role, policy |
| 관리 주체 | 앱 개발자 | AWS 권한 관리자 |
| 제어 예시 | 본인 파일만 조회 | 특정 S3 버킷 읽기 |

### 잘못 설계하면: 사용자가 앱의 role을 빌려 쓰게 된다

AWS 입장에서는 모든 요청이 **앱의 role**이 보낸 것이다. 그래서 AWS는 "어느 사용자를 위해 부르는지"를 모른다. 사용자를 구분하는 일은 ①에서만 할 수 있다.

* 앱 role에 S3 **전체** 읽기 권한이 있고, 다운로드 API가 "이 파일이 요청한 사람의 것인가"를 확인하지 않는다고 하자. 그러면 사용자가 파일 이름만 바꿔서 **다른 사람의 파일**을 받을 수 있다. IAM은 아무것도 막아 주지 않는다. 앱 role에게는 허용된 요청이기 때문이다.
* 그래서 두 가지를 **모두** 해야 한다.
  * **앱:** 사용자 인증, 그리고 요청마다 사용자별 권한 검사
  * **IAM:** 앱에 필요한 최소 권한만 부여(Least Privilege). ①이 뚫려도 피해를 role 범위 안으로 줄인다.

서버에서 도는 코드가 곧 그 role이 된다는 위험은 [EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)에서 다룬다.

## 3. 전체 그림: 조직부터 최종 사용자까지

권한 관리 범위를 위에서 아래로 정리한 개념도다. 실제 요청이 처리되는 순서는 아니다.

| 층 | 무엇으로 | 하는 일 |
|---|---|---|
| AWS Organizations | SCP | 멤버 계정의 최대 권한 범위 제한 |
| AWS 계정 (계정 A, B) | | IAM 신원과 AWS 리소스를 소유·관리 |
| IAM user · group · role | IAM policy | 사람과 역할별 AWS 접근 권한 정의 |
| 애플리케이션 | EC2 · ECS · Lambda | IAM role로 AWS 리소스에 접근 |
| 앱 인가 | JWT · OAuth · RBAC | 서비스 이용자의 행동 권한 제어 |
| 최종 사용자 | | 앱이 허용한 기능만 사용 |

위 세 층(조직·계정·IAM)은 **AWS가** 검사하고, 아래 두 층(앱 인가·최종 사용자)은 **우리 코드가** 검사한다.

## 4. 개념 요약

| 개념 | 핵심 역할 |
|---|---|
| Organizations | 여러 AWS 계정을 묶어 관리 |
| 계정(Account) | 리소스와 IAM 신원의 관리 단위 |
| SCP | 계정의 권한 상한선 |
| IAM user | 개별 사용자 신원 |
| IAM group | 여러 user의 공통 권한 관리 |
| IAM role | 사람이나 서비스가 맡는 신원 |
| IAM policy | 리소스에 대한 행동 권한 정의 |
| Trust policy | 누가 그 role을 맡을 수 있는지 정의 |
| 앱 인가(Application Authorization) | 최종 사용자의 서비스 이용 권한 관리 |
| 최소 권한(Least Privilege) | 필요한 최소한의 권한만 주는 원칙 |

**AWS 권한은 조직 차원의 제한(SCP), IAM 신원별 권한(policy), 앱 안의 사용자 권한(인가)을 각각 따로 이해해야 한다.**

## 자주 하는 오해

* "SCP에서 허용하면 그 계정 사람들은 쓸 수 있다" → SCP는 상한선일 뿐이다. IAM policy에도 허용이 있어야 한다.
* "IAM policy에 허용했으니 쓸 수 있다" → SCP가 막으면 user도 role도, 그 계정의 root도 못 쓴다.
* "SCP는 모든 계정에 걸린다" → Management 계정에는 적용되지 않는다.
* "앱 사용자는 앱의 IAM role 권한을 가진다" → 사용자는 role을 받지 않는다. 앱이 role을 쓰고, 사용자가 무엇을 할 수 있는지는 앱 코드가 정한다.
* "IAM 권한을 좁혀 두면 앱 사용자끼리의 접근도 막힌다" → AWS는 어느 사용자를 위한 요청인지 모른다. 사용자 간 분리는 앱의 권한 검사로만 된다.
