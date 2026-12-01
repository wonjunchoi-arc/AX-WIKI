---
type: Guide
title: '서버 배포 단계별 점검: 요구사항에서 재검토까지'
description: 작은 서비스를 서버에 올릴 때 0 요구사항 → 1 플랫폼 → 2 서버·권한 → 3 앱 성질 → 4 데이터 → 5 배포 → 6 관찰 → 7 알림 → 8 복구 → 9 유지보수 → 10 재검토 순서로, 항목마다 규칙·이유·확인 방법과 모르면 틀리게 구현하는 함정을 정리한 점검표.
tags:
- server-operations
- deployment
- checklist
- reliability
- ec2
timestamp: '2026-12-01T00:00:00+09:00'
---

# 서버 배포 단계별 점검

> 서버를 새로 올리거나 구조를 바꿀 때 이 순서대로 점검한다. 각 항목은 **규칙 / 왜 / 어떻게 확인하나** 세 칸이다. **함정**에는 모르면 실제로 틀리게 구현하는 것만 넣었다. 실제 서버에 적용한 결과는 [한 EC2의 두 LLM 서비스 점검 사례](/server-operations/single-ec2-llm-service-case-study.md)에 있다.

```text
0. 요구사항 정하기      ← 여기서 정한 값이 뒤의 모든 선택을 결정
1. 실행 플랫폼 고르기
2. 서버·네트워크·권한 기초
3. 앱을 운영 가능하게 만들기
4. 데이터 다루기
5. 배포 파이프라인
6. 관찰: 기록 남기기
7. 감지·알림: 사람이 알게 하기
8. 복구: 되살리기
9. 유지보수: 계속 건강하게
10. 재검토: 구조를 바꿀 때인가
```

## 0. 요구사항 정하기

**목적**: "얼마나 멈춰도 되고, 얼마나 잃어도 되나"를 먼저 정한다. 이 값이 없으면 플랫폼, 백업, 알람 기준을 정할 근거가 없고 "다 중요하니 다 한다"가 된다. 작은 팀은 그걸 감당하지 못한다.

| 정할 값 | 뜻 | 어떻게 정하나 |
|---|---|---|
| **SLO** (서비스 목표) | 사용자 입장에서 지킬 목표 1~2개 | 사용자가 실제로 겪는 것으로 정한다(성공률, 소요 시간). 예: "한 주 동안 job의 99%가 1분 안에 성공" |
| **RTO** (복구 시간) | 멈추면 언제까지 되살려야 하나 | 사용자가 기다릴 수 있는 시간 |
| **RPO** (데이터 손실 허용) | 사고 시 몇 시간치까지 잃어도 되나 | 데이터가 원본인지, 다른 곳에도 있는지 |
| **대응자** | 누가, 언제 대응하나 | 이름과 시간대를 적는다 |

**경우에 따라**

| 상황 | 기준 |
|---|---|
| 내부 테스트, 사용자가 개발팀 | RTO 반나절, 알림은 메일이나 Slack 채널 |
| 고객이 직접 쓰는 운영 | RTO 수십 분, 즉시 호출, 대응 순번 |
| 데이터가 이 서버에만 있음(원본) | RPO 짧게 → 백업, 담당자, 복원 시험 |
| 데이터가 다른 곳에도 있음(임시) | RPO 길게 → 백업 대신 "다시 만드는 절차"를 문서로 |

## 1. 실행 플랫폼 고르기

**목적**: 운영 일을 누가 하는지 정한다. 플랫폼은 운영 일을 **대신해 주기도 하고 새로 만들기도** 한다. 둘을 비교해서 고른다.

| 플랫폼 | 대신해 주는 일 | 새로 생기는 일 | 맞는 경우 |
|---|---|---|---|
| **단일 VM + Docker Compose** | 없음 | 없음. 대신 재시작·패치·백업·감시를 전부 직접 | 작은 팀, 서버 한 대로 충분, 잠깐 멈춰도 됨 |
| **PaaS** (Render, Fly.io, Railway 등) | 배포, 재시작, TLS, 일부 감시 | 플랫폼 제약 안에서 설계, 다른 클라우드와 연결 | 인프라 인력이 없고 AWS에 묶일 필요가 없음 |
| **ECS + Fargate** | 서버 관리와 패치, unhealthy task 교체 | task 정의, 로드밸런서, DB를 서버 밖으로(RDS) | AWS 안에서 운영 일을 줄이고 싶음 |
| **관리형 Kubernetes** (EKS 등) | 컨트롤 플레인 | 버전 업그레이드, 클러스터 구성 요소 관리, 플랫폼 설계 | 서비스와 팀이 많고 전담 인력이 있음 |

