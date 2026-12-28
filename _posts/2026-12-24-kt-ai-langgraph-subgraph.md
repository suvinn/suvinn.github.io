---
title: "[TIL] 서브그래프"
date: 2026-12-24 21:00:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph, 멀티에이전트]
---

> KT AI Academy 「Agentic AI — 멀티에이전트」 중 03 서브그래프를 복습했다.
> 서브그래프는 따로 만든 그래프를 다른 그래프의 노드로 쓰는 것이다. 중요한 건 붙이는 문법보다 **부모와 서브그래프가 무엇을 주고받느냐**다.
{: .prompt-info }

## 1. 왜 서브그래프로 만드나

**서브그래프**는 컴파일한 그래프를 다른 그래프의 노드 하나로 쓴 것이다. 도구를 골라 쓰며 반복하는 에이전트(agent ⇄ tools) 하나가 서브그래프 하나가 된다.

한 Agent에 도구를 전부 넣으면 지침이 길어지고, 답이 틀렸을 때 어느 정보원의 문제인지 찾기 어렵다. 에이전트를 나누면 **하나씩 따로 돌려 본 다음** 연결할 수 있다.

예제는 쇼핑몰 고객센터다. `terms_agent`는 약관을, `web_agent`는 웹을 검색한다. 둘은 구조가 같고 도구와 지침만 다르다.

```python
sub = StateGraph(MessagesState)
sub.add_node("agent", terms_node)
sub.add_node("tools", ToolNode([terms_search]))
sub.add_edge(START, "agent")
sub.add_conditional_edges("agent", tools_condition)
sub.add_edge("tools", "agent")
terms_agent = sub.compile()
```

## 2. 부모 그래프에 붙이는 두 가지 방법

| | 방법① 공유 State | 방법② 개별 State |
|---|---|---|
| 부모 State | 서브그래프와 같음 (`MessagesState`) | 결과를 담을 키가 따로 있음 |
| 붙이는 법 | 컴파일한 그래프를 그대로 `add_node` | 래퍼 함수 안에서 `invoke` |
| 부모에 남는 것 | 도구 호출을 포함한 메시지 전부 | 마지막 답만 |
| 쓰는 경우 | 에이전트가 하나이거나 기록이 모두 필요할 때 | 에이전트가 여러 개이고 결과를 따로 관리할 때 |

방법①은 한 줄이면 된다.

```python
builder.add_node("terms_agent", terms_agent)   # 그래프가 곧 노드
```

방법②는 **래퍼 함수**를 둔다. 부모 State로 입력을 만들고, 서브그래프를 `invoke`하고, 마지막 답만 꺼내 돌려준다.

```python
def call_terms_agent(state):
    out = terms_agent.invoke({"messages": [HumanMessage(state["question"])]})
    return {"terms_result": out["messages"][-1].content}

def call_web_agent(state):
    q = f"{state['question']}\n(참고: 약관 확인 결과 - {state['terms_result']})"
    out = web_agent.invoke({"messages": [HumanMessage(q)]})
    return {"web_result": out["messages"][-1].content}
```

### 메시지 수로 보면

에이전트가 도구를 한 번 쓰면 메시지가 3개 늘어난다. **도구 호출(AIMessage), 도구 결과(ToolMessage), 답(AIMessage)**이다. 두 에이전트를 차례로 연결하면 이렇게 된다.

| | 방법① | 방법② |
|---|---|---|
| `web_agent`가 받는 메시지 | 4개 (질문 + `terms_agent`의 3개) | 1개 (래퍼가 만든 질문) |
| 끝났을 때 부모의 `messages` | 7개 | 0개 (`terms_result`, `web_result`만 채워짐) |

방법①은 앞 에이전트의 검색 원문까지 다음 에이전트가 모두 읽는다. 에이전트가 늘수록 뒤쪽의 컨텍스트가 길어진다. 방법②는 필요한 결과만 넘긴다.

## 3. 서브그래프는 건네준 것만 안다

예제 질문은 "단순 변심 반품 배송비가 다른 쇼핑몰보다 비싼 편인가요?"다. 약관에서 왕복 6,000원을 확인한 다음 웹에서 다른 쇼핑몰과 비교해야 하니, 엣지로 순서를 고정한다.

래퍼에서 약관 결과를 붙이는 부분을 빼고 질문만 넘기면 어떻게 될까. 직접 돌려 봤다.

