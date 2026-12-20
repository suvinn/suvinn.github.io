---
title: "[TIL] 랭체인 기초 — 부품과 체인, 실행 방식"
date: 2026-12-17 23:45:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangChain]
---

> KT AI Academy 「Agentic AI — Agent 개요」 중 02 랭체인 기초를 복습했다.
> 손으로 짜던 지시문 조립 · 형식 강제 · 파싱 · 검증 · 재시도가 랭체인에서는 **프롬프트 템플릿 · 모델 · 구조화 출력** 세 부품과 `|` 하나로 접힌다. 다만 도구 호출 반복문은 여전히 손에 남는다.
{: .prompt-info }

## 1. 손으로 짠 호출 코드는 왜 길었나

FAQ 질문에 `{"topic": ..., "answer": ...}` 모양으로 답을 받으려고 litellm만으로 짜면, 손이 맡는 일이 다섯 가지다.

| 손이 맡는 일 | 무엇을 하나 |
|---|---|
| 지시문 조립 | 역할 지시 + FAQ + "반드시 JSON 하나만 출력하라" + 형식 예시를 문자열로 이어 붙인다 |
| 코드 펜스 제거 | 모델이 응답을 코드 블록으로 감싸 보내면 벗겨 낸다 |
| JSON 파싱 | `json.loads`, 실패하면 `JSONDecodeError` 처리 |
| 필드 검증 | `FaqAnswer(**data)`, 실패하면 `ValidationError` 처리 |
| 재시도 | 3회까지 다시 부르며 직전 오류를 질문에 덧붙인다 |

이렇게 길어진 이유는 **출력 형식이 문장으로만 강제되기 때문**이다. 모델이 그 문장을 지킬지는 응답을 받아 보기 전까지 알 수 없어서, 받은 뒤에 펜스 제거 · 파싱 · 검증 · 재시도가 줄줄이 붙는다. pydantic이 맡는 건 이 중 **필드 검증 하나뿐**이고, 형식 강제(문장)와 파싱(손)은 바깥에 남는다. 결국 질문 하나를 다루는 줄은 두 줄이고, 나머지는 전부 형식을 지키게 만드는 줄이었다.

## 2. 랭체인 1.0 부품 지도

같은 일을 부품 셋으로 다시 만들면 두 줄이 된다. 결과도 같다.

```python
llm = init_chat_model("gpt-5.6-luna", model_provider="litellm")
chain = prompt | llm.with_structured_output(FaqAnswer)
```

| 부품 | 받아서 → 하는 일 → 넘기는 것 |
|---|---|
| 프롬프트 템플릿 | FAQ와 질문 → 고정된 지시문의 빈칸에 끼운다 → 메시지 묶음 |
| 모델 | 메시지 묶음 → 한 번 호출한다 → 응답 |
| 구조화 출력 | 응답 → 정해진 형식의 칸을 채우게 한다 → `topic`, `answer` |

예전부터 듣던 용어들이 1.0에서 어디에 놓였는지가 헷갈리기 쉬워서 정리해 둔다.

| 용어 | 뜻 | 1.0에서의 자리 |
|---|---|---|
| 체인 (Chain) | 부품 여러 개를 순서대로 이어 붙인 실행 단위. 앞 부품의 출력이 뒤 부품의 입력이 된다 | `\|`로 이어 붙인 것이 곧 체인. `LLMChain` 같은 **전용 클래스만** `langchain-classic`으로 옮겨 갔다 |
| 프롬프트 템플릿 | 고정 문장 + 실행할 때 채우는 빈칸 | `ChatPromptTemplate`으로 그대로 남았다 |
| Output Parser | 응답 문자열을 자료 구조로 바꾸고, 어긋나면 실패로 처리하는 부품 | pydantic 스키마를 모델에 **직접 물리는** 구조화 출력(`with_structured_output`)이 표준. 파서를 따로 붙이던 자리가 스키마 하나로 접혔다 |
| LCEL | 부품을 `\|`로 잇는 조립 표기 | **현행 문법**(`langchain-core`). 물러난 건 LCEL이 아니라 `LLMChain` 류 클래스다 |

