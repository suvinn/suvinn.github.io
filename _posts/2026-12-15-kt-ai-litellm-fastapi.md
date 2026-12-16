---
title: "[TIL] 멀티 LLM 통합과 첫 API 서비스 — LiteLLM completion, FastAPI 4단 골격, Fallback의 함정"
date: 2026-12-15 23:55:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LiteLLM, FastAPI]
---

> KT AI Academy 「GenAI 기반 기술」 중 멀티 LLM 통합과 첫 API 서비스(LiteLLM·FastAPI) 파트를 복습했다.
> 세 가지가 하나로 이어진다. `completion`으로 모델 교체가 **문자열 하나**가 되고, FastAPI로 그 함수에 **주소**를 붙이고, 교체가 쉬우니 막혔을 때 **Fallback**도 가능해진다.
{: .prompt-info }

## 1. 왜 LiteLLM인가

회사마다 호출법이 다르다.

| 항목 | GPT 계열 | Claude 계열 | Gemini 계열 |
|---|---|---|---|
| 출력 길이 인자 | `max_completion_tokens` | `max_tokens` | `max_output_tokens` |
| 시스템 프롬프트 | `role: "developer"` | `system` 별도 인자 | `system_instruction` |
| 메시지 형식 | `messages=[{role, content}]` | messages와 system 분리 | `contents=[{parts}]` |

공식 SDK를 직접 쓰면 "출력 길이를 500토큰으로 제한하자" 같은 요구 하나에도 같은 뜻의 다른 이름을 회사별 코드 세 벌에서 각각 찾아 고쳐야 한다.

더 큰 문제는 **한 회사에 묶이는 것 자체**다.

- **서비스 연속성:** 그 회사의 장애나 일방적인 규격 변경이 곧 내 서비스의 중단이 된다.
- **가격 주도권:** 단가가 올라도 코드가 묶여 있으면 바로 떠날 수 없다.

그래서 가장 뛰어난 모델을 고르는 것보다 **언제든 다른 모델로 바꿀 수 있는 구조**가 더 중요하다.

LiteLLM은 라이브러리 하나를 두 방식으로 쓴다.

| 방식 | 무엇 | 언제 |
|---|---|---|
| Python SDK | 내 코드 안에서 `completion()`으로 호출. OpenAI 클라이언트를 그대로 대신할 수 있다 | 내 프로그램에서 바로 쓸 때 |
| Proxy Server | 조직용 관문 서버. 직접 설치해 운영하는 **셀프호스팅**이 기본 | 회사 차원에서 모델 접근을 한곳에서 관리할 때 |

## 2. completion 한 벌로 여러 모델 부르기

```python
from litellm import completion

models = ["openai/gpt-4o-mini", "gemini/gemini-3.1-flash"]
for model in models:
    response = completion(
        model=model,                                   # "회사/모델명"
        messages=[{"role": "user", "content": "FastAPI가 뭐야? 한 문장으로."}],
        temperature=0.2,                               # 샘플링 파라미터도 함수 인자
    )
    print(f"{model}: {response.choices[0].message.content}")
```

- **모델 교체 = 문자열 교체.** 빗금 앞이 회사, 뒤가 모델이다. 접두어만 바꾸면 같은 코드로 다른 회사 모델을 부른다.
- **답을 꺼내는 자리는 항상** `response.choices[0].message.content`다. 응답 모양이 통일되어 있어서 뒤에 붙는 내 코드는 바뀌지 않는다.

## 3. FastAPI로 함수에 주소 붙이기

함수가 파이썬 파일 안에만 있으면, 동료가 쓰려고 할 때마다 파이썬을 설치하고 파일을 받아야 한다. 함수에 주소(URL)를 붙이면 누구든 HTTP로 질문을 보내고 JSON으로 답을 받는다.

| 단계 | 하는 일 | 코드 |
|---|---|---|
| ① 입출력 모양 선언 | 받을 JSON의 모양을 클래스로 계약 | `class AskRequest(BaseModel)` |
| ② 처리 함수 구현 | 웹과 무관하게 함수를 먼저 만들고 혼자 돌려 본다 | `def ask(question: str, model: str = MODEL) -> str` |
| ③ 앱 생성·엔드포인트 등록 | 주소와 함수를 데코레이터로 잇는다 | `app = FastAPI()`, `@app.post("/ask")` |
| ④ 기동·호출 확인 | 개발 서버를 켜고 주소를 불러 본다 | `fastapi dev 파일명` → curl |

```python
class AskRequest(BaseModel):
    question: str

app = FastAPI()

@app.get("/healthz")                      # 모델을 부르지 않고 서버 상태만 확인 (비용 0)
def healthz() -> dict:
    return {"status": "ok"}

@app.post("/ask")                         # 질문을 본문에 실어 보내야 하므로 POST
def ask_endpoint(req: AskRequest) -> dict:
    return {"answer": ask(req.question)}  # 딕셔너리 → FastAPI가 JSON으로 바꿈
```

- **함수와 주소를 나누는 이유:** `ask`를 다른 곳에서도 재사용할 수 있고, 서버 없이 함수만 먼저 시험할 수 있다. 문제가 생기면 모델 호출 쪽인지 웹 쪽인지 나눠서 볼 수 있다.
- **GET과 POST:** GET은 주소만으로 조회하는 요청이고, POST는 본문을 실어 보내는 요청이다.
- **Pydantic 자동 검증:** `{"question": …}`이 오면 함수가 실행되고 **200**과 `{"answer": …}`가 돌아온다. `{"msg": …}`처럼 약속과 다른 JSON이 오면 함수가 실행되기도 전에 **422**와 `{"detail": …}`(어느 칸이 틀렸는지)가 돌아온다.

