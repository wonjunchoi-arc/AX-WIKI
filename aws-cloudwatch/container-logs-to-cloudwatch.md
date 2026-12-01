---
type: Guide
title: 컨테이너 로그를 CloudWatch Logs로 보내기
description: 앱이 쓴 로그가 stdout/stderr와 Docker logging driver를 거쳐 CloudWatch Logs의 log group·stream·event로 저장되기까지의 경로와 설정 원칙.
tags:
- aws
- cloudwatch
- cloudwatch-logs
- docker
- logging
timestamp: '2026-11-23T00:00:00+09:00'
---

# 컨테이너 로그를 CloudWatch Logs로 보내기

> [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 1단원. 권한 쪽 배경은 [AWS IAM 기초](/aws-cloudwatch/aws-iam-basics.md)와 [EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)를 본다.

## 1. 앱은 파일에 쓰지 않는다: stdout과 stderr

프로그램이 실행되면 운영체제가 **출력 통로 두 개**를 처음부터 붙여 준다.

| 이름 | 번호 | 원래 용도 | Python에서 |
|---|---|---|---|
| **stdout** (표준 출력) | 1 | 프로그램의 결과물 | `print()` |
| **stderr** (표준 에러) | 2 | 진행 상황·경고·에러 등 결과물이 아닌 말 | `logging` (`basicConfig` 기본값) |

* 두 통로를 나눈 이유는 결과물과 잡담을 따로 받기 위해서다. `python export.py > result.csv`를 실행하면 결과(stdout)만 파일에 들어가고 진행 메시지(stderr)는 화면에 남는다.
* 이름에 error가 들어가 있지만 에러만 쓰는 곳은 아니다. Python `logging`은 INFO도 stderr에 쓴다.
* 터미널 화면은 두 통로를 섞어서 보여 준다. 셸에서 `>`는 1번, `2>`는 2번을 파일로 돌린다.
* **버퍼링**: stdout은 출력 대상이 터미널이 아니면 글자를 모아 뒀다가 한꺼번에 내보낸다. stderr는 바로 내보낸다. Docker 컨테이너 안은 터미널이 아니므로 `print` 출력이 늦게 보일 수 있다. Python 이미지에 `PYTHONUNBUFFERED=1`을 넣는 관례가 이 때문이다.

## 2. 출력은 Docker의 logging driver가 받는다

```text
앱 프로세스 ──stdout/stderr──▶ dockerd (호스트에서 도는 Docker 데몬)
                                  │ logging driver가 목적지를 정함
                                  ├─ json-file: 호스트 디스크의 JSON 파일
                                  └─ awslogs:   CloudWatch Logs로 HTTPS 전송(PutLogEvents)
```

* 앱은 출력 통로에 쓰기만 한다. 그 글자를 받아서 어디에 둘지는 **호스트의 dockerd**와 그 **logging driver**가 정한다.
* 따라서 CloudWatch로 보내려고 **앱 코드를 바꿀 필요가 없다.** compose의 `logging:` 설정만 바꾸면 된다.
* awslogs는 **push** 방식이다. CloudWatch가 서버에 와서 읽어 가지 않고, dockerd가 AWS API를 불러 밀어 넣는다. OpenTelemetry exporter가 span을 push하는 것과 같은 구조다.

### json-file 드라이버의 한계

흔히 쓰는 `driver: json-file` + `max-size: 10m` + `max-file: "3"` 설정은 다음과 같은 한계가 있다.

* 로그가 호스트 디스크의 `/var/lib/docker/containers/<컨테이너ID>/` 아래에만 있다. 보려면 서버에 접속해서 `docker logs`를 쳐야 한다.
* **컨테이너를 교체하면(배포·재생성) 그 로그 파일도 함께 지워진다.**
* 용량 상한(위 예에서는 30MB)을 넘으면 오래된 로그부터 사라진다.
* 여러 컨테이너, 여러 날에 걸친 집계를 할 수 없다.

## 3. CloudWatch Logs의 저장 단위: group ⊃ stream ⊃ event

| 단위 | 비유 | 하는 일 |
|---|---|---|
| **log group** | 폴더 | **규칙을 거는 단위**: 보관 기간, 접근 권한, 암호화 키. 규칙이 같아야 하는 로그끼리 묶는다(예: 서비스 스택별) |
| **log stream** | 폴더 안의 파일 | **줄이 섞이지 않게 하는 단위**: 쓰는 쪽(컨테이너)마다 하나 |
| **log event** | 파일 안의 한 줄 | 로그 한 줄 + 시각. 검색·집계 대상 |

```text
📁 /my-service-test/app-a            ← log group (보관 N일)
 ├─ 📄 worker (이번 배포 컨테이너)     ← log stream
 │    10:01:02  llm usage job=j1 op=mapping input=68002 output=812   ← log event
 │    10:01:09  job j1 done
 ├─ 📄 worker (지난 배포 컨테이너)     ← 컨테이너가 지워져도 로그는 남음
 └─ 📄 api
📁 /my-service-test/app-b            ← 다른 log group
```

* 검색은 **group 단위**로 고르면 그 안의 stream 전체를 한 번에 뒤진다. stream이 여러 개로 갈라져 있어도 "지난 2주 동안 worker 전체에서 op=mapping만"처럼 조회할 수 있다.
* 접근 권한을 다르게 하고 싶은 로그(예: 기밀 데이터 조각이 섞일 수 있는 서비스)는 group을 나눈다.

### 보관 기간(retention)

* log group에 "30일"처럼 정해 두면 그보다 오래된 event는 AWS가 자동으로 지운다.
* **정하지 않으면 기본값은 영구 보관이다.** 저장 용량만큼 매달 과금되므로, 잊고 두면 비용이 조용히 쌓인다.
* 정하는 기준은 세 가지다. 문제를 며칠 전까지 거슬러 조사해야 하는가, 기밀·개인정보가 섞인 로그를 오래 두는 위험, 비용. 로그에 프롬프트·응답 원문을 남길지(기록 범위) 결정한 뒤에 같이 정하는 것이 맞다.
* group은 앱이 자동 생성하게 두지 말고 **IaC(Terraform 등)로 미리 만들고 retention을 지정**하는 것이 좋다. 자동 생성하면 retention 없이 영구 보관 group이 생기기 쉽다.

## 4. awslogs 드라이버 설정에서 챙길 것

```yaml
x-cloudwatch-logging: &cloudwatch-logging
  driver: awslogs
  options:
    awslogs-region: ap-northeast-2
    awslogs-group: /my-service-test/app-a   # IaC로 미리 만든 group
    tag: "{{.Name}}/{{.ID}}"                # stream 이름 = 컨테이너 이름/짧은 ID
    mode: non-blocking
    max-buffer-size: 4m
```

* **권한은 컨테이너가 아니라 호스트에서 나온다.** 전송 주체가 dockerd이므로, 컨테이너 안에 둔 AWS 프로필·자격 증명은 쓰이지 않는다. 호스트(EC2)에 붙은 role로 전송하고, 로그도 그 role이 속한 계정에 쌓인다. 자세한 내용은 [EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)에 있다.
* 필요한 권한은 `logs:CreateLogStream`, `logs:PutLogEvents` 두 가지다. group을 IaC로 만들고 `awslogs-create-group`을 켜지 않으면(기본값 false) `logs:CreateLogGroup`은 필요 없다.
* **non-blocking 모드**: 기본값은 blocking이라 CloudWatch 전송이 막히면 앱이 출력하는 순간 멈춰 기다릴 수 있다. `mode: non-blocking`과 `max-buffer-size`를 주면 버퍼가 찼을 때 로그를 버리고 앱은 계속 돈다. OpenTelemetry BatchSpanProcessor의 큐 한도·drop과 같은 거래다. 모니터링 때문에 본 작업이 멈추면 안 되므로 non-blocking이 맞다.
* **stream 이름**: 기본값은 긴 컨테이너 ID다. 이 경우 배포로 컨테이너가 새로 만들어지면 새 stream이 생긴다. `tag: "{{.Name}}"`만 쓰면 재배포한 컨테이너가 이전과 **같은 stream에 이어 쓴다**. 이름과 ID를 같이 넣으면 읽기 쉽고 배포마다 구분된다.
* **한 줄 = 한 event**: Python traceback처럼 여러 줄짜리 출력은 event 여러 개로 쪼개진다. 로그를 한 줄 JSON으로 남기면 이 문제와 집계 문제가 함께 풀린다(2단원).
* **dual logging**: Docker 20.10부터는 awslogs 같은 원격 드라이버를 써도 로컬 캐시가 남아 `docker logs`가 계속 동작한다. 서버의 Docker 버전은 확인해야 한다.

## 자주 하는 오해

* "CloudWatch가 서버 로그를 읽어 간다" → 아니다. 서버 쪽(dockerd 또는 CloudWatch Agent)이 **push**한다.
* "로그를 보내려면 앱 코드를 고쳐야 한다" → logging driver만 바꾸면 된다. 앱 코드는 **로그의 모양**(구조화)을 바꿀 때 고친다.
* "컨테이너에 넣어 둔 AWS 설정으로 로그가 전송된다" → awslogs는 호스트의 dockerd가 보내므로 호스트 role을 쓴다.