구조화 출력이 손 코드의 다섯 줄을 없애는 방식은 "될 때까지 다시 돌리기"가 아니다. 받을 모양(스키마)을 **모델에 물려 보내서**, 형식을 지키라는 문장도, 파싱도, 검증도 따로 쓰지 않게 만드는 것이다. 그래서 `.invoke()`의 결과가 문자열이 아니라 `FaqAnswer` 객체로 돌아오고, `out.topic`처럼 필드로 바로 꺼낸다.

## 3. 체인 조립과 실행

### 4단계 조립

```python
class FaqAnswer(BaseModel):                      # ① 받을 답의 규격
    topic: str
    answer: str
llm = init_chat_model("gpt-5.6-luna", model_provider="litellm")   # ② 모델
prompt = ChatPromptTemplate.from_messages([      # ③ 지시문 틀
    ("system", "너는 시설 안내 담당자다. 아래 FAQ만 근거로 답한다.\nFAQ: {faq}"),
    ("user", "{question}"),
])
chain = prompt | llm.with_structured_output(FaqAnswer)            # ④ 조립
out = chain.invoke({"faq": FAQ_CONTEXT, "question": "몇 시까지 여나요?"})
```

- 스키마의 필드를 바꾸면 돌아오는 자료 구조도 그대로 따라 바뀐다.
- `model_provider`는 호출 경로를 정한다. 모델 이름만 바꾸면 나머지는 그대로다.
- **`invoke`에 넘기는 딕셔너리의 키는 템플릿 빈칸 이름과 같아야 한다.** `{question}` 자리에 `"q"`로 넘기면 빈칸을 채우지 못한다.

### 함수도 부품이다

부품의 자격은 "입력 하나를 받아 값 하나를 돌려준다"뿐이라서, 평범한 파이썬 함수도 `|`로 이을 수 있다.

```python
def to_notice(out: FaqAnswer) -> str:
    return f"[{out.topic}] 안내: {out.answer}"

chain = prompt | llm.with_structured_output(FaqAnswer) | to_notice
```

템플릿 앞에서 질문을 다듬거나, 모델 뒤에서 필요한 부분만 꺼내거나, 체인 끝에서 다음 단계가 받을 형태로 바꿀 때 쓴다. **체인의 결과는 마지막 부품의 반환값**이므로 이 체인은 `str`을 돌려주고, `to_notice`를 빼면 `FaqAnswer`를 돌려준다.

텍스트만 받는 체인에서는 `StrOutputParser()`를 끝에 붙여 `AIMessage`에서 문자열만 꺼낸다. 체인도 부품이라서 `{"draft": explain_chain} | easy_chain`처럼 앞 체인의 출력을 다음 체인의 빈칸으로 흘려보내 설명 → 쉬운 비유 → 영어 번역 같은 여러 단계 체인을 만들 수 있다.

### 같은 체인, 세 가지 실행

| 실행 | 돌려받는 것 | 쓰는 상황 |
|---|---|---|
| `invoke` | 완성된 결과 하나 | 결과 전체가 있어야 다음 일을 할 때 |
| `stream` | 조각의 연속 | 답이 만들어지는 동안 화면에 흘려보낼 때 |
| `ainvoke` | 완성된 결과 하나 (비동기) | 여러 호출을 동시에 걸어 두고 기다릴 때 |

체인은 그대로 두고 부르는 방법만 바꾼다. 단, 스트리밍은 **모델을 `streaming=True`로 초기화하고, 실행을 `.stream()`으로 불러야** 한다. 둘 중 하나라도 빠지면 조각으로 오지 않는다.

## 4. 같은 도구 호출 루프, 랭체인 문법으로