```bash
fastapi dev lec01_ex12_app.py
curl -X POST http://127.0.0.1:8000/ask -H "Content-Type: application/json" --data-binary "@body_ko.json"
```

한글 질문은 UTF-8 파일에 담아 `@파일명`으로 보낸다. 윈도우 터미널에서 명령줄에 한글을 직접 쓰면 깨진 채 전송되기 때문이다. 완성 기준은 **200과 `answer` 칸이 함께 돌아오는 것**이다.

## 4. 서비스가 멈추는 이유와 Fallback

| 원인 | 이름 |
|---|---|
| HTTP 429 | 할당량 초과 (Rate Limit) |
| HTTP 503 | 서버 장애 (Server Outage) |
| Timeout | 응답 지연 |

공급사 쪽 문제는 막을 수 없고 대비해야 한다. 모델 교체가 문자열 하나이므로, 막히면 예비 모델로 넘기는 **Fallback**이 가능하다. LiteLLM은 이 기능을 **Router**로 제공한다. 요청을 여러 모델에 나누고, 실패하면 예비 모델로 넘긴다.

LiteLLM에서는 `completion`에 바로 `fallbacks` 인자를 줄 수도 있다.

```python
response = completion(
    model=MODEL1,
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": YOUR_PROMPT},
    ],
    fallbacks=[MODEL2, MODEL3],   # MODEL1이 실패하면 MODEL2 → MODEL3 순서로
    temperature=1,                # OpenAI 기준 0~2, 기본값 1
)
```

- 메인 모델부터 목록 순서대로 한 번씩 부르고, 모두 실패하면 그때 예외가 난다. 쿨다운이나 재시도 같은 관리는 Router가 맡는다.
- 시스템 프롬프트를 `role: "system"`으로 넣었는데, 회사마다 다른 시스템 프롬프트 형식은 LiteLLM이 맞춰 준다.
- `temperature=1`은 기본값이다. temperature를 기본값으로 고정한 모델도 1은 받으므로, 아래 함정에는 걸리지 않는다.

> 예비 모델이 **같은 인자를 받는다는 보장은 없다.** 메인 모델은 `temperature=1.4`를 받는데 예비 모델이 temperature를 기본값으로 고정해 두었다면, 넘어간 곳에서 BadRequestError가 나고 서비스는 결국 멈춘다. 모델 문자열만 바꾸는 Fallback은 다시 실패할 수 있다.
{: .prompt-warning }

파라미터를 받는지 여부도 모델의 특성이다. 추측하지 말고 공식 문서와 실험으로 확인한다. 앞 섹션에서 본 지침 4원칙의 **가정 명시**와 같은 이야기다.

Router가 있으면 빠르고 싼 모델과 깊고 비싼 모델을 한 코드에서 골라 쓸 수 있다. 예를 들어 학습 도우미 워크플로우라면 노트 **저장**은 싼 모델로 충분하다. 반면 답변 초안(drafter)이나 적절성 판정(reviewer)처럼 **판단**이 필요한 단계에는 비싼 모델을 쓸 만하다.

## 헷갈렸던 포인트

**`:`와 `=`.** `completion(... temperature: 0.2)`처럼 함수 인자에 콜론을 두 번이나 썼다. 한 줄 안에 딕셔너리와 키워드 인자가 섞여 있어서 생긴 실수다.

| 어디서 | 기호 | 예 |
|---|---|---|
| 딕셔너리 안 | `:` | `{"role": "user"}` |
| 함수에 값 넘기기 | `=` | `completion(model=model, temperature=0.2)` |
| 타입힌트 | `:` | `def ask(question: str)` |

> 괄호 `( )` 안에서 값을 넘길 땐 `=`, 중괄호 `{ }` 안은 `:`
{: .prompt-tip }

출력에 콜론을 넣으려고 `print(model, :, 답)`이라고 쓴 것도 같은 뿌리다. 콜론은 `f"{model}: {답}"`처럼 문자열 안에 넣어야 한다.

**상태 코드만으로는 성공이 아니다.** 처음엔 "200이면 성공, 422면 실패"까지만 생각했다. 그런데 완성 기준은 200과 **`answer` 칸**이 함께 오는 것이다. 422도 `detail`에 어느 칸이 왜 틀렸는지가 담겨 온다.

**curl에는 전체 주소를 쓴다.** `curl -X POST /ask`만으로는 어느 서버로 보낼지 알 수 없다. `http://127.0.0.1:8000/ask`처럼 호스트와 포트까지 써야 한다.

**Fallback이 "있으면" 안전한 게 아니다.** 처음엔 "넘어간 모델에서도 실패할 수 있다" 정도로만 이해했다. 정확히는 예비 모델이 메인의 인자(temperature 1.4)를 거부해서 실패하는 것이고, 그래서 **예비 모델의 파라미터 수용 여부를 미리 확인**해야 Fallback이 성립한다.

## 아직 모르는 것

- Router에서 예비 모델마다 다른 파라미터(예: temperature를 빼는 설정)를 주는 방법. 강의에서는 Router의 역할까지만 다뤘다.

## 한 줄 정리

`completion`이 모델 교체를 문자열 하나로 만들고, FastAPI가 그 함수에 주소를 붙이며, 문자열 교체 덕분에 Fallback이 가능하다. 다만 Fallback은 **예비 모델이 같은 인자를 받을 때만** 성립한다.
