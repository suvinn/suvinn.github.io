---
title: "[TIL] RAG Agent와 CRAG — 검색 도구와 검색 노드, 판정, 재작성, 웹 검색"
date: 2026-12-22 22:30:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, RAG, LangGraph]
---

> KT AI Academy 「Agentic AI — 에이전틱 워크플로우 ①」 중 03 RAG 기반 Agent 구성, 04 CRAG를 복습했다.
> RAG를 그래프로 만들 때는 **검색할지를 누가 정하는지**부터 고른다. CRAG는 거기에 **검색 결과를 믿어도 되는지** 확인하는 단계를 더한다.
{: .prompt-info }

## 1. RAG를 그래프로 만드는 두 방법

**RAG**는 질문과 관련된 문서를 찾아 LLM에 함께 넘기고, 그 문서를 근거로 답하게 하는 방식이다. LangGraph로는 두 가지로 만들 수 있다.

```
검색 도구 방식: START → chatbot ⇄ tools → END
검색 노드 방식: START → retrieve → generate → END
```

| | 검색 도구 방식 | 검색 노드 방식 |
|---|---|---|
| 검색 여부 | LLM이 정한다 | 코드가 항상 검색한다 |
| 검색 결과가 담기는 곳 | `messages`의 `ToolMessage` | State의 `context` |
| 메시지 순서 | Human → AI → Tool → AI | Human → AI |
| 인사말이 들어오면 | 검색 없이 답할 수 있다 | 그래도 검색한다 |
| 어울리는 곳 | 계산, 조회 도구를 함께 쓸 때 | 모든 질문이 문서 질문일 때 |

검색 노드 방식에서 날씨를 물으면 검색 결과에 고객센터 운영시간이 담겼다. 유사도 검색은 관련이 있든 없든 **가까운 순서로 k개**를 돌려주기 때문이다. 결과가 있다는 것과 답할 근거가 있다는 것은 다르다.

## 2. CRAG: 검색 결과를 확인하고 고친다

**CRAG**(Corrective RAG)는 검색한 문서로 답할 수 있는지 판정하고, 부족하면 질의를 고쳐 다시 검색하는 구조다.

```
START → retrieve → grade_documents ─┬─ yes → generate → END
           ↑                        ├─ no, 재시도 가능 → rewrite → retrieve
           └────────────────────────┤
                                    └─ no, 상한 도달 → web_search → generate
```

[RAG 에이전트 서비스](/posts/kt-ai-rag-agent-service/)에서는 같은 구조를 반복문으로 만들었다. 이번에는 단계마다 노드로 나누고, 상한에 닿으면 웹 검색으로 넘어가게 했다.

State에서 중요한 건 질문을 두 개로 나눈 것이다.

- **`question`**: 사용자의 원래 질문. 바뀌지 않는다. 판정, 재작성, 웹 검색, 답변의 기준이다.
- **`query`**: 벡터 DB 검색에 쓰는 질의. 재작성할 때마다 바뀐다.

## 3. 판정: 애매하면 no

```python
result = llm.invoke([sys_msg, hu_msg]).content.strip().lower()
grade = result if result in ("yes", "no") else "no"
```

목록에 없는 값은 모두 no로 처리한다. 틀렸을 때의 피해가 다르기 때문이다. 잘못된 no는 검색을 한 번 더 하면 되지만, 잘못된 yes는 근거 없는 답이 그대로 나간다.

판정 지침도 구체적이어야 한다. "문서로 답할 수 있으면 yes"라고만 하면, 연간이용권의 **혜택**만 있는 문서로 **가격** 질문에 yes가 나올 수 있다. "질문한 값이 문서에 직접 나올 때만 yes"처럼 기준을 적는다.

## 4. 재작성, 상한, 웹 검색

```python
MAX_RETRY = 2

def route_grade(state):
    if state["grade"] == "yes":
        return "generate"
    if state["retry"] < MAX_RETRY:
        return "rewrite"
    return "web_search"
```

- **`rewrite`**: 원래 질문과 앞 질의를 함께 주고 다른 표현을 만들게 한다. 앞 질의를 모르면 같은 질의를 또 만들 수 있다. `retry`도 1 올린다.
- **`web_search`**: 결과를 벡터 DB와 같은 `Document` 형식으로 바꿔 `documents`에 넣는다. 그래서 `generate`는 고칠 필요가 없다.

판정이 계속 no면 검색과 판정 3번, 재작성 2번, 웹 검색과 답변이 1번씩 실행된다. LLM 호출은 6번으로, 첫 판정이 yes일 때의 2번보다 세 배 많다.

## 실습: 무엇을 만들었나

- **이용정책 CRAG**: 반품 배송비 질문은 첫 판정에서 yes가 나와 바로 답했다. 날씨 질문은 재작성 2번을 거쳐 웹 검색으로 답했다.
- **출처 표시**: `web_search`가 State의 `source`에 `"web"`을 적고, 답변 노드가 마지막 줄에 출처를 붙인다. LLM에게 쓰게 하지 않고 코드로 붙여서 빠지거나 바뀔 일이 없다.

```python
mark = "이용정책" if state.get("source", "db") == "db" else "웹 검색"
return {"messages": result, "answer": result.content + f"\n[출처: {mark}]"}
```

**CRAG가 못 막은 질문도 있었다.** 이용정책에 없는 "VIP 회원 생일 쿠폰"을 묻자, 웹에서 찾은 영화관과 놀이공원 쿠폰까지 모아 답했다. 내부 정보는 다른 회사 자료로 답하지 말라고 지침에 적었는데도 그랬다.

- 판정 노드는 벡터 DB의 검색 결과만 확인한다. 웹 결과와 최종 답변은 확인하지 않는다.
- 지침은 LLM에게 하는 부탁이라 지켜지지 않을 수 있다.
- 그래서 내부 정보 질문은 웹 검색으로 가는 **경로 자체를 막고** 담당자에게 넘기는 편이 확실하다.

## 헷갈렸던 포인트

- **검색 노드 방식에도 Tool 메시지가 있다고 생각했다.** 이 방식은 도구를 쓰지 않는다. 검색 결과는 `context`에 담기고 메시지는 Human → AI 두 개뿐이다.
- **판정이 no면 답변을 다시 만든다고 생각했다.** 다시 하는 것은 답변이 아니라 검색이다. 질의를 고쳐 문서를 다시 찾는다.
- **`retrieve`가 `question`으로 검색하면 생기는 문제를 놓쳤다.** 재작성한 `query`가 쓰이지 않아 같은 문서만 나오고, 상한까지 헛돈 뒤 웹 검색으로 간다. 오류가 나지 않아 찾기 어렵다.
- **청크를 나눌 때 `separator`를 빠뜨렸다.** `CharacterTextSplitter`의 기본 구분자는 빈 줄인데, PDF에서 뽑은 텍스트에는 빈 줄이 없었다. 한 쪽이 통째로 청크 하나가 되어 5개만 저장됐고, 재입장 질문에 엉뚱한 조항으로 답했다. `separator="\n"`을 넣자 17개로 나뉘고 재입장 조항이 검색 상위 3개에 들어왔다.
- **벡터 DB 폴더를 커널이 켜진 채 지웠다.** 이전 연결이 남아 있어 다시 만들 때 에러가 났다. 커널을 다시 시작하고, 폴더를 지운 뒤 실행해야 한다.

## 한 줄 정리

> CRAG는 검색 결과를 확인할 뿐 답변까지 보증하지 않는다. 꼭 지켜야 하는 선은 지침에 적는 데서 끝내지 말고 그래프의 경로로 막는다.
{: .prompt-tip }
