---
type: Example
title: 'CloudWatch Logs 도입 사례: 한 EC2의 두 LLM 서비스'
description: docker compose로 한 EC2에서 운영하는 두 LLM 서비스 스택에 awslogs를 도입하기 위한 현재 상태 분석, Terraform·compose 초안, 관리자 요청 항목, 배포·확인 절차.
tags:
- aws
- cloudwatch
- cloudwatch-logs
- iam
- example
timestamp: '2026-11-24T00:00:00+09:00'
---

# CloudWatch Logs 도입 사례: 한 EC2의 두 LLM 서비스

> 일반 원리는 [컨테이너 로그를 CloudWatch Logs로 보내기](/aws-cloudwatch/container-logs-to-cloudwatch.md), [AWS IAM 기초](/aws-cloudwatch/aws-iam-basics.md), [EC2 role과 IMDS](/aws-cloudwatch/ec2-instance-role-and-imds.md)에 있다. 이 페이지는 그 원리를 실제 구성에 적용한 **초안**이며, 2026-11-24 기준 아직 적용 전이다. 계정 ID·role 이름 등 식별 정보는 일반화했다.

## 배경

* 문서 처리 LLM 서비스 두 개(서비스 A: OCR, 서비스 B: DB 매핑)가 **EC2 한 대**에서 각각 docker compose 스택(api·worker·postgres·migrate)으로 돈다.
* LLM은 **다른 AWS 계정(계정 B)의 Bedrock**을 호출한다. 서버는 계정 A에 있다.
* 목표: LLM 호출별 토큰·캐시·지연·폴백을 관찰한다. Langfuse·Phoenix 같은 별도 서버를 두지 않는다(서버 RAM 여유 부족, 인프라팀의 Grafana 계획, 운영 부담). 그 대신 CloudWatch를 쓴다.
* 계기: 한 서비스는 호출별 usage 로그가 아예 없어서 서버에서 프롬프트 캐시 예열이 실제로 맞는지 확인할 수 없었다.

## 결정 사항 (2026-11-24)

| 항목 | 결정 | 근거 |
|---|---|---|
| 로그 보존 기간 | **90일** | log group `retention_in_days = 90` |
| 원문 기록 범위 | **원문 없음 + 지문**(길이·해시·버전·입력 id) | [원문 기록 범위](/aws-cloudwatch/llm-call-log-design.md). 서비스 A는 입력을 24시간 뒤 지우므로 로그에 원문 사본을 두면 그 정책이 무의미해진다 |
| 비용 | 토큰과 `cost_usd`를 함께 기록 | 단가가 틀리면 토큰으로 재계산 |
| trace | 로그가 흐른 뒤 지표·알람과 함께 도입 | [Trace와 로그](/aws-cloudwatch/traces-vs-logs.md) |

## 현재 상태

```text
[모델 호출] — 동작 중
worker(컨테이너) ─IMDS─▶ 서버 Runtime Role(계정 A)
                 ─AssumeRole(컨테이너 안 AWS 프로필)─▶ invoker role(계정 B) ─▶ Bedrock (계정 B에 청구)

[로그] — 현재
worker ─stderr─▶ dockerd ─json-file(10MB×3)─▶ 서버 디스크  (배포하면 사라짐)
```

* 컨테이너 logging driver는 `json-file`, `max-size: 10m`, `max-file: "3"`이다.
* EC2 메타데이터 설정(로컬 Terraform 기준): `http_tokens = "required"`(IMDSv2 강제), `http_put_response_hop_limit = 2`. 컨테이너 안 SDK가 IMDS로 출입증을 받아야 해서 hop limit이 2다. 그 결과 **같은 호스트의 모든 컨테이너, 외부에 열린 api 컨테이너까지 서버 role 출입증을 받을 수 있다.** 서버 role을 최소 권한으로 유지해야 하는 이유다.
* 서버 Runtime Role의 정책: SSM Agent 동작, 지정 ECR 이미지 pull, 지정 Parameter Store 값 읽기, 계정 B invoker role에 대한 `sts:AssumeRole`. CloudWatch Logs 권한은 없다. permission boundary 변수가 있다(설정 여부는 배포 상태로 확인).

## 바뀔 상태

```text
worker ─stderr─▶ dockerd(호스트) ─IMDS─▶ 서버 Runtime Role(계정 A) ─awslogs─▶ CloudWatch Logs (계정 A)
```

