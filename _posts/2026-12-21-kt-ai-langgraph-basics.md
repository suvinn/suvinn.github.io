---
title: "[TIL] LangGraph 기본 구조 — 노드·엣지·State, 구축 4단계, 구조화 출력"
date: 2026-12-21 20:10:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph]
---

> KT AI Academy 「Agentic AI — LangGraph 기초」 중 02 LangGraph 기본구조를 복습했다.
> LangGraph는 에이전트의 흐름을 **노드와 엣지로 그린 그래프**로 만든다. 노드끼리는 State라는 약속된 딕셔너리로만 값을 주고받고, 각 노드는 **자기가 바꿀 키만** 돌려준다.
{: .prompt-info }

## 1. 구성 요소: 노드, 엣지, 조건부 엣지, State

- **노드(Node)**: 작업이나 판단 하나를 맡는 단위다. 파이썬 함수로 만든다. "문의를 요약한다", "유형을 분류한다"가 각각 노드 하나다.
- **엣지(Edge)**: 한 노드가 끝난 뒤 다음에 갈 노드를 정한다. summarize가 끝나면 무조건 classify로 가는 식이다.
- **조건부 엣지(Conditional Edge)**: 조건에 따라 갈 곳이 갈린다. 분류 결과가 "환불"이면 refund로, 아니면 guide로 간다.
- **State**: 그래프가 지금 들고 있는 값(대화 이력, 중간 결과)을 담아 노드에서 노드로 넘기는 딕셔너리다.

**그래프**는 노드를 엣지로 이어 놓은 자료 구조다. 노드를 하나 지날 때마다 State가 갱신되고, 갱신된 State가 다음 노드로 넘어간다.

## 2. 에이전트를 만드는 4단계

모든 예제와 실습이 같은 순서로 만들어진다.

| 단계 | 하는 일 |
|---|---|
| ① State 정의 · LLM 준비 | State의 키와 타입을 정하고 모델을 만든다 |
| ② 노드 준비 | State를 받아 바꿀 키만 딕셔너리로 돌려주는 함수를 쓴다 |
| ③ 그래프 구성 | `StateGraph`에 노드와 엣지를 넣고 `compile()` 한다 |
| ④ 그래프 실행 | 초기 State로 `invoke()` 하면 최종 State가 돌아온다 |

```python
class SimpleState(MessagesState):      # messages 키가 기본으로 들어 있다
    response: str

def chatbot(state: SimpleState):
    result = llm.invoke(state["messages"])
    return {"messages": result, "response": result.content}

builder = StateGraph(SimpleState)
builder.add_node("chatbot", chatbot)
builder.add_edge(START, "chatbot")
builder.add_edge("chatbot", END)
graph = builder.compile()
result = graph.invoke({"messages": "오늘 서울 기온은?"})
```

- 노드 안은 늘 같은 네 단계다. State에서 필요한 값 꺼내기 → 메시지 만들기 → LLM 부르기 → 바꿀 키 돌려주기.
- `compile()` 전의 `builder`는 설계도다. `compile()`이 연결을 확인하고 실행할 수 있는 그래프로 바꿔 준다.
- 실행 결과 `messages`에는 Human 1개와 AI 1개가 쌓이고, `response`에는 답변 문자열이 들어간다. 날씨 질문에는 "실시간 정보는 모른다"는 답이 나왔다. 이 그래프에는 LLM 노드 하나뿐이고 검색 도구가 없기 때문이다.
- `graph.get_graph().draw_mermaid_png()`로 실행 전에 연결이 의도대로인지 그림으로 확인할 수 있다. 그림 변환에 Mermaid 온라인 서비스를 쓰므로 인터넷이 필요하다.

## 3. State는 노드 사이의 데이터 계약이다

State는 아무나 아무 값이나 넣는 공유 메모리가 아니다. **어떤 키에 어떤 값을 넣을지 노드들이 미리 합의한 계약**이다. 서랍마다 용도가 정해진 서랍장을 떠올리면 된다.

노드는 State 전체를 입력으로 받지만, 돌려줄 때는 **바꿀 키만** 돌려준다. LangGraph가 돌려받은 키만 기존 State에 반영하고, **돌려주지 않은 키는 이전 값 그대로 둔다.** 그래서 State 전체를 다시 만들어 돌려줄 필요가 없다.

반영하는 방식은 키에 따라 두 가지다.

| 구분 | 덮어쓰기 (기본) | 쌓기 |
|---|---|---|
| 대상 | `messages`를 뺀 모든 키 | `messages` |
| 기존 `[a]`에 `[b]`를 돌려주면 | `[b]` | `[a, b]` |

