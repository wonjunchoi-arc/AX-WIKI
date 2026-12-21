---
type: Guide
title: 'AWS IAM 기초: 계정·user·role·정책'
description: AWS 권한이 계정이 아니라 IAM 신원(user·group·role)에 붙는다는 점, Organizations·계정·신원의 세 층, AssumeRole과 계정 간 이동을 초보자 관점에서 정리.
tags:
- aws
- iam
- security
- assume-role
timestamp: '2026-11-23T00:00:00+09:00'
---

# AWS IAM 기초: 계정·user·role·정책

> [AWS 기초](/aws-basics/overview.md) 1단원(IAM)의 출발점. 처음에는 [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 1단원의 배경지식으로, "서버가 CloudWatch에 로그를 넣으려면 권한이 필요하다"는 말을 정확히 이해하려고 정리했다.
>
> Policy·Group·Role이 각각 왜 있는지와 셋의 비교표는 [IAM Policy·Group·Role: 셋이 각각 왜 있나](/aws-basics/iam-policy-group-role.md)에 따로 정리했다.

## 1. AWS를 부르려면 "누구인지" 증명해야 한다

AWS API(모델 호출, 로그 넣기, 서버 만들기 등)는 요청마다 **자격 증명**(credentials, 일종의 출입증)으로 서명해야 한다. AWS는 그 출입증을 보고 두 가지를 판단한다.

1. 이 요청을 한 게 **누구인가**
2. 그 누구에게 이 일을 할 **권한이 있는가**

## 2. "계정"이라는 말이 두 가지를 가리킨다

한국어로 "계정"이라고 하면 서로 다른 두 가지가 섞인다.

| 우리가 "계정"이라고 부르는 것 | AWS 용어 | 비유 |
|---|---|---|
| 12자리 번호 | **AWS account** | 회사 |
| 콘솔에 로그인하는 아이디 | **IAM user** | 그 회사의 직원 |

* 관리자가 "내 로그인 계정을 만들어 줬다"는 것은 **같은 회사(AWS account) 안에 직원(IAM user)을 하나 추가**한 것이다. 새 AWS 계정이 생긴 게 아니다.
* 계정 하나에 IAM user와 role을 여러 개 만들 수 있고, 각각 붙은 정책이 다르므로 할 수 있는 일도 다르다.

## 3. 모든 리소스는 계정 하나에 속한다

EC2 서버, IAM role, ECR 저장소, log group 모두 반드시 **AWS 계정 하나에 속한다.** 그 계정이 주인이고 요금도 그 계정으로 청구된다. 이는 AWS 리소스 이름인 **ARN**에 드러난다.

```text
arn:aws:ec2:ap-northeast-2:111111111111:instance/i-0abc...
arn:aws:iam::111111111111:role/my-ec2-runtime            (IAM은 리전이 없음)
arn:aws:logs:ap-northeast-2:111111111111:log-group:/my-service-test/app-a
                └ 리전 ──────┘ └ 계정 ID ──┘
```

## 4. 권한은 세 층이고, 실제 권한은 IAM 신원에 붙는다

요청은 아래 세 층을 **모두** 통과해야 한다.

| 층 | 비유 | 내용 |
|---|---|---|
| **Organizations의 SCP** | 그룹(본사) 규정 | 하위 계정에 거는 **상한선**. 권한을 주지는 않고 막기만 한다 |
| **AWS 계정** | 회사 | 그 서비스를 쓸 수 있는 상태인가(모델 사용 활성화, 사용 한도, 청구) |
| **IAM user / group / role의 정책** | 직원 / 팀 / 직책 | **실제로 허락된 일** |

* "B 계정은 Bedrock을 쓸 수 있다"는 말은 **계정 층** 이야기다. 그 계정 안의 아무나 호출할 수 있다는 뜻이 아니다. 실제로 호출할 수 있는 것은 정책에 Bedrock 호출이 적힌 **특정 user·role**이다.
* **AWS Organizations**는 관리 계정(본사)이 하위 계정을 만들고 묶어서 관리하는 기능이다. 본사가 SCP로 "서울 리전 밖 금지" 같은 상한을 걸 수 있다. 하지만 SCP가 허용한다고 권한이 생기지는 않는다. 정책에도 있어야 한다.
* SCP와 IAM policy의 교집합, 앱 사용자 권한과의 구분은 [AWS 권한의 층](/aws-basics/iam-permission-layers.md)에 자세히 있다.

### 정책(policy)이 붙는 곳

| 대상 | 정책을 직접 붙이나 | 설명 |
|---|---|---|
| IAM user | ⭕ | 사람 한 명 |
| IAM group | ⭕ | user 묶음. 그룹에 붙이면 속한 user 모두에게 적용 |
| IAM role | ⭕ | 직책 |
| EC2 서버 같은 리소스 | ❌ | 신원이 아니라 물건이다. **role을 끼워 주고**, 정책은 그 role에 붙인다 |

정책은 "허용: 동작 이름, 대상: 리소스 ARN" 목록이다. 목록에 없는 일은 거부된다(AccessDenied).

```text
허용: logs:CreateLogStream, logs:PutLogEvents
대상: arn:aws:logs:ap-northeast-2:111111111111:log-group:/my-service-test/*:*
```

이와 별개로 **리소스 쪽에 붙어서 "누가 나를 쓸 수 있나"를 정하는 정책**도 있다(S3 버킷 정책, role의 trust policy 등). 이것은 출입 허용이지, 그 리소스가 무엇을 할 수 있는지를 정하는 것이 아니다.

## 5. user와 role의 차이

| | IAM user | IAM role |
|---|---|---|
| 비유 | 직원 한 명(사원증 고정) | 직책(필요할 때 맡았다가 내려놓음) |
| 출입증 | 장기 키. 교체 전까지 유효 | 임시 키. 몇 시간 뒤 만료 |
| 누가 쓰나 | 그 사람 | role의 **trust policy**에 적힌 대상(EC2 서비스, 다른 계정의 role, SSO 사용자 등) |

"role user"라는 것은 없다. 서버에는 장기 키를 두지 않고 role을 쓴다. 키가 유출될 걱정이 적기 때문이다.

## 6. 무언가를 "만든 주체"와 "그것이 쓰는 신원"은 다르다

같은 EC2 서버를 두고도 여러 신원이 각각 다른 일을 한다.

| 신원 | 하는 일 |
|---|---|
| 서버를 만든 사람(관리자 user 또는 SSO·CI/CD·Terraform 실행 환경의 role) | `ec2:RunInstances`를 호출해 **생성**하고 role을 붙여 줌 |
| 서버에 접속하는 사람(내 IAM user) | Session Manager 등으로 **접속** |
| **서버에 붙은 role** | 서버가 AWS를 **부를 때** 쓰는 신원 |

* 생성 주체는 **그 요청을 보낸 신원**이다. user일 수도, role일 수도 있다. 누가 만들었는지는 CloudTrail에서 확인할 수 있다.
* 생성이 끝나면 만든 사람의 권한은 서버와 상관없다. 서버는 **자기에게 붙은 role의 정책**대로만 일한다.
* role을 서버에 붙이려면 만드는 쪽에 `iam:PassRole` 권한이 있어야 한다. 권한이 약한 사람이 서버에 강한 role을 붙여 우회하는 것을 막는 장치다.

## 7. AssumeRole: 다른 직책을 맡기

role은 혼자서 쓸 수 없다. **이미 신원이 있는 누군가**가 "이 role을 맡겠다"고 요청해야 한다. 이 요청이 **AssumeRole**(`sts:AssumeRole`)이다.

```text
출발 신원(user, 다른 role, EC2 서버 등)
   │ AssumeRole 요청
   ▼
AWS: 대상 role의 trust policy에 이 신원이 적혀 있나?
   ▼ 있으면
대상 role의 임시 출입증 발급 → 그 role의 정책대로 일함
```

* 그래서 "role만 있으면 관리자 없이도 무엇이든 할 수 있다"는 말은 반만 맞다. role의 정책(무엇을 하나)과 trust(누가 맡나)를 정하는 것은 IAM 권한을 가진 관리자이고, 통제권은 그대로 관리자에게 있다.
* 관리자급 role의 trust를 넓게 열면, 그 role을 맡을 수 있는 사람이 사실상 관리자가 된다.
* Terraform 같은 도구는 받은 출입증이 user 것인지 role 것인지 구분하지 않는다. 할 수 있는지는 언제나 **그 신원의 정책에 적혀 있나**로 결정된다.

### 계정 간 AssumeRole: 열쇠 두 개

AssumeRole은 같은 Organizations 소속이 아니어도, 아예 다른 회사 계정끼리도 가능하다. 조건은 **양쪽의 허락**이다.

```text
🏢 계정 A (빌리는 쪽)                       🏢 계정 B (빌려주는 쪽)
🎫 서버 role                               🎫 invoker role
  정책: sts:AssumeRole 허용                  trust: "A의 서버 role은 와도 된다"
        (대상: B의 invoker role) ─ 🔑1 ─▶ ◀─ 🔑2 ─
```

* 🔑1과 🔑2 중 하나라도 없으면 거부된다.
* 양쪽 Organizations의 SCP는 이것을 **막을 수만** 있다(예: "조직 밖 role 맡기 금지").
* 외부 SaaS(모니터링 도구 등)를 연결할 때도 이 방식을 쓰며, 엉뚱한 고객이 role을 맡지 못하게 **External ID** 조건을 붙이는 것이 관례다.

### 기록과 청구는 출입증 주인의 계정으로 간다

| | 다른 계정의 모델 호출 | 서버의 CloudWatch 로그 전송 |
|---|---|---|
| 실제로 쓰는 신원 | B의 invoker role | A의 서버 role |
| 요금 청구 | 계정 B | 계정 A |
| 쌓이는 곳 | 계정 B | 계정 A |

**어느 계정의 출입증으로 불렀느냐가 기록 위치와 청구처를 정한다.**

## 자주 하는 오해

* "권한은 AWS 계정에 부여된다" → 계정은 서비스 사용 가능 상태와 한도를 정하는 층이다. 실제 권한은 **IAM user·group·role의 정책**에 붙는다.
* "EC2를 만든 사람이 곧 서버의 role이다" → 만든 신원과 서버에 붙은 role은 **별개**다.
* "EC2 서버에 정책을 붙인다" → 서버에는 role을 끼우고, **정책은 role에** 붙인다.
* "본사(상위 계정)가 권한을 준다" → SCP는 **상한선**일 뿐이다. 권한은 계정 안의 신원 정책이 준다.