2026-11 기준 AWS 컨테이너 선택 가이드는 "오케스트레이터 고르기(ECS는 운영 부담이 적음, EKS)"부터 시작한다. App Runner는 신규 고객을 받지 않고 ECS Express Mode로 안내한다.

**판단 질문** (순서대로)

1. 지금 사람이 직접 하는 운영 일 중 **실제로 자주 아픈 것**이 무엇인가?
2. 새 플랫폼이 그 일을 **대신해 주나?**
3. 대신 **새로 생기는 일**(이전 작업, 학습, 업그레이드)이 그보다 작은가?

트래픽은 판단 기준이 아니다. 서버 한 대도 생각보다 많은 일을 처리하고, LLM 서비스처럼 외부 API를 기다리는 일이 대부분이면 병목은 서버가 아니라 외부 한도다. 바꿀 시점은 [10단계](#10-재검토-구조를-바꿀-때인가)의 신호로 판단한다.

## 2. 서버·네트워크·권한 기초

**목적**: 서버를 다시 만들 수 있게 하고, 뚫려도 피해를 줄인다.

| 규칙 | 왜 | 어떻게 확인하나 |
|---|---|---|
| 인프라를 코드로 (Terraform 등) | 서버가 날아가도 같은 서버를 다시 만든다 | `terraform plan`에 예상 밖의 변경이 없는지 |
| SSH 대신 Session Manager | 열린 포트를 줄이고 접속 기록을 남긴다 | 보안 그룹에 22번 포트가 없는지 |
| 보안 그룹 최소화 | 필요한 포트만 연다 | 인바운드 규칙 목록 |
| 서버 role 최소 권한 | 서버가 뚫려도 할 수 있는 일을 줄인다 | role 정책에 필요 없는 읽기·삭제 권한이 없는지 |
| 비밀값은 서버 밖에 | 이미지나 repo에 key가 남지 않게 | `git grep`으로 key 패턴 검색 |
| 컨테이너가 서버 role을 받는 범위 | IMDS hop limit이 2면 **같은 서버의 모든 컨테이너**가 서버 role을 받는다 | EC2 메타데이터 옵션의 hop limit ([EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)) |

**경우에 따라**: 외부에 공개하는 API라면 앞에 로드밸런서나 리버스 프록시를 두고 TLS를 거기서 처리한다. 내부 전용이면 보안 그룹에서 호출하는 쪽 IP만 연다.

## 3. 앱을 운영 가능하게 만들기

**목적**: 어떤 플랫폼에서든 앱이 갖춰야 할 성질이다. 이게 없으면 플랫폼이 좋아도 복구가 안 된다. 근거는 Twelve-Factor App과 probe 설계 원칙이다.

| 규칙 | 왜 | 어떻게 확인하나 |
|---|---|---|
| 설정은 환경 변수로 | 같은 이미지를 테스트와 운영에 쓴다 | 이미지 안에 환경별 값이 없는지 |
| 로그는 stdout/stderr로만 | 저장과 전송은 인프라가 한다 | 앱이 로그 파일을 직접 쓰지 않는지 |
| 상태는 DB나 큐에 | 프로세스가 언제 죽어도 일을 잃지 않는다 | worker를 job 도중 강제 종료 → job이 다시 처리되는지 |
| 정상 종료 시간 | 처리 중인 일을 끝내고 죽는다 | 종료 유예 시간 > job 제한 시간 |
| `/health`: 살아 있나 | **의존성은 보지 않는다.** DB가 끊겼다고 앱을 재시작해도 DB는 그대로라 재시작만 반복된다 | DB를 끊어도 `/health`가 200인지 |
| `/ready`: 받을 준비 | 의존성(DB, 설정)을 본다. 배포 후 확인에 쓴다 | DB를 끊으면 503인지 |
| worker 상태 신호 | worker는 HTTP가 없어 위 두 가지로 볼 수 없다 | heartbeat ([상태 확인과 알람](/server-operations/health-checks-and-alerting.md)) |
| 외부 호출의 시간 제한과 재시도 | 외부 API가 느려도 전체가 멈추지 않게 | timeout, 재시도 횟수, 동시 호출 한도 설정값 |
| 같은 job을 두 번 처리해도 안전 | 재처리는 반드시 일어난다 | 같은 job을 두 번 돌려 결과가 겹치거나 깨지지 않는지 |

## 4. 데이터 다루기

**목적**: 잃으면 안 되는 데이터를 지키고, 쌓이기만 하는 데이터를 정리한다.

**먼저 답할 질문**: 이 서버의 데이터는 **원본**인가, **임시**인가? 테이블마다 따로 답한다. 같은 DB 안에서도 job 결과는 임시이고 사용자가 등록한 자료는 원본일 수 있다.

| 규칙 | 왜 | 어떻게 확인하나 |
|---|---|---|
| 데이터마다 원본/임시 구분 | 백업 여부가 여기서 갈린다 | 테이블별로 "다른 시스템에도 있나" 표 작성 |
| 원본이면 자동 백업 | 서버 디스크가 날아가면 같은 서버의 DB도 날아간다 | 백업 파일이 매일 생기고 크기가 0이 아닌지 |
| 원본이면 백업 담당자 | 담당자가 없으면 아무도 복원을 시험하지 않는다 | 문서에 이름이 있나 |
| 원본이면 정기 복원 시험 | 만들기만 한 백업은 복원될지 모른다 | 분기마다 빈 DB에 복원해 행 수를 비교 |
| 임시면 "다시 만드는 절차"를 문서로 | 백업 없이도 복구 방법이 정해져 있어야 한다 | runbook에 절차가 있나 |
| 보관 기한(TTL)과 정리 작업 | 정리하지 않으면 테이블과 디스크가 끝없이 커진다 | 가장 오래된 행의 날짜, 테이블 크기 추이 |
| 데이터가 OS와 같은 디스크에 있는지 | 서버를 교체하면 root 디스크와 함께 지워진다 | [OS 업데이트와 이미지 재빌드](/server-operations/os-and-image-patching.md) 4~5절 |

**함정**

- ☐ **백업 실패 알림이 실제로 도착하는지** 일부러 한 번 실패시켜 확인한다. 실패 알림 메일이 스팸 차단에 걸리면 백업이 몇 달 동안 실패해도 아무도 모른다.
- ☐ **DB 버전을 올린 뒤에는 백업 파일 크기를 확인하고 한 번 복원**한다. 백업 도구 버전이 DB 버전과 맞지 않으면 오류 없이 빈 파일이 만들어질 수 있다.
- ☐ **위험한 수작업(DB 직접 수정, 대량 삭제) 전에는 스냅샷부터** 찍는다. 자동 백업은 하루 전 것일 수 있다.
- ☐ **설정에 TTL 값이 있다고 정리 작업이 있는 것은 아니다.** 삭제 코드가 실제로 그 값을 쓰는지 확인한다.

**경우에 따라**: 데이터가 임시면 DB를 같은 서버 컨테이너에 둬도 된다. 원본이면 백업을 갖추거나 관리형 DB(RDS)로 뺀다. 선택지 비교는 [OS 업데이트와 이미지 재빌드](/server-operations/os-and-image-patching.md) 5절(A~D)에 있다.

## 5. 배포 파이프라인

**목적**: 바꿀 때 깨지지 않게, 깨지면 바로 되돌리게 한다.

| 규칙 | 왜 | 어떻게 확인하나 |
|---|---|---|
| 테스트를 통과한 코드만 이미지로 | 깨진 코드가 서버에 가지 않게 | 빌드 워크플로에 테스트 단계가 있나 |
| 바뀌지 않는 태그 (commit SHA) | 무엇이 배포됐는지 정확히 알고 되돌린다 | 서버의 배포 기록에 SHA가 있나 |
| 배포 중 요청 차단 또는 전환 | 반쯤 바뀐 상태로 요청을 받지 않게 | 배포 중 요청이 503인지 |
| DB 마이그레이션을 먼저 | 새 코드가 기대하는 스키마 | migrate가 성공해야 api·worker가 뜨는지 |
| 새 버전이 준비됐는지 확인 후 열기 | 실패한 배포를 바로 알아챈다 | `/ready`를 기다리고, 실패하면 멈추는지 |
| 실패하면 이전 버전으로 | 빠른 복구 | 이전 이미지가 서버에 남아 있나 |
| 설정 파일 변경은 따로 챙기기 | 이미지만 바꾸는 배포는 compose 같은 설정 변경을 놓친다 | 설정을 바꾼 변경에 "설정 교체 필요" 표시 |
| worker는 처리 중인 job을 고려 | 배포 중 job이 끊긴다 | 배포 중 진행 중이던 job이 결국 완료되는지 |

**경우에 따라: 무중단이 필요한가**

| 상황 | 방법 |
|---|---|
| 잠깐 멈춰도 됨 | maintenance 모드로 짧게 멈춘다 |
| 단일 서버에서 무중단 | 리버스 프록시 뒤에 새 버전을 띄우고 준비되면 트래픽을 전환 |
| 무중단 + 서버 장애에도 견딤 | 서버 2대 이상 + 로드밸런서. 이때가 ECS를 검토할 시점 |

## 6. 관찰: 기록 남기기

**목적**: 문제가 생겼을 때 무슨 일이 있었는지 볼 수 있게 한다. CloudWatch로 구현하는 방법은 [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md)에 있다.

| 규칙 | 왜 | 어떻게 확인하나 |
|---|---|---|
| 로그를 서버 밖으로 | 서버가 죽거나 날아가도 원인을 본다 | 서버를 재시작해도 이전 로그가 보이나 |
| 구조화 로그 (JSON 한 줄) | 쿼리로 집계한다 | 쿼리에서 필드로 필터되나 |
| 핵심 작업 단위 기록 | 지연, 트래픽, 오류, 포화를 단위별로 본다 | 한 job의 모든 호출을 job id로 찾을 수 있나 |
| 서버 메모리·디스크 지표 | **EC2 기본 지표에는 메모리와 디스크 사용량이 없다** | CloudWatch에 `mem_used_percent`, `disk_used_percent`가 있나 (CloudWatch agent 필요) |
| 잡음 줄이기 | 정보 없는 줄이 실제 기록을 가린다 | 기록 중 healthcheck 비율 ([상태 확인과 알람](/server-operations/health-checks-and-alerting.md) 3절) |
| 원문은 남기지 않기 | 개인정보와 고객 데이터 보호 | 로그에 프롬프트·응답 본문이 없는지 |

**함정**

- ☐ **오류 처리 경로에서도 요청·응답 본문을 로그에 남기지 않는다.** 정상 경로만 조심하고 오류 페이지나 예외 처리에서 본문 전체를 찍으면, 원문이 새어 나가고 오류가 몰릴 때 분당 수 GB가 쌓여 디스크까지 찬다.
- ☐ **로그를 서버 디스크에 남긴다면 크기 제한을 건다.** Docker 기본 로그 드라이버(json-file)의 기본값은 **무제한**이다.

**경우에 따라**: trace는 서비스가 여러 개이고 호출 단계가 깊을 때 가치가 크다. job → 호출 몇 개 수준이면 로그 필드로 충분하다([Trace와 로그](/aws-cloudwatch/traces-vs-logs.md)).

## 7. 감지·알림: 사람이 알게 하기

**목적**: 멈추거나 나빠지면 사용자가 알려 주기 전에 사람이 **먼저** 알게 한다. 원칙과 설정은 [상태 확인과 알람](/server-operations/health-checks-and-alerting.md)에 자세히 있다.

| 알람 | 잡는 장면 | 어떻게 만드나 |
|---|---|---|
| **① 바깥 감시** | 서버 전체 다운. **로그조차 남지 않는 장애** | Route 53 health check가 `/ready`를 주기적으로 호출 |
| **② worker heartbeat** | worker가 멈췄는데 api는 정상처럼 보임 | worker가 1분마다 대기열 상태를 지표로 전송 → 신호가 끊기면 알람 |
| **③ 자원** | 디스크나 메모리가 차서 서비스가 함께 멈춤 | CloudWatch agent 지표 → 디스크 80%, 메모리 90% 등 |
| **④ 증상** | 실패율 증가, 지연 증가 | 로그에서 지표를 만들어 SLO 기준으로 |
| **받는 사람과 할 일** | 알람이 울려도 아무도 대응하지 않음 | 알람 메시지에 채널과 runbook 링크 |

**함정**

- ☐ **heartbeat 알람은 누락 데이터 처리를 `breaching`으로** 설정한다. 기본값(`missing`)이면 worker가 멈춰 숫자가 안 올 때 알람이 "데이터 부족" 상태가 되어 **알림이 오지 않는다.**
- ☐ **바깥 감시가 서버에 들어올 수 있게** 보안 그룹을 연다. 막혀 있으면 서버가 멀쩡해도 계속 "다운" 알람이 울린다.
- ☐ **알람을 만든 뒤 한 번 일부러 울려 본다**(예: worker를 잠시 멈춤). 알림이 실제로 오는지는 울려 봐야 안다.

**경우에 따라**: 테스트 단계는 ①②③과 메일·Slack 채널. 운영은 ①~④ 전부와 즉시 호출, 대응 순번.

## 8. 복구: 되살리기

**목적**: 사람이 개입하지 않아도 되는 건 자동으로, 나머지는 절차대로 되살린다.

| 장애 | 규칙 | 어떻게 확인하나 |
|---|---|---|
| 프로세스가 죽음 | 재시작 정책 (`restart: unless-stopped`) | 컨테이너 프로세스를 강제 종료 → 다시 뜨는지 |
| 프로세스가 **멈춤** (unhealthy) | **Docker는 unhealthy만으로는 재시작하지 않는다.** 사람이 재시작하거나 자동 재시작 수단을 둔다 | `docker ps`에 `(unhealthy)`가 보이나 |
| job 도중 worker가 죽음 | 임대가 만료되면 대기열로 되돌림 | 3단계 확인과 같음 |
| AWS 하드웨어 고장 | EC2 간단 자동 복구. 지원 타입은 기본으로 켜져 있다. RAM 내용은 잃고 OS가 재부팅된다 | `aws ec2 describe-instances`의 `MaintenanceOptions.AutoRecovery`가 `default`인지 |
| 디스크·DB 손상 | 4단계에서 정한 대로 (백업 복원 또는 다시 만드는 절차) | 복원 시험 |
| 나쁜 배포 | 이전 이미지로 되돌리기 | 5단계 |
| 처음 겪는 장애 | runbook과 사후 분석 | 아래 |

**함정**

- ☐ **unhealthy 자동 재시작 도구(autoheal 등)는 Docker 소켓, 즉 서버 root 권한을 컨테이너에 넘겨야** 동작한다. 그 컨테이너가 뚫리면 서버 전체가 넘어간다. 쓴다면 필요한 명령만 통과시키는 소켓 프록시와 함께 쓴다. 부담스러우면 **알람 + 사람 재시작**으로 충분하다.

**사람이 할 일**

- **runbook**: 알람마다 "① 접속 → ② 확인 명령 → ③ 조치 → ④ 정상 확인 → 안 되면 연락할 사람"
- **비난 없는 사후 분석**: 장애마다 짧게 "무슨 일, 영향, 어떻게 알았나, 원인, 다음에 할 일". "누가 실수했나"가 아니라 "왜 실수가 가능했나"를 쓴다. 몇 번 쌓이면 그게 runbook이 된다.

## 9. 유지보수: 계속 건강하게

**목적**: 시간이 지나며 쌓이는 위험(보안 결함, 디스크, 비용)을 정기적으로 치운다.

| 규칙 | 왜 | 어떻게 확인하나 |
|---|---|---|
| OS 보안 패치 주기와 담당자 | 알려진 보안 결함이 쌓인다. Amazon Linux 2023은 저장소가 버전에 고정돼 손대지 않으면 새 수정이 안 들어온다 | `dnf check-release-update`. 방식 선택은 [OS 업데이트와 이미지 재빌드](/server-operations/os-and-image-patching.md) |
| 이미지 재빌드 주기 | OS 업데이트는 컨테이너 안 라이브러리를 고치지 않는다 | 마지막 이미지 빌드 날짜 |
| 디스크 정리 | 이미지가 배포마다 쌓인다 | `df -h`, `docker system df` |
| 비용과 한도 점검 | 사용량이 늘면 비용과 외부 한도가 먼저 문제가 된다 | 주간 비용 합계, 계정 한도 대비 사용량 |
| 복원 시험 (원본 데이터일 때) | 4단계 | 4단계 |

**함정**

- ☐ **급하게 디스크를 정리할 때 볼륨 삭제 명령을 쓰지 않는다.** `docker system prune`과 `docker image prune -a`는 이름 있는 볼륨(DB 데이터)을 지우지 않는다. `docker volume prune --all`은 **DB 데이터까지 지운다.**
- ☐ **패치는 재부팅을 전제로** job이 없는 시간에 한다. 재부팅 뒤 모든 스택이 healthy로 돌아오는지 확인한다.

## 10. 재검토: 구조를 바꿀 때인가

**목적**: 구조 변경은 "남들이 쓰니까"가 아니라 **측정된 신호**로 결정한다. 6단계 지표가 있어야 이 판단을 할 수 있다.

| 바꿀 신호 | 어떻게 알아채나 | 그때 검토할 것 |
|---|---|---|
| 운영 일이 사람 손을 너무 먹음 | 한 달 동안 배포·장애 대응에 쓴 시간, 수동 재시작 횟수(사후 분석 기록) | ECS/Fargate로 재시작과 패치를 맡기기 |
| 서버 자원이 부족함 | 메모리 사용률 상시 80% 이상, OOM 발생, 동시 처리 대기 증가 | 먼저 서버를 키우고, 그다음 여러 대 |
| 무중단과 서버 장애 내성이 요구됨 | 운영 전환, SLO의 가용성 목표 | 서버 2대 이상 + 로드밸런서 |
| 여러 팀이 따로 배포해야 함 | 배포를 서로 기다리는 일이 생김 | 서비스별 독립 배포 플랫폼 |
| 보안 요구 | 보안 검토에서 컨테이너별 권한 분리를 요구 | ECS task role |
| 외부 사정 | 회사 표준 플랫폼이 생김 | 그 플랫폼에 올라타기 |

**바꾸지 않을 신호**: "남들이 Kubernetes를 쓴다", "트래픽이 조금 늘었다"(서버 지표가 여유 있으면).

**옮긴다면 순서**: **데이터를 먼저 서버 밖(RDS)으로**, 그다음 실행 플랫폼. DB가 서버 안에 있는 동안은 어떤 오케스트레이터도 서버 장애로부터 데이터를 지켜 주지 못한다.

## 근거

원칙
- [Google SRE — Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- [Google SRE — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Google SRE — Being On-Call](https://sre.google/sre-book/being-on-call/)
- [Google SRE — Postmortem Culture](https://sre.google/sre-book/postmortem-culture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS REL09-BP03 Perform data backup automatically](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_backing_up_data_automated_backups_data.html)
- [The Twelve-Factor App](https://12factor.net/)

플랫폼과 복구
- [AWS — Choosing an AWS container service (2026-11 판)](https://docs.aws.amazon.com/decision-guides/latest/containers-on-aws-how-to-choose/choosing-aws-container-service.html)
- [AWS EC2 — Simplified automatic recovery](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-configuration-recovery.html)
- [Docker — Restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Docker — Protect the Docker daemon socket](https://docs.docker.com/engine/security/protect-access/)

관찰·유지보수
- [AWS EC2 — 인스턴스 기본 지표](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)
- [AWS CloudWatch — Alarms and missing data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html)
- [AWS — Amazon Linux 2023 repository and OS updates](https://docs.aws.amazon.com/linux/al2023/ug/managing-repos-os-updates.html)
- [Docker — json-file logging driver](https://docs.docker.com/engine/logging/drivers/json-file/)
- [Docker — Pruning](https://docs.docker.com/engine/manage-resources/pruning/)

함정의 출처
- [GitLab 2017 데이터베이스 장애 사후 분석](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/): 백업 실패 알림 차단, 버전 불일치로 빈 백업, 작업 전 수동 스냅샷으로 복구
- [Scalingo 장애 사후 분석](https://scalingo.com/blog/outage-of-wed-29th-july-postmortem): 오류 페이지가 요청 본문을 기록해 디스크가 참