* 로그는 **계정 A**에 쌓인다. dockerd는 컨테이너 안의 AWS 프로필(invoker role로 갈아타는 설정)을 보지 않기 때문이다.

## 초안 1: Terraform — log group과 서버 role 쓰기 권한

기존 Terraform이 "새 서비스는 별도 파일에 새 리소스만 정의하고, 기존 role에는 inline policy를 덧붙인다"는 관례를 쓰고 있어 그대로 따른다.

```hcl
# cloudwatch_logs.tf (초안)

variable "log_retention_days" {
  description = "앱 로그 보관 일수. 기록 범위(원문 저장 여부) 결정 후 정한다."
  type        = number
  # 기본값을 두지 않아 apply 전에 반드시 결정하게 한다.
}

resource "aws_cloudwatch_log_group" "app" {
  for_each          = toset(["service-a", "service-b"])
  name              = "/${var.project_name}/${each.key}"
  retention_in_days = var.log_retention_days
  tags              = var.required_tags
}

data "aws_iam_policy_document" "ec2_runtime_logs" {
  statement {
    sid       = "WriteAppLogsOnly"
    actions   = ["logs:CreateLogStream", "logs:PutLogEvents"]
    resources = [for g in aws_cloudwatch_log_group.app : "${g.arn}:*"]
  }
}

resource "aws_iam_role_policy" "ec2_runtime_logs" {
  name   = "${var.project_name}-ec2-runtime-logs"
  role   = aws_iam_role.ec2_runtime.id
  policy = data.aws_iam_policy_document.ec2_runtime_logs.json
}
```

* `logs:CreateLogGroup`은 주지 않는다. group은 Terraform이 만들고 retention도 거기서 정한다.
* 쓰기 두 가지만 주고 읽기·삭제는 주지 않는다. 서버가 뚫려도 기존 로그를 읽거나 지울 수 없다.

## 초안 2: compose — logging driver 교체

두 스택의 compose 파일 각각에서 logging 앵커를 바꾼다(group 이름만 다르다).

```yaml
x-cloudwatch-logging: &cloudwatch-logging
  driver: awslogs
  options:
    awslogs-region: ap-northeast-2
    awslogs-group: /<project_name>/service-b
    tag: "{{.Name}}/{{.ID}}"
    mode: non-blocking
    max-buffer-size: 4m

services:
  worker:
    logging: *cloudwatch-logging   # api, postgres, migrate도 같은 앵커로 교체
```

## 관리자 요청 항목

인프라는 별도 관리자가 Terraform으로 관리하므로 다음 두 가지를 요청한다.

1. **서버 쪽(쓰기)**: 위 Terraform 초안 반영. log group 두 개 생성(retention 지정), 서버 Runtime Role에 그 group 대상 `logs:CreateLogStream`·`logs:PutLogEvents` 추가. permission boundary가 걸려 있다면 boundary도 logs 동작을 허용하는지 확인.
2. **사람 쪽(읽기)**: 서버 role에 읽기 권한을 주지 않았으므로 개발자가 로그를 보려면 별도 권한이 필요하다. 개발자 IAM user에 같은 group 대상 `logs:DescribeLogGroups`, `logs:DescribeLogStreams`, `logs:GetLogEvents`, `logs:FilterLogEvents`, `logs:StartQuery`, `logs:GetQueryResults`, `logs:StopQuery`. 마지막 세 개는 Logs Insights(3단원)에 필요하다.

## 배포·확인 절차

1. 보관 기간 결정 → 90일로 결정(2026-11-24).
2. 관리자가 Terraform apply → log group 두 개와 retention, 서버 role 정책 확인.
3. 서버 Docker 버전 확인(`docker version`). 20.10 이상이어야 awslogs에서도 `docker logs`가 계속 동작한다.
4. compose 변경을 저장소에 반영한다. **이 구성에서는 일반 배포만으로 호스트의 deploy 디렉터리가 갱신되지 않는다.** 그래서 deploy 디렉터리를 수동으로 동기화하고 시작 스크립트로 컨테이너를 재생성해야 logging 설정이 적용된다.
5. 확인: 콘솔이나 `aws logs tail /<project_name>/service-b --follow`(개발자 권한)로 worker 로그가 들어오는지, 서버에서 `docker logs`가 여전히 되는지, 짧은 job 하나를 돌려 usage 로그가 보이는지.
6. 실패 시 확인할 것: 컨테이너 기동 실패(드라이버 오류는 기동 단계에서 난다), AccessDenied(서버 role 정책·boundary·SCP), group 이름 오타.

