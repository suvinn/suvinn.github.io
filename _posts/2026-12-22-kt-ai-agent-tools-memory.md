---
title: "[TIL] Agent 도구 연결과 메모리 — ToolNode, tools_condition, thread_id"
date: 2026-12-22 21:50:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph]
---

> KT AI Academy 「Agentic AI — 에이전틱 워크플로우 ①」 중 01 Agent 도구 연결, 02 Agent 메모리를 복습했다.
> 도구는 LLM이 **부를지 정하고** 그래프가 **실행한다**. 메모리는 체크포인터가 State를 **저장하고** `thread_id`가 **어느 대화인지 가른다**.
{: .prompt-info }

## 1. 도구(Tool)와 만드는 법

**도구**는 Agent가 일을 하려고 호출하는 외부 함수다. LLM은 학습한 데이터만 알기 때문에 오늘 날씨 같은 최신 정보나 정확한 계산은 도구에 맡긴다.

- **외부 도구**: 라이브러리가 제공한다. 웹 검색 도구 `TavilySearch`가 그 예다.
- **Custom Tool**: 함수에 `@tool`을 붙여 직접 만든다.

```python
@tool
def parking_fee(minutes: int, has_ticket: bool = False) -> str:
    """구름월드 주차 요금을 계산하는 도구.
    minutes : 주차 시간(분), has_ticket : 자유이용권 구매 여부"""
    free = 240 if has_ticket else 30
    fee = min(500 * math.ceil(max(0, minutes - free) / 10), 15000)
    return f"{fee:,}원"
```

docstring은 도구 설명이 되고, 타입 힌트는 인자 규격이 된다. LLM은 이 설명을 읽고 도구를 부를지, 인자에 무엇을 넣을지 정한다. 요금 계산 규칙은 코드에 있으니 LLM은 질문에서 시간과 이용권 여부만 뽑으면 된다.

## 2. 도구를 그래프에 연결하기

- **`bind_tools(tools)`**: 도구 이름, 설명, 인자 규격을 LLM에 알려 준다. 도구가 필요하면 LLM의 응답에 `tool_calls`가 생긴다.
- **`ToolNode(tools)`**: `tool_calls`에 적힌 도구를 실행하고 결과를 `ToolMessage`로 돌려주는 노드다.
- **`tools_condition`**: LangGraph가 제공하는 조건 분기 함수다. 마지막 메시지에 `tool_calls`가 있으면 `tools`로, 없으면 END로 보낸다.

```python
tools = [parking_fee, tavily_tool]
llm_tools = llm.bind_tools(tools)

builder.add_node("chatbot", chatbot)
builder.add_node("tools", ToolNode(tools))
builder.add_edge(START, "chatbot")
builder.add_conditional_edges("chatbot", tools_condition)
builder.add_edge("tools", "chatbot")      # 결과를 보고 다시 판단
```

도구를 한 번 쓰는 질문의 메시지는 이렇게 쌓인다.

> Human(질문) → AI(`tool_calls`) → Tool(실행 결과) → AI(최종 답변)

chatbot 노드는 두 번 실행된다. 첫 번째는 도구를 부르기로 정하고, 두 번째는 결과를 보고 답변을 쓴다.

**도구 목록은 `bind_tools`와 `ToolNode`에 똑같이 넣어야 한다.** 한쪽에만 넣으면 증상이 다르다.

| 도구가 빠진 곳 | 일어나는 일 |
|---|---|
| `ToolNode` | LLM은 도구를 부르지만 실행할 수 없어, 오류 문장이 `ToolMessage`로 돌아온다 |
| `bind_tools` | LLM이 도구가 있는 줄 몰라 부르지 않는다. 오류도 없다 |

## 3. 메모리: 체크포인터와 thread_id

메모리가 없으면 `invoke`를 할 때마다 새 대화가 시작된다. "2시간 주차하면 얼마예요?" 다음에 "자유이용권을 샀으면 얼마예요?"라고 물어도 앞의 2시간을 모른다.