그래서 노드는 새 메시지 하나만 돌려주면 대화가 뒤에 이어 붙는다. 이번 과정의 State는 모두 `MessagesState`를 상속한다. 키마다 반영 방식을 직접 정하는 reducer는 병렬 실행을 다룰 때 나온다.

노드 두 개(핵심 문제점 도출 → 후속 조치 도출)를 거치는 동안 State는 이렇게 바뀐다.

| 키 | 시작 | 노드1 후 | 노드2 후 |
|---|---|---|---|
| messages | Human | Human + AI | Human + AI + AI |
| user_input | – | 입력 원문 | 그대로 |
| key_point | – | 핵심 문제점 | 그대로 |
| action_item | – | – | 후속 조치 2개 |

## 4. 구조화 출력: LLM이 낸 문자열을 리스트·딕셔너리로

LLM의 답은 문자열이다. 다음 노드가 쓰기 좋게 리스트나 딕셔너리로 받는 방법은 두 가지다.

| | 시스템 메시지 + `ast.literal_eval` | `with_structured_output` |
|---|---|---|
| 형식 지정 | 프롬프트에 "딕셔너리만, 코드 블록 없이"와 예시를 적는다 | Pydantic 모델로 지정한다 |
| 결과 | 문자열 → 코드에서 직접 변환 | 지정한 형식의 객체 |
| 허용 값 | 코드에서 따로 확인 | `Literal`로 제한 |
| 약점 | 형식이 어긋나면 변환 오류 | – |

이번 과정은 앞쪽 방식을 쓴다. 이때 두 가지를 챙겨야 한다.

- **형식**: 형식 지시가 없으면 LLM이 문장으로 답하고, `ast.literal_eval`에서 오류가 난다. 예시의 키 이름도 코드가 꺼내는 키와 같아야 한다.
- **값**: `ast.literal_eval`은 문자열을 딕셔너리로 바꿀 뿐, 값이 정해진 목록 안에 있는지는 모른다. 그래서 변환한 뒤 `if category not in CATEGORIES: category = "기타"`로 값을 따로 확인한다.

값 하나로 분기만 할 때는 딕셔너리로 바꿀 필요 없이 문자열을 그대로 비교한다.

## 실습: 무엇을 만들었나

- **구름월드 안내 챗봇** (`START → guide_bot → END`): 노드 하나에 역할, 지침, 안내문 FAQ 3문항을 시스템 메시지로 넣었다. 운영시간은 안내문대로 답하고, 안내문에 없는 주차 요금은 지어내지 않고 고객센터로 안내한다. **답의 범위를 프롬프트로 묶은** 구조다.
- **구름월드 고객 문의 분석** (`START → summarize → classify → reply → END`): 노드마다 읽는 키와 쓰는 키를 나눴다.

| 노드 | 읽는 키 | 쓰는 키 |
|---|---|---|
| summarize | messages | inquiry, summary |
| classify | summary | category, reason |
| reply | inquiry, category, reason | reply |

  classify는 딕셔너리로 답하게 하고 `ast.literal_eval`로 바꾼 뒤 허용 값을 확인한다. 실행 후 최종 State를 열어 각 노드가 자기 키만 채웠는지 확인했다.
- **형식 오류 추적**: classify에서 형식 지시를 빼 보면 LLM이 문장으로 답하고, 변환하는 줄에서 실행이 멈춘다. LangSmith 실행 트리에서 classify가 오류로 표시되고, 바로 앞 LLM 출력이 딕셔너리가 아닌 문장인 것을 볼 수 있었다.

## 헷갈렸던 포인트

- **노드가 바꿀 키만 돌려줘도 되는 이유를 "messages가 쌓이니까"라고만 했다.** 쌓기는 돌려준 키를 *어떻게* 반영하는지의 이야기다. 답의 핵심은 **돌려주지 않은 키는 이전 값이 그대로 남는다**는 것이다.
- **형식 지시를 고치면서 예시 키를 코드와 다르게 적었다.** 예시를 `{"type": ..., "reason": ...}`로 적었는데 코드는 `"유형"` 키를 꺼낸다. 이러면 오류는 안 나지만 category가 늘 "기타"가 된다. 오류가 안 나서 더 늦게 발견되는 버그다.
- **허용 값 확인 줄이 변환 오류를 막는다고 생각했다.** 변환 오류는 형식 문제다. 목록 밖의 값("요금문의")은 오류 없이 그대로 저장된다. 이 줄은 **값**을 확인하는 줄이다.

## 한 줄 정리

> 노드는 함수, 엣지는 순서, State는 약속이다. 노드는 바꿀 키만 돌려주고, LLM에게 받은 값은 형식과 값을 둘 다 확인한 뒤에 State에 넣는다.
{: .prompt-tip }
