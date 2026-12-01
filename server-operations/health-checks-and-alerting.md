---
type: Guide
title: '상태 확인과 알람: 살아 있나, 받을 준비가 됐나, 일하고 있나'
description: 상태 확인의 세 질문(/health·/ready·worker), 검사·기록·조치가 다르다는 점(Docker는 표시만, Kubernetes·ECS는 재시작), liveness에 의존성을 넣지 않는 이유, 성공한 healthcheck 기록 빼기, 감시 네 층(바깥 감시·heartbeat·자원·증상)과 알람 원칙.
tags:
- server-operations
- health-check
- alerting
- monitoring
- docker
- kubernetes
timestamp: '2026-12-01T00:00:00+09:00'
---

# 상태 확인과 알람

> [서버 배포 단계별 점검](/server-operations/deployment-lifecycle.md)의 3·7·8단계를 자세히 본다. CloudWatch에서 지표와 알람을 만드는 방법은 [CloudWatch 지표·알람·대시보드](/aws-cloudwatch/metrics-alarms-dashboards.md)에 있다.

## 핵심 네 줄

1. "서버가 괜찮은가"는 **세 질문**이다. 살아 있나, 요청을 받을 준비가 됐나, 일(job)을 하고 있나.
2. **검사, 기록, 조치는 다르다.** 기록을 줄여도 검사는 계속되고, 검사해도 조치하는 주체가 없으면 아무 일도 일어나지 않는다.
3. 큰 장애일수록 **서버 안에서는 아무것도 기록하지 못한다.** 그래서 바깥에서 확인하는 감시와 "신호가 끊기면 알람"이 필요하다.
4. 알람은 **사용자가 겪는 증상**에 걸고, **받은 사람이 할 일이 있는 것**만 남긴다.

## 1. 세 질문

| 질문 | 검사 | 무엇을 보나 | 보통 누가 언제 보나 |
|---|---|---|---|
| ① 프로세스가 살아 있나 | `/health` | 응답하면 200. DB 등 의존성은 **보지 않는다** | 컨테이너 런타임이 주기적으로 (예: Docker healthcheck 10초마다) |
| ② 요청을 받을 준비가 됐나 | `/ready` | 설정(API key 등), DB 연결 | 배포 스크립트가 새 버전을 열기 전에, 그리고 바깥 감시가 |
| ③ 일을 하고 있나 | worker heartbeat | 대기 job 수, 실행 중 job 수, 가장 오래 기다린 job 시간 | 감시 시스템이 1분마다 신호를 받는다 |

③은 따로 만들어야 한다. job을 실제로 처리하는 것은 api가 아니라 worker인데, worker에는 HTTP가 없고 api의 `/health`·`/ready`는 worker를 보지 않는다. 그래서 worker가 **죽지 않고 멈춰 있으면** api는 정상이라고 답하며 job을 받고, job은 대기열에 쌓이기만 한다.

## 2. 검사, 기록, 조치는 다르다

| | 검사 | 실패하면 |
|---|---|---|
| **Docker / compose** | Docker 엔진이 healthcheck 실행 | 상태 표시만 `unhealthy`로 바꾼다. **그 외에는 아무것도 하지 않는다** |
| **Kubernetes** | 각 서버의 kubelet이 probe 실행 | 정해진 횟수 연속 실패하면 컨테이너를 죽이고 다시 띄운다 |
| **ECS** | ECS 에이전트가 task 정의의 healthCheck 실행 | 서비스 안의 task면 멈추고 새 task로 교체한다. 단독 task는 교체하지 않는다 |

차이는 **제어 루프**에서 나온다. Kubernetes와 ECS는 "api가 healthy하게 하나 떠 있어야 한다"는 원하는 상태를 들고, 실제 상태와 계속 비교해 다르면 고친다. Docker 엔진은 한 서버에서 컨테이너를 실행할 뿐 원하는 상태를 모른다.

- `restart: unless-stopped`는 **프로세스가 종료됐을 때만** 다시 띄운다. 멈췄지만 살아 있는 컨테이너는 종료가 아니라서 해당하지 않는다.
- compose의 `depends_on: condition: service_healthy`는 **처음 시작할 때 순서**에만 쓰인다.
- Docker Engine 25~29 릴리스 노트에도 unhealthy면 재시작하는 기능은 없다.

```text
Docker:      검사 → unhealthy 표시 → (끝)
Kubernetes:  검사 → 연속 실패 → 컨테이너 종료 → 재시작 → 다시 검사
                                  ↑ 계속 실패하면 재시작 간격을 늘림(CrashLoopBackOff)
```

### probe를 목적별로 나누기

| probe | 질문 | 실패하면 |
|---|---|---|
| liveness | 살아 있나 | 재시작 |
| readiness | 받을 준비가 됐나 | 재시작 없이 트래픽에서만 뺀다 |
| startup | 아직 기동 중인가 | 기동이 끝날 때까지 다른 두 검사를 미룬다 |