- **체크포인터(Checkpointer)**: 실행 중인 State를 단계마다 Snapshot으로 저장하는 단기 메모리다.
- **`thread_id`**: 대화를 구분하는 식별자다. 같은 `thread_id`로 실행하면 저장된 State에 새 메시지가 이어 붙는다.
- **장기 메모리(Store)**: 여러 대화에 걸쳐 정보를 쌓는 저장소다. 이번 과정에서는 단기 메모리만 쓴다.

```python
graph = builder.compile(checkpointer=MemorySaver())

config = {"configurable": {"thread_id": "customer_01"}}
graph.invoke({"messages": "2시간 주차하면 얼마예요?"}, config)
graph.invoke({"messages": "자유이용권을 샀으면 얼마예요?"}, config)
```

노드와 엣지는 그대로 두고 `compile`과 `invoke`에 하나씩만 더하면 된다.

저장된 내용은 `get_state(config)`로 가장 최근 State를, `get_state_history(config)`로 단계별 Snapshot을 최근 것부터 볼 수 있다. Snapshot의 `next`는 다음에 실행할 노드이고, `()`이면 실행이 끝난 상태다.

| | MemorySaver | SqliteSaver |
|---|---|---|
| 저장 위치 | RAM | SQLite 파일 |
| 다시 시작하면 | 사라진다 | 남는다 |
| 용도 | 실습, 테스트 | 개인 프로젝트, 시연 |

## 실습: 무엇을 만들었나

- **주차 요금 도구 Agent**: `parking_fee`와 웹 검색을 연결했다. 주차 질문에는 `parking_fee`, 날씨 질문에는 웹 검색이 호출됐다. 그래프에 넣기 전에 도구만 먼저 실행해 2시간 4,500원, 이용권 구매 후 5시간 3,000원, 10시간 15,000원(하루 최대)을 확인했다.
- **연속 질문**: 같은 그래프에 체크포인터만 붙였다. 고객 A의 두 번째 질문은 `{'minutes': 120, 'has_ticket': True}`로 호출돼 0원이 나왔다. `thread_id`가 다른 고객 B가 같은 질문을 하자 주차 시간을 되물었다.

## 헷갈렸던 포인트

- **메시지 순서를 Human → Tool → AI로 적었다.** 도구를 부르겠다는 결정도 LLM의 응답이라 AI 메시지로 남는다. chatbot 노드가 두 번 실행되니 AI 메시지도 두 개다.
- **`ToolNode`에 없는 도구를 부르면 에러로 멈춘다고 생각했다.** 실제로는 오류 문장이 `ToolMessage`에 담겨 LLM에 돌아가고, 그래프는 계속 돈다.
- **`tools`를 chatbot 대신 END로 이으면 최종 답변 키에 도구 결과가 들어간다고 생각했다.** 답변 키는 chatbot 노드만 쓰고, 도구를 부르는 AI 메시지는 본문이 비어 있다. 그래서 답변 키는 빈 문자열이고, 도구 결과는 `messages`에만 있다.
- **공개할 챗봇에 `MemorySaver`를 그대로 둔 것을 놓쳤다.** `thread_id`를 고정하면 모든 고객이 기억을 공유한다는 건 찾았지만, 서버를 다시 시작하면 대화가 모두 사라진다는 점은 못 봤다.
- **마지막 메시지만 LLM에 넘기면 그게 AI의 이전 답변일 거라고 생각했다.** 새 입력이 먼저 `messages` 뒤에 붙고 노드가 실행되므로, 마지막 메시지는 방금 한 질문이다. 이전 대화는 저장돼 있어도 LLM에 넘기지 않으면 기억하지 못한다.

## 한 줄 정리

> LLM은 도구를 고르고 `ToolNode`가 실행하며, 결과는 다시 LLM에게 돌아가야 답변이 된다. 메모리는 `thread_id`별로 State를 저장하지만, LLM이 기억하는 건 노드가 넘겨준 메시지뿐이다.
{: .prompt-tip }
