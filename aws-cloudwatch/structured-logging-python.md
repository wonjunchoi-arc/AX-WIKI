---
type: Guide
title: 'Python 구조화 로그: JSON 한 줄과 문맥 전달'
description: Python logging의 구조(logger·LogRecord·handler·formatter)를 이해하고, JSON 한 줄 로그와 ContextVar·Filter로 동시 실행 job의 문맥을 모든 로그에 자동으로 붙이는 방법.
tags:
- aws
- cloudwatch
- logging
- python
- contextvar
timestamp: '2026-11-24T00:00:00+09:00'
---

# Python 구조화 로그: JSON 한 줄과 문맥 전달

> [AWS CloudWatch 관찰성](/aws-cloudwatch/overview.md) 2단원 전반부. 무엇을 남길지는 [LLM 호출 로그 설계](/aws-cloudwatch/llm-call-log-design.md)에서 다룬다.

## 1. Python logging의 네 부품

`logger.info(...)` 한 줄은 네 부품을 거쳐 출력된다.

```text
logger.info("llm usage", extra={"job": "j1"})
  ① Logger "api.llm_client"   입구. 이름과 레벨. 레벨 통과 시 기록 객체를 만든다
  ② LogRecord                 기록 한 건 = 객체 (이름, 레벨, 메시지, 인자, 시각, extra 필드)
     └ 자기 handler에 주고, 부모 logger로도 올려 보낸다 (api.llm_client → api → root)
  ③ Handler                   목적지 (StreamHandler = stderr, FileHandler = 파일 …)
  ④ Formatter                 모양 (record → 글자)
```

| 부품 | 하는 일 | 비유 |
|---|---|---|
| Logger | 입구. 이름으로 구분, 레벨로 1차 거름 | 우체통 |
| LogRecord | 기록 한 건을 담은 **객체**. 아직 글자가 아님 | 편지 내용물 |
| Handler | 어디로 보낼지 | 배달 경로 |
| Formatter | 어떤 글자 모양으로 만들지 | 봉투 양식 |

* `logger.info("input=%s", 100)`의 `100`은 record 안에 **숫자 그대로**(`args`) 있다. 글자로 합쳐지는 것은 formatter 단계다.
* `extra={"job": "j1"}`로 넘긴 값은 record의 **필드**(`record.job`)가 된다.
* **레벨 상속**: 자기 레벨이 없는 logger는 부모의 레벨을 따른다. 흔한 설정은 우리 코드(`api`)만 INFO로 열고 root는 기본값 WARNING으로 두는 것이다. 그러면 라이브러리(httpx 등)의 요청별 INFO 로그가 쌓이지 않는다.
* `logging.basicConfig(format=...)` = root logger에 stderr handler 하나와 formatter를 붙이는 것.
* 같은 record도 handler마다 다른 formatter로 다른 모양이 될 수 있다.

**텍스트 로그의 불편함**: 숫자를 메시지 글자에 끼워 넣으면, 나중에 숫자를 다시 쓰려는 쪽(분석 스크립트의 handler, CloudWatch 쿼리)이 정규식으로 글자를 다시 쪼개야 한다. record 안에는 원래 숫자 그대로 있었는데도 그렇다.

## 2. JSON 한 줄 로그: formatter 하나만 바꾼다

`logger.info()`를 부르는 곳을 고칠 필요 없이 **formatter 하나만** 바꾸면 모든 로그가 JSON 한 줄이 된다. 표준 라이브러리만으로 약 20줄이다.

```python
import json, logging
from datetime import datetime, timezone

# LogRecord가 원래 가진 속성 이름. 이걸 빼면 extra로 들어온 필드만 남는다.
_STANDARD = set(vars(logging.makeLogRecord({}))) | {"message", "asctime"}

class JsonFormatter(logging.Formatter):
    def format(self, record):
        data = {
            "ts": datetime.fromtimestamp(record.created, timezone.utc).isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        data.update({k: v for k, v in vars(record).items() if k not in _STANDARD})  # extra 필드 전부
        if record.exc_info:
            data["exc"] = self.formatException(record.exc_info)   # 여러 줄 traceback → 문자열 하나
        return json.dumps(data, ensure_ascii=False, default=str)  # 한글 그대로, 모르는 타입은 str

handler = logging.StreamHandler()          # stderr
handler.setFormatter(JsonFormatter())
logging.basicConfig(handlers=[handler])
logging.getLogger("api").setLevel(logging.INFO)
```

* 값은 메시지에 끼우지 않고 `extra`로 싣는다. `msg`는 사건 이름("llm_call") 같은 **고정 문구**로 둔다.
  ```python
  log.info("llm_call", extra={"job": "j1", "op": "mapping", "input_tokens": 100, "latency_ms": 4210})
  # {"ts": "...", "level": "INFO", "logger": "api.llm_client", "msg": "llm_call", "job": "j1", "op": "mapping", "input_tokens": 100, "latency_ms": 4210}
  ```