**liveness에 외부 의존성(DB)을 넣지 않는다**(AWS EKS Best Practices). DB가 끊겼을 때 앱을 재시작해도 DB는 그대로라 재시작만 반복된다. `/health`는 의존성 없이, `/ready`는 의존성 포함으로 나눠 두면 나중에 ECS나 Kubernetes로 옮길 때 그대로 liveness·readiness에 연결된다.

### 자동 재시작이 고칠 수 있는 것

| 상황 | 재시작으로 해결되나 |
|---|---|
| 앱 내부 교착, 메모리 누수, 일시적으로 꼬인 상태 | 된다 |
| DB 장애, 잘못된 설정, 코드 버그 | 안 된다. 재시작만 반복된다 |
| 서버 자체가 죽음 | 서버가 한 대면 불가. AWS 하드웨어 고장은 EC2 자동 복구가 맡는다 |

자동 재시작은 **일시적인 멈춤을 사람 없이 넘기는 장치**이지, 사람에게 알려 주는 장치가 아니다. 오케스트레이터를 써도 알람은 따로 만든다.

## 3. 성공한 healthcheck는 기록하지 않는다

Docker healthcheck가 10초마다 `/health`를 부르면 서비스마다 하루 8,640줄이 접근 기록에 남는다. 실제로 측정해 보니 api 기록의 94~98%가 이 줄이었다. 비용은 작지만 실제 요청을 찾기 어렵고, 로그 전체를 훑는 쿼리가 이 줄까지 읽는다.

- **흔한 관행이다.** nginx는 health 경로에 `access_log off;`를 둔다. Kubernetes도 probe 성공은 이벤트로 남기지 않는다.
- **성공한 것만 뺀다.** 실패한 `/health`, `/ready`, 다른 요청은 남긴다.
- **검사는 계속된다.** 바뀌는 것은 성공 기록을 남기지 않는 것뿐이다.

uvicorn에서는 `uvicorn.access` logger에 필터를 단다. 접근 기록의 인자는 `(client, method, path, http_version, status)`이다.

```python
def drop_successful_health_check(record: logging.LogRecord) -> bool:
    args = record.args
    return not (isinstance(args, tuple) and len(args) == 5
                and args[1:3] == ("GET", "/health") and args[4] == 200)

logging.getLogger("uvicorn.access").addFilter(drop_successful_health_check)
```

- path에는 **쿼리 문자열이 붙는다**(`/health?x=1`). 쿼리가 붙은 호출은 필터와 달라서 남는데, 바깥에서 누가 부른 것이라 남는 편이 낫다.
- status는 **정수**다. `"200"`과 비교하면 걸러지지 않는다.
- uvicorn은 앱을 import하기 전에 로그 설정을 끝내므로, 앱 모듈에서 붙인 필터가 유지된다. 실제 uvicorn으로 띄워 `/health` 200은 빠지고 503·404는 남는 것을 확인했다.

## 4. 감시 네 층

| 층 | 장치 | 잡는 장면 |
|---|---|---|
| 로그 | 정상 신호는 빼고 실패와 실제 요청만 남긴다 | 사후 원인 분석 |
| 상태 판단 | 컨테이너 healthcheck | `docker ps`의 healthy/unhealthy |
| **증상 알람 (white-box)** | 작업 기록의 네 가지 황금 신호 → 지표 → 알람 | 실패율·지연 증가, 포화 |
| **증상 알람 (black-box)** | 바깥에서 `/ready`를 주기적으로 호출 | 서버 전체 다운, api 멈춤, DB 끊김 |

**네 가지 황금 신호**(Google SRE)를 LLM 호출 기록에 대응시키면 이렇다.

| 신호 | 필드 |
|---|---|
| 지연 | `latency_ms`, job 소요 시간 |
| 트래픽 | 호출 수, job 수 |
| 오류 | `outcome` |
| 포화 | `wait_ms` (동시 호출 한도 대기) |

### 바깥 감시

서버가 통째로 죽으면 서버 안에서는 아무도 알릴 수 없다. 바깥에서 확인하는 것만 이 장면을 잡는다.

| 방법 | 하는 일 | 비용(AWS 가격표) |
|---|---|---|
| Route 53 health check | 여러 지점에서 주소를 주기적으로 불러 응답 확인 | 기본 월 $1 미만, HTTPS 등 옵션을 켜면 몇 달러 |
| Synthetics canary | 스크립트로 여러 단계 시나리오 실행(업로드 → 결과 확인 등) | 실행 1회 $0.0012, 5분 간격이면 월 약 $10 + 부대 비용 |

`/ready`가 200인지만 보면 되면 Route 53으로 충분하다. `/ready`가 성공하면 `/health`도 성공한 것이라 하나로 두 질문을 덮는다.

### worker heartbeat (dead man's switch)

