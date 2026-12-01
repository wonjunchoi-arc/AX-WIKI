---
type: Guide
title: EC2 role과 IMDS, 그리고 서버 보안
description: EC2 서버가 instance profile로 role을 끼우고 IMDS에서 임시 출입증을 받는 방식, 서버에서 코드가 돌면 그 role이 된다는 위험, 접근 통제·최소 권한·IMDSv2·감사의 네 겹 방어.
tags:
- aws
- iam
- ec2
- imds
- security
timestamp: '2026-11-23T00:00:00+09:00'
---

# EC2 role과 IMDS, 그리고 서버 보안

> 배경: [AWS IAM 기초](/aws-cloudwatch/aws-iam-basics.md). 이 페이지는 "서버 안의 프로그램이 role의 권한을 **실제로 어떻게 손에 넣는가**"를 다룬다.

## 1. 호스트, 컨테이너, dockerd

* **호스트**: EC2 서버 그 자체. 리눅스 한 대다.
* **컨테이너**: 호스트 안에 칸막이를 쳐서 만든 작은 방. 방 안의 프로그램은 그 방에 넣어 준 파일과 설정만 본다.
* **dockerd**: 방들을 만들고 관리하는 프로그램. **어떤 방에도 들어가 있지 않고 호스트에서 직접 돈다.** 컨테이너 출력을 받아 logging driver로 넘기는 것도 dockerd다.

## 2. instance profile: 서버에 role을 끼우는 홀더

```text
🖥 EC2 서버
   └─ instance profile          ← role을 서버에 거는 명찰 홀더 (서버 하나에 role 하나)
        └─ 🎫 서버 Runtime Role
             └─ 📜 정책: 꼭 필요한 일만
```

* 서버의 권한을 바꾼다는 것은 서버를 건드리는 게 아니라 **role의 정책을 고친다**는 뜻이다.
* 여러 서버가 같은 role을 끼울 수 있어서, 정책 한 곳만 고치면 전부 바뀐다.

## 3. IMDS: 서버 안에서는 출입증이 "그냥 받아진다"

AWS는 서버 안에 **IMDS**(Instance Metadata Service)라는 특별한 주소 `169.254.169.254`를 열어 둔다. 서버 안의 프로그램이 여기에 물으면 **끼워 둔 role의 임시 출입증**을 준다.

```bash
# IMDSv2: 먼저 PUT으로 세션 토큰을 받고, 그 토큰으로 조회한다 (원리 예시)
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
        -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/<role 이름>
# → {"AccessKeyId": "ASIA...", "SecretAccessKey": "...", "Token": "...", "Expiration": "..."}
```

* 비밀번호를 묻지 않는다. **"이 서버 안에서 요청했다"는 사실 자체가 증명**이다.
* AWS SDK(boto3 등), AWS CLI, dockerd 모두 이 방식으로 출입증을 받는다.
* 출입증은 몇 시간 뒤 만료되지만, 서버 안에 있는 한 계속 새로 받을 수 있다.
* SDK 설정의 `credential_source = Ec2InstanceMetadata`는 "IMDS에서 받은 출입증을 출발 신원으로 써라"는 뜻이다. 여기에 `role_arn`을 함께 쓰면 그 출입증으로 다른 role을 AssumeRole한다. 이 설정은 **설정 파일을 읽는 프로그램(컨테이너 안의 SDK)에만** 적용되고, 호스트의 dockerd와는 관계없다.

## 4. 서버에서 코드가 돌면 그 role이 된다

위 원리 때문에 **서버 안에서 코드를 실행할 수 있으면 그 서버의 role이 할 수 있는 일을 전부 할 수 있다.** 위험한 경로는 사람의 접속만이 아니다.

| 경로 | 예 |
|---|---|
| 사람이 접속 | Session Manager, SSH |
| 앱 취약점 | 외부에 열린 API 컨테이너의 원격 코드 실행 버그 |
| 속은 요청(SSRF) | "이 URL 가져와 줘" 기능에 공격자가 `169.254.169.254`를 넣음. 2019년 Capital One 유출 사고가 이 방식 |
| 오염된 라이브러리 | 설치한 패키지에 악성 코드 |

컨테이너가 IMDS에 닿을 수 있는지는 **hop limit** 설정이 정한다. 값이 1이면 호스트 프로세스만 닿고, 2 이상이면 브리지 네트워크의 컨테이너도 닿는다. 컨테이너 안 SDK가 IMDS로 출입증을 받게 하려면 2가 필요하다. 그러면 **같은 호스트의 모든 컨테이너**(외부에 열린 API 컨테이너 포함)가 출입증을 받을 수 있게 된다.

## 5. 방어는 네 겹

1. **접근 통제: 들어오는 문을 좁힌다.** Session Manager를 쓰면 "이 서버에 접속해도 된다"는 것 자체가 IAM 정책(`ssm:StartSession`)으로 관리되고 접속 기록도 남는다. SSH 포트를 열고 키를 나눠 주는 방식보다 관리가 쉽다.
2. **최소 권한: 뚫려도 피해를 작게 한다.** 가장 중요한 방어다. 서버가 뚫린다고 가정하고 role에는 꼭 필요한 일만 적는다. 강한 권한이 필요하면 다른 계정의 좁은 role을 AssumeRole하게 해서 범위를 한 번 더 좁힌다.
3. **IMDSv2: 속은 요청을 막는다.** v1은 단순 GET 한 번으로 출입증이 나와 SSRF에 그대로 당했다. v2(`http_tokens = "required"`)는 PUT으로 토큰을 먼저 받아야 해서 보통의 "URL 가져오기" 버그로는 통과하기 어렵다.
4. **감사: 무슨 일이 있었는지 남긴다.** CloudTrail에 "이 role이 언제 무엇을 했나"가 기록된다.

### 최소 권한 적용 예: CloudWatch 로그 쓰기 권한

```text
허용: logs:CreateLogStream, logs:PutLogEvents      ← 쓰기만. 읽기·삭제는 주지 않음
대상: 우리 서비스의 log group만                      ← 다른 로그는 건드릴 수 없음
```

이렇게 해 두면 서버가 뚫려도 공격자는 "우리 group에 가짜 로그 쓰기" 이상을 할 수 없다. 기존 로그를 읽거나 지울 수 없다. 대신 **사람이 로그를 읽을 권한은 따로** 사람(개발자 IAM user 등)에게 줘야 한다.

## 자주 하는 오해

* "서버에 접속만 막으면 안전하다" → 앱 취약점·SSRF·오염된 패키지도 서버에서 코드를 돌리는 경로다. 그래서 최소 권한이 가장 중요하다.
* "컨테이너 안 AWS 설정이 서버 전체의 권한을 정한다" → 그 설정은 그것을 읽는 프로그램에만 적용된다. 호스트의 dockerd는 IMDS의 서버 role을 그대로 쓴다.