섹션 01에서 손으로 짠 도구 호출 루프를 랭체인 부품으로 바꾸면 이렇게 대응한다.

| 손 루프 (litellm) | 랭체인 |
|---|---|
| 도구 설명 JSON 스키마 27줄 | `@tool(parse_docstring=True)` — 독스트링이 설명, `Args:`가 인자 설명이 된다 |
| `completion(..., tools=TOOL_SCHEMA)` | `llm_tools = llm.bind_tools([...])` 후 `llm_tools.invoke(messages)` |
| `{"role": "user", ...}` 딕셔너리 | `HumanMessage`, `AIMessage`, `ToolMessage` 객체 |
| `json.loads(call.function.arguments)` | 필요 없음 — `call["args"]`가 처음부터 딕셔너리 |
| `TOOLS[name](**args)` | `TOOLS[call["name"]].invoke(call["args"])` — 도구도 부품이라 `invoke`로 부른다 |

`bind_tools`는 원래 `llm`을 바꾸지 않고, 호출할 때마다 도구 명세를 함께 보내는 새 모델 객체를 돌려준다. `tool_calls`가 비면 최종 답이라는 판정 위치도 손 루프와 같다. **도구 스키마와 등록은 두 줄로 줄지만, 도구 호출 반복문은 그대로 손에 남는다.**

## 실습: 무엇을 만들었나

- **랭체인 첫 만남 (ex01 s0)**: 딕셔너리 메시지를 `SystemMessage` · `HumanMessage`로 바꿔 `llm.invoke()`로 부르고, 돌아온 `AIMessage`에서 `.content`와 토큰 사용량을 읽었다. 스팸 분류를 `label: Literal["spam", "pass"]` 스키마로 받아, 두 값 중 하나만 오는 `SpamCheck` 객체를 얻었다. `@tool`로 만든 `multiply`, `add` 도구를 `bind_tools`로 묶고 `ToolMessage`로 결과를 되먹이는 왕복도 해 봤다.
- **구름월드 안내 체인 (ex02)**: 같은 `prompt | llm | …` 골격에 함수 끼워 넣기(질문 다듬기, 화면 형식), `invoke`와 `stream`의 첫 조각 도착 시간 비교, `ainvoke`로 질문 5건 동시 실행을 차례로 얹었다. **부품과 순서는 그대로 두고, 끼우는 함수나 부르는 방법만 바꾼다**는 게 공통 설계다.

## 헷갈렸던 포인트

- **손 코드에서 pydantic이 JSON 형식 강제까지 해 준다고 생각했다.** pydantic이 하는 건 필드 검증뿐이다. 형식 강제는 지시문 속 문장이 하고(지킬지는 모른다), 펜스 제거와 `json.loads`는 손이 한다.
- **구조화 출력을 "형식이 맞을 때까지 다시 돌리는 것"으로 이해했다.** 실제로는 스키마를 모델에 물려 보내서, 형식 문장 · 파싱 · 검증 줄 자체가 스키마 선언 하나로 대체되는 것이다.
- **`to_notice`를 끝에 붙인 체인의 결과를 `FaqAnswer`라고 답했다.** 체인의 결과는 마지막 부품의 반환값이라 `str`이다. `FaqAnswer`는 `to_notice`를 뺐을 때의 결과다.
- **스트리밍 연습에서 `for chunk in stream_chain.invoke(...)`로 썼다.** 글자가 하나씩 찍혀 스트리밍처럼 보였지만, `invoke`가 다 받아 온 문자열을 글자 단위로 돈 것뿐이었다. 스트리밍은 `.stream()` 호출과 `streaming=True` 초기화, 두 가지가 모두 있어야 한다.

## 한 줄 정리

> 랭체인은 "형식을 지키게 만드는 줄"을 부품과 스키마로 접는다. 체인은 `|`로 이은 부품의 줄이고, 실행 방법만 바꿔 invoke · stream · ainvoke로 부른다.
{: .prompt-tip }