## 전체 구현 계획 (0~5단계)

| 단계 | 내용 | 확인 |
|---|---|---|
| 0. 관리자 요청 1차 | log group 2개(90일), 서버 role 쓰기, 개발자 읽기·Insights, 모델 계정의 invocation logging 꺼짐 확인 | 콘솔에 group·보존 기간, Insights 열림 |
| 1. 구조화 로그 코드 (PR 1) | JSON formatter + ContextFilter + SDK 재시도 로그 INFO, 호출당 `llm_call` 한 줄(토큰·지연·결과·비용·지문), 서비스 A는 usage 로그·스키마 폴백 표시 신설, 기존 텍스트 로그에 기대는 테스트·분석 스크립트 수정 | 로컬 job에서 호출마다 JSON 한 줄, 기존 테스트 통과 |
| 2. CloudWatch 전송 (PR 2) | 두 compose를 awslogs로, 호스트 deploy 디렉터리 수동 동기화 + 재생성 | Docker 20.10 이상, `aws logs tail` 도착, `docker logs` 유지 |
| 3. 쿼리 실습 | op별 비용, 캐시 적중률, job 추적, 실패, 재시도 쿼리 저장 | 서버에서 캐시 예열이 맞는지 숫자로 답함 |
| 4. 지표·알람·대시보드 (관리자 요청 2차) | metric filter 5개, SNS, 알람 3개(기준값은 1~2주 데이터 후), 대시보드 | 알람 강제 발생 시 메일 도착 |
| 5. trace (관리자 요청 2차에 묶음) | 호출 경계에서 직접 span, Transaction Search, trace 권한, span 전송은 서버 role 자격 증명으로, 필요 시 job 행에 traceparent, 원문 기록 꺼짐 확인 | 한 job의 워터폴 확인 |

5단계는 "스위치만 켜면 되는" 상태가 아니다. 1단계의 필드·문맥 구조 덕분에 작아질 뿐이다.

## 진행 상황 (2026-11-24)

* **1단계 코드 완료**: JSON 로그와 호출당 `llm_call` 한 줄이 두 서비스 main에 머지됐다. 서버 배포 전이다.
* **관리자 회신**: 요청 전에 관리자가 먼저 두 가지를 해 두었다. ① 서버 계정의 개발자 user가 모델 계정 CloudWatch(Bedrock 자동 대시보드)를 볼 수 있는 읽기 전용 역할(역할 전환). ② 모델 계정의 **모델 호출 로깅(원문 기록) 켜짐**. ②는 "원문 없음" 결정, 입력 24시간 삭제 정책과 충돌한다. 그래서 답장에서 배경·보존·접근자를 묻고, 서버 계정 요청(log group·쓰기·읽기)을 함께 보내기로 했다.
* **개발자 user 권한 확인**: CloudWatch Logs 읽기, 권한 시뮬레이션, 서버 role 정책 보기가 모두 `no identity-based policy allows`로 거부됐다. SCP·boundary가 아니라 정책이 없는 상태라서 관리자 요청으로 해결된다. 스스로 진단할 수 있도록 `iam:SimulatePrincipalPolicy`와 서버 role 정책 읽기도 선택 요청 항목에 넣는다.
* **4단계에 추가할 요청 후보**: 모델 계정 → 서버 계정 교차 계정 관찰(`AWS/Bedrock` 지표만, 로그 제외). → [여러 계정의 CloudWatch](/aws-cloudwatch/multi-account-cloudwatch.md)

## 이 사례에서 배운 것

* "어느 계정의 출입증으로 보내느냐"가 로그가 쌓이는 계정을 정한다. 모델 호출은 계정 B, 로그는 계정 A다.
* 서버 role에 쓰기만 주면 안전하지만, 그만큼 **사람의 읽기 권한을 별도로** 챙겨야 한다. 놓치기 쉽다.
* 컨테이너가 IMDS에 닿도록 hop limit을 2로 열어 둔 구성에서는 서버 role 최소 권한이 사실상 유일한 피해 상한이다.