* **예외도 한 줄**: 텍스트 formatter로 찍은 traceback은 줄 수만큼 CloudWatch event로 쪼개지고, 쪼개진 줄에는 job도 레벨도 없다. JSON에서는 `exc` 필드의 문자열 하나가 된다.
* `default=str`: JSON이 모르는 타입을 만나도 로그 때문에 작업이 죽지 않게 한다.
* **함정**: `message`, `msg`, `name`, `args`, `levelname`, `created` 등 LogRecord가 원래 가진 이름을 `extra`에 쓰면 `KeyError: "Attempt to overwrite 'message' in LogRecord"`가 난다. 모델 이름은 `name`이 아니라 `model`처럼 피해서 짓는다.
* CloudWatch Logs Insights는 JSON event의 필드를 **자동으로 인식**한다. 텍스트였다면 쿼리마다 `parse`로 쪼개야 했다. 같은 log group에 JSON이 아닌 줄(웹 서버 접근 로그 등)이 섞여도 괜찮다.
* 라이브러리(`python-json-logger` 등)도 같은 일을 하지만, 필요한 기능이 이 정도면 직접 작성으로 충분하다.

## 3. 동시에 도는 job의 문맥을 모든 로그에 붙이기

### 전제: worker는 job 여러 개를 동시에 처리한다

로그가 섞여서 들어오므로 **줄마다 job 번호**가 있어야 나중에 찾을 수 있다. 그런데 job 번호는 바깥(job을 받은 곳)만 알고, 로그는 안쪽 깊은 곳(LLM 호출 함수, 우리가 고칠 수 없는 SDK)에서 찍힌다.

| 방법 | 결과 |
|---|---|
| job을 인자로 모든 함수에 넘기기 | 시그니처를 다 바꿔야 하고 SDK 내부는 못 바꾼다 |
| **칠판(전역 변수)** 하나에 적어 두기 | job들이 동시에 덮어써서 **엉뚱한 번호**가 찍힌다 |
| **일꾼별 이름표(ContextVar)** | Task마다 자기 값을 본다 ✅ |

전역 변수 실험 결과: job 3개가 각자 `current_job = job`을 하고 `await`하는 동안 마지막 job이 덮어써서, j1·j2가 찍은 job이 모두 `j3`가 됐다.

### ContextVar: 일꾼별 이름표

* `var.set(값)`은 지금 실행 흐름(Task)의 문맥에만 값을 넣는다. 돌려받은 token으로 `var.reset(token)` 하면 원래대로 돌아간다.
* `asyncio.gather`·`create_task`로 Task를 만들 때 그 순간의 문맥이 **복사**된다. 자식은 부모 값을 보지만, 자식의 `set`은 부모·형제에게 보이지 않는다.

### Filter: 모든 로그에 이름표 도장을 찍는 창구

```python
call_ctx = contextvars.ContextVar("call_ctx", default={})

class ContextFilter(logging.Filter):
    def filter(self, record):
        for k, v in call_ctx.get().items():
            setattr(record, k, v)       # extra와 같은 효과
        return True                     # 거르지 않고 통과

handler.addFilter(ContextFilter())      # logger가 아니라 handler에 붙인다
```

* 모든 로그는 handler를 지나간다. 거기서 Filter가 지금 문맥의 job·op를 record에 붙이면 **job을 모르는 라이브러리 로그에도** job이 찍힌다.
* **handler에 붙여야 한다.** logger에 붙인 Filter는 그 logger에서 직접 찍은 record에만 걸리고, 자식 logger에서 전파되어 올라온 record에는 걸리지 않는다.

### 아래에서 위로 값 올리기: 메모지

ContextVar 값은 **위에서 아래로만** 흐른다. 안쪽에서 알게 된 값(응답의 토큰 수)을 바깥에서 한 줄로 찍으려면, 바깥이 **가변 dict**를 문맥에 넣고 안쪽이 그 dict에 써 넣는다.

```python
# 바깥 (호출 경계)
token = call_ctx.set({"job": job, "op": op})
await call(...)
usage = call_ctx.get().pop("_usage")
log.info("llm_call", extra=usage)       # job·op(Filter) + 토큰 → 한 줄
call_ctx.reset(token)

# 안쪽 (응답을 받는 곳)
call_ctx.get()["_usage"] = {"input_tokens": ..., "output_tokens": ...}
```

호출마다 **새 dict**를 넣어야 한다. 하나를 여러 호출이 같이 쓰면 다시 칠판처럼 덮어쓴다.

### SDK 재시도 로그는 레벨 때문에 버려질 수 있다

anthropic Python SDK는 재시도할 때 `anthropic._base_client` logger에 **INFO** 레벨로 `"Retrying request to %s in %f seconds"`를 남긴다. root가 WARNING이면 이 줄은 버려진다. `logging.getLogger("anthropic._base_client").setLevel(logging.INFO)`로 그 logger만 열고 Filter를 붙이면, 재시도 줄에 job·op가 붙어 op별 재시도 횟수를 볼 수 있다. 우리 코드의 "재시도 횟수" 필드를 고정값으로 두는 것보다 정확하다.

## 자주 하는 오해

* "JSON 로그로 바꾸려면 로그 찍는 곳을 다 고쳐야 한다" → formatter 하나를 바꾸고, 값을 싣는 곳만 `extra`로 바꾸면 된다.
* "전역 변수에 job을 넣으면 된다" → 동시 실행에서 덮어쓴다.
* "ContextVar는 양방향이다" → 위→아래로만 흐른다. 아래→위는 문맥에 담은 dict에 써 넣어서 받는다.