일하는 쪽이 주기적으로 신호를 보내고, **신호가 끊기면** 알람을 울린다. 대기열 상태라는 정보를 매번 담고 있어 `/health` 줄과 다르고, job이 없는 주말에도 계속 오므로 "끊김"을 알람으로 쓸 수 있다. 작업 기록(`llm_call`)이 없는 것은 주말에는 정상이라 알람 근거가 되지 못한다.

CloudWatch에서는 worker가 보내는 지표에 알람을 걸고 **누락 데이터 처리를 `breaching`으로** 한다. 기본값 `missing`이면 신호가 끊겼을 때 알람이 "데이터 부족" 상태가 되어 알림이 가지 않는다.

## 5. 알람 원칙

- **원인이 아니라 증상에 건다.** "컨테이너 unhealthy"보다 "요청이 실패한다", "job이 처리되지 않는다"가 우선이다.
- **모든 알람은 받은 사람이 조치할 수 있어야 한다.** 할 일이 없는 알람은 잡음이고, 잡음이 쌓이면 진짜 알람도 안 보게 된다.
- **적게 울린다.** Google SRE 기준은 12시간 당직 한 번에 최대 2건, 대부분의 날은 0건이다. 한 주에 10번 울리는데 아무도 아무것도 안 했다면 기준이 너무 민감하다.
- **SLO에 묶는다.** "한 주 동안 job의 99%가 1분 안에 성공" 같은 목표가 있으면, 지연이 잠깐 7초에서 9초로 늘어난 것은 알람 대상이 아니다.
- **알람 메시지에 runbook 링크를 넣는다.** 받은 사람이 서버 접속 방법부터 찾지 않게 한다.

## 6. 자동 재시작을 붙이고 싶을 때

Docker만으로는 unhealthy 컨테이너가 재시작되지 않는다. 방법은 둘이다.

| 방법 | 장점 | 주의 |
|---|---|---|
| 알람 + 사람 재시작 | 추가 위험 없음 | 사람이 볼 때까지 멈춰 있다 |
| autoheal 같은 감시 컨테이너 | 자동으로 재시작 | **Docker 소켓 = 서버 root 권한**을 그 컨테이너에 넘긴다. 쓴다면 필요한 명령만 통과시키는 소켓 프록시와 함께 |

같은 서버의 모든 컨테이너가 이미 서버 AWS 권한을 받을 수 있는 구조라면 root 권한까지 넘기는 위험이 겹친다. 작은 테스트 서버라면 먼저 알람 + 사람 재시작으로 시작한다.

## 자주 하는 오해

| 오해 | 바른 이해 |
|---|---|
| 성공 기록을 빼면 감시도 안 하는 것이다 | 검사는 계속된다. 기록만 줄인다 |
| 실패한 health 줄에 알람을 걸면 된다 | 큰 장애(멈춤, 서버 다운)일수록 줄 자체가 안 남는다. 바깥 감시와 heartbeat가 필요하다 |
| unhealthy면 Docker가 재시작해 준다 | Docker는 표시만 한다. 재시작은 종료됐을 때만 |
| worker를 따로 띄우면 자동으로 감시된다 | worker용 신호(heartbeat)를 직접 만들어야 한다. Kubernetes도 probe를 만들어 줘야 판단한다 |
| 오케스트레이터를 쓰면 알람이 필요 없다 | 자동 재시작은 알려 주지 않는다. 재시작 반복, 서버·네트워크 장애는 안에서 못 잡는다 |

## 점검 항목

- ☐ `/health`는 의존성 없이, `/ready`는 의존성 포함으로 나뉘어 있나?
- ☐ worker에도 "일하고 있나"를 알리는 신호가 있나?
- ☐ 서버가 통째로 죽으면 누가 어떻게 아나? (바깥 감시)
- ☐ heartbeat 알람의 누락 데이터 처리가 `breaching`인가?
- ☐ 알람을 일부러 한 번 울려 알림이 실제로 오는 것을 봤나?
- ☐ 알람마다 받은 사람이 할 일(runbook)이 있나?

## 근거

- [Google SRE — Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) (증상 대 원인, black-box·white-box, 네 가지 황금 신호)
- [Google SRE — Being On-Call](https://sre.google/sre-book/being-on-call/) (조치할 수 있는 알람, 12시간에 최대 2건)
- [Kubernetes — Liveness, Readiness, Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [AWS EKS Best Practices — Reliability](https://aws.github.io/aws-eks-best-practices/reliability/docs/application/) (liveness에 외부 의존성 금지)
- [AWS ECS — Container health checks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/healthcheck.html)
- [Docker — Restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [nginx — ngx_http_log_module](https://nginx.org/en/docs/http/ngx_http_log_module.html) (`access_log off`)
- [AWS CloudWatch — Alarms and missing data](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html)
- [AWS Route 53 pricing](https://aws.amazon.com/route53/pricing/), [AWS CloudWatch pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [willfarrell/docker-autoheal](https://github.com/willfarrell/docker-autoheal), [Docker — Protect the Docker daemon socket](https://docs.docker.com/engine/security/protect-access/)
