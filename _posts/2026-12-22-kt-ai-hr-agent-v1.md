---
title: "[실습] 인사 Agent v1 — 규정 검색과 대화 기억"
date: 2026-12-22 23:00:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph, RAG]
---

> KT AI Academy 「Agentic AI — 에이전틱 워크플로우 ①」의 종합 실습이다. [지난번에 만든 인사규정 Agent](/posts/kt-ai-langgraph-hr-agent/)에 검색 도구와 대화 기억을 붙이고, 이어서 CRAG 구조로도 바꿔 봤다.
> 같은 "규정에 없는 질문"이라도 **웹에서 찾아도 되는 질문**과 **담당자에게 넘겨야 하는 질문**은 다르다.
{: .prompt-info }

## 1. 무엇이 달라졌나

지난 버전은 조항 몇 개를 시스템 메시지에 직접 적어 두었다. 적어 두지 않은 조항은 답할 수 없고, 앞에서 한 말도 기억하지 못했다.

| | 지난 버전 | v1 |
|---|---|---|
| 규정 | 조항 일부를 시스템 메시지에 적음 | 규정 전체를 벡터 DB에서 검색 |
| 답변 노드 | 휴직, 승진, 보직처럼 유형마다 하나 | `hr_agent` 하나 |
| 날짜 계산 | 없음 | `calc_years` 도구 |
| 대화 기억 | 없음 | 체크포인터 + `thread_id` |

```
START → classify ─┬─ 인사 → hr_agent ⇄ tools (rules_search, calc_years)
                  │            └─ 도구 호출 없음 → END
                  └─ 기타, 예외 값 → hr_desk (담당자 연결) → END
```

## 2. 기본: 라우팅, 도구, 메모리 합치기

```python
def route(state):
    if state["category"] == "인사":
        return "hr_agent"
    return "hr_desk"                       # 기타, 예외 값

builder.add_node("tools", ToolNode(hr_tools))
builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", route, ["hr_agent", "hr_desk"])
builder.add_conditional_edges("hr_agent", tools_condition)
builder.add_edge("tools", "hr_agent")
builder.add_edge("hr_desk", END)
hr_graph = builder.compile(checkpointer=MemorySaver())
```

같은 직원이 이어서 질문하도록 `thread_id`를 고정하고 돌렸다.

| 질문 | 호출된 도구 | 답변 |
|---|---|---|
| 정년은 몇 세인가요? | `rules_search` | 만 55세가 되는 달의 말일 (제39조) |
| 저는 1972-05-10생인데 정년이 언제인가요? | `calc_years` | 2027년 5월 말일 |
| 휴직은 최대 얼마나 할 수 있나요? | `rules_search` | 1년 이내, 기타 사유는 6개월 이내 (제30조) |

두 번째 질문에서는 규정을 다시 검색하지 않았다. 정년 기준은 앞 대화에 있으니 나이만 계산하면 됐다. `thread_id`가 다른 직원이 "저는 정년이 언제인가요?"라고 묻자, 생년월일을 모르니 제39조의 기준만 안내했다.

## 3. 도전 ①: 규정에 없으면 웹 검색

"2026년 최저임금은 얼마인가요?"는 회사 규정이 아니라 법령을 묻는 질문이다. 그래프는 그대로 두고 도구 목록에 웹 검색을, 지침에 한 줄을 더했다.

```python
tavily_search = TavilySearch(max_results=3)
hr_tools_web = [rules_search, calc_years, tavily_search]
llm_hr_web = llm.bind_tools(hr_tools_web)
```

`tavily_search`가 호출됐고 시간당 10,320원이라고 답했다. 다만 웹 정보임을 밝히라는 지침은 정확히 지켜지지 않았다. 고시 번호는 적었지만 웹에서 찾았다는 말은 없었다.

## 4. 도전 ②: 규정에 없으면 담당자에게

이번에는 인사 경로를 CRAG 구조로 바꿨다. **CRAG**는 검색한 문서로 답할 수 있는지 판정하고, 부족하면 질의를 고쳐 다시 검색하는 방식이다. 자세한 내용은 [CRAG를 정리한 글](/posts/kt-ai-rag-agent-crag/)에 있다.

```
인사 → retrieve → grade ─┬─ yes → generate → END
          ↑              ├─ no, 재시도 가능 → rewrite → retrieve
          └──────────────┤
                         └─ no, 상한 도달 → hr_desk → END
```

앞서 배운 CRAG와 두 가지가 다르다.

**판정 이유를 함께 남긴다.** `grade`가 no일 때 이유를 State의 `reason`에 적고, `rewrite`가 그 이유를 보고 질의를 고친다. 무엇이 부족했는지 알아야 다른 방향으로 고칠 수 있다.

```python
try:
    parsed = ast.literal_eval(result.content.strip())
except (ValueError, SyntaxError):
    parsed = {}                        # 형식이 깨지면 no로 처리
grade = parsed.get("grade", "no")
if grade not in ("yes", "no"):
    grade = "no"
return {"grade": grade, "reason": parsed.get("reason", "")}
```

**상한에 닿으면 웹 검색이 아니라 `hr_desk`로 간다.** 회사 규정을 묻는 질문에 웹에서 찾은 다른 회사 이야기로 답하면 안 된다. "육아휴직 급여는 얼마인가요?"는 이렇게 끝났다.

```
classify → retrieve → grade(no) → rewrite → retrieve → grade(no)
        → rewrite → retrieve → grade(no) → hr_desk
```

규정에는 휴직자의 급여를 별도의 급여규정으로 정한다고만 되어 있다. 금액을 지어내지 않고 담당자에게 넘긴 것이 맞는 결과다.

## 5. 두 방식 비교

| | 도전 ① 웹 검색 | 도전 ② CRAG |
|---|---|---|
| 규정에 없을 때 | 웹에서 찾아 답한다 | 담당자에게 넘긴다 |
| 누가 정하나 | LLM이 지침을 보고 정한다 | 코드가 판정값과 횟수로 정한다 |
| 어울리는 질문 | 법령, 일반 정보 | 회사 내부 규정 |

## 헷갈렸던 포인트

- **지침에 도구 이름 대신 변수 이름을 적었다.** 변수 이름은 `tavily_tool`이었지만 LLM이 아는 이름은 `tavily_search`다. LLM은 내 코드의 변수를 보지 못한다. 그래도 도구가 호출돼서 틀린 줄 몰랐다. 변수 이름도 도구 이름과 똑같이 맞췄다.
- **지침을 한 줄 더하면서 기존 지침을 빠뜨렸다.** "검색 결과로 판단할 수 없으면 담당자 확인을 안내"가 사라져 있었다. 오류가 나지 않으니 고치기 전과 비교해 봐야 알 수 있다.
- **LLM이 늘 딕셔너리만 출력할 거라고 생각했다.** 코드 블록으로 감싸거나 `yes`만 출력하면 `ast.literal_eval`에서 에러가 나고 그래프가 멈춘다. 목록 밖의 값은 막았지만, 그 전에 변환이 실패하는 경우를 놓쳤다. 가짜 LLM으로 판정값을 바꿔 가며 돌려 보고 찾았다.

## 아직 모르는 것

- CRAG는 검색 결과만 확인한다. 만들어진 **답변**이 정말 규정에 근거하는지 확인하는 Self-RAG는 개념만 공부했고, 이 Agent에는 아직 붙여 보지 않았다.

## 한 줄 정리

> 답할 근거가 없을 때 어디로 보낼지가 설계의 핵심이다. 일반 정보는 웹으로, 회사 규정은 담당자에게 보낸다.
{: .prompt-tip }