| `web_agent`에 넘긴 것 | 답 |
|---|---|
| 질문만 (4번) | 다른 쇼핑몰의 요금이나 "쇼핑몰마다 다르다"는 일반론만 말한다. 우리 쪽 금액을 몰라 비교하지 못한다 |
| 질문 + 약관 결과 (2번) | 6,000원을 다른 쇼핑몰의 금액과 비교해 "비슷하거나 조금 높은 편"이라고 답한다 |

6,000원은 부모 State의 `terms_result`에 그대로 있다. 그래도 `web_agent`는 쓰지 못한다. 서브그래프의 State는 부모와 별개이고, `invoke`에 넣어 준 것만 들어가기 때문이다. 부모 State를 읽을 수 있는 건 래퍼 함수다. 그래서 **래퍼가 무엇을 넣어 주느냐가 서브그래프의 답을 정한다.**

## 4. 실습: FAQ와 이용규정 나누기

놀이공원 고객센터의 정보원 두 개를 에이전트로 나눴다. `classify`가 문의를 보고 하나를 고른다.

```
START → classify ─┬─ faq   → faq_agent ───→ END
                  └─ rules → rules_agent ─→ END
```

유모차 대여와 환불은 FAQ로, 재입장과 도시락 반입은 이용규정으로 가서 테스트 문의 네 개의 내용은 모두 맞았다. 그런데 `faq_agent`가 답 끝에 붙인 **카테고리가 원본과 달랐다.**

실습 요구사항은 아니었지만, 답의 출처를 보여 주려고 지침에 "category(예: 이용정보)를 함께 표시"라고 적었다. 하지만 검색 도구는 본문만 돌려주고 있었다.

```python
return "\n\n".join(d.page_content for d in docs)
```

카테고리는 `metadata`에 들어 있어서 LLM에게 가지 않는다. LLM은 모르는 값을 표시하라는 지시를 받고 그럴듯한 말을 지어냈다. 도구가 카테고리도 함께 돌려주게 고쳤다.

```python
return "\n\n".join(f"[{d.metadata['category']}] {d.page_content}" for d in docs)
```

10번씩 돌린 결과다.

| 문의 | 원본 카테고리 | 고치기 전 | 고친 뒤 |
|---|---|---|---|
| 유모차 대여되나요? | 편의시설 | 편의시설 6번, 이용정보 4번 | 편의시설 10번 |
| 자유이용권 환불되나요? | 티켓 | 환불 6번, 이용정보 4번 | 티켓 10번 |

환불 문의는 고치기 전에 한 번도 맞지 않았다. "이용정보"는 지침에 예로 적어 둔 말이다. 3장과 같은 이야기다. LLM은 건네받은 것만 안다. **표시하라고 시킨 정보는 도구 결과에 들어 있어야 한다.**

> `page_content`에 카테고리를 넣어 고칠 수도 있다. 이때는 벡터 DB를 새로 만들어야 한다. 저장된 DB가 있으면 그대로 불러오는 코드라, 문서만 고치면 예전 내용이 계속 검색된다.
{: .prompt-warning }

## 5. 안쪽을 들여다보는 방법

- `get_graph(xray=True)`: 서브그래프 안의 agent ⇄ tools까지 펼쳐 그린다.
- `stream(..., subgraphs=True)`: 안쪽 단계의 실행 순서까지 출력한다. `()`는 부모, 이름이 든 튜플은 서브그래프 안이다.

방법②는 부모에 결과만 남으니, 답이 이상할 때 안쪽을 보려면 이런 방법이 필요하다.

## 헷갈렸던 포인트

- **도구를 한 번 쓰면 메시지가 몇 개 늘어나나.** 도구 결과와 답, 2개라고 생각했다 → 도구를 부르겠다는 AIMessage가 먼저 하나 더 있다. 모두 3개다.
- **방법②에서 부모의 `messages`.** 질문과 답들이 남는다고 생각했다 → 래퍼가 결과 키만 돌려주니 `messages`는 비어 있다.
- **약관 결과를 안 넘기면.** 임의로 답을 지어낼 거라고 생각했다 → 돌려 보니 우리 쪽 금액을 지어내지는 않았다. 대신 비교하지 못하고 일반론으로 답했다.

## 한 줄 정리

> 서브그래프는 건네준 것만 안다. 나눈 다음에는 무엇을 넘기고 무엇을 돌려받을지를 정해야 한다.
{: .prompt-tip }
