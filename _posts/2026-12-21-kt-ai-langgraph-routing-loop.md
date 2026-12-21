---
title: "[TIL] AI Agent 기본 패턴 — 라우팅과 반복, 허용 값 확인과 반복 상한"
date: 2026-12-21 23:35:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph]
---

> KT AI Academy 「Agentic AI — LangGraph 기초」 중 04 AI Agent 기본패턴을 복습했다.
> 라우팅은 조건부 엣지로 **갈 곳을 나누고**, 반복은 그 갈림길 하나를 **앞 노드로 되돌린다**. 둘 다 LLM이 낸 값을 그대로 믿지 않는 장치(허용 값 확인, 반복 상한)가 있어야 안전하게 돈다.
{: .prompt-info }

## 1. 기본 패턴 세 가지

- **순차**: 노드를 한 방향으로 잇는다. 앞 노드의 결과를 State로 넘긴다(요약 → 분류 → 답장).
- **라우팅(Routing)**: 입력이나 조건에 따라 서로 다른 노드로 갈라진다.
- **반복(Loop)**: 조건을 만족할 때까지 앞 노드로 되돌아가 다시 실행한다.

## 2. 라우팅: router 노드, 조건 분기 함수, 조건부 엣지

- **router 노드**: 다음에 실행할 노드를 정하고, 그 결정을 State에 저장하는 노드다. 규칙으로 정할 수도, LLM에게 맡길 수도 있다.
- **조건 분기 함수**: State를 읽어 **다음 노드 이름(문자열)**을 돌려주는 함수다. 노드가 아니므로 State를 바꾸지 않는다.
- **조건부 엣지**: 조건 분기 함수가 돌려준 값을 보고 실제로 이동할 노드를 고른다.

```python
def condition(state):                    # 조건 분기 함수
    return state["next_agent"]

builder.add_conditional_edges("router", condition,
    {"new_member": "new_member",          # 반환값 : 이동할 노드 이름
     "customer_service": "customer_service"})
```

반환값과 노드 이름이 같으면 딕셔너리는 생략할 수 있다.

담당자를 한 명 늘릴 때 고칠 곳은 세 군데다. `add_node`로 노드 추가, router의 지침과 허용 값에 새 이름 추가, 조건부 엣지 딕셔너리에 한 줄 추가. 허용 값만 빼먹으면 오류 없이 기본 담당자로 가 버리고, 딕셔너리만 빼먹으면 갈 곳이 없어 오류가 난다.

## 3. LLM이 낸 값은 그대로 믿지 않는다

```python
answer = result.content.strip()                       # 앞뒤 공백·줄바꿈 제거
if answer not in ("new_member", "customer_service"):
    answer = "customer_service"                       # 예외 값 → 기본 경로
```

- `strip()`이 없으면 `"new_member\n"`처럼 끝에 줄바꿈이 붙은 값이 딕셔너리 키와 맞지 않는다.
- 허용 값 확인이 없으면 목록 밖의 값이 조건부 엣지까지 가서, 갈 노드를 찾지 못하고 실행이 멈춘다.

**어디서 확인하느냐에 따라 State에 남는 값이 다르다.** router 노드 안에서 고치면 State에도 고친 값이 저장된다. 조건 분기 함수 안에서 확인하면 이동만 기본 경로로 하고, State에는 LLM이 낸 원래 값이 남는다. 조건 분기 함수는 State를 바꾸지 않기 때문이다.

## 4. 반복: 되돌아가는 엣지와 상한

반복은 라우팅의 변형이다. 조건부 엣지의 갈림길 하나가 앞 노드로 돌아간다. 그래서 끝없이 돌 수 있고, **상한이 반드시 필요하다.**

```python
MAX_RETRY = 2                                  # 상한은 상수로

def condition(state):
    if state["satisfied"] == "적합" or state["loop_count"] > MAX_RETRY:
        return "done"
    return "retry"

builder.add_conditional_edges("review", condition, {"done": END, "retry": "summary"})
```

State에는 카운터 `loop_count`만 두고, 되돌아가는 대상인 summary 노드가 실행될 때마다 1씩 올린다. 검토가 계속 부적합이면 카운터는 1 → 2 → 3이 되고, 3이 상한 2를 **넘는 순간** 끝난다. 요약은 최대 1 + 2 = 3번이다.

## 5. 상한을 관리하는 두 가지 방법

| 구분 | State 카운터 | `recursion_limit` |
|---|---|---|
| 목적 | 업무 규칙("세 번까지만 다시 써 봐") | 무한 반복을 막는 안전장치 |
| 상한에 닿으면 | 정한 경로로 정상 종료 | `GraphRecursionError`로 중단 |
| 설정 위치 | State + 조건 분기 함수 | `invoke`의 config |

```python
from langgraph.errors import GraphRecursionError
try:
    graph.invoke(state, {"recursion_limit": 20})
except GraphRecursionError:
    print("반복 상한 초과")
```

`recursion_limit`은 한 번 실행에서 허용하는 최대 단계 수다. 기본값이 10007이라 사실상 제한이 없으니 직접 정해 두는 게 좋다. 요약·검토를 세 번씩 도는 그래프는 6단계가 필요하므로, 상한을 4로 주면 오류로 멈춘다.

## 실습: 무엇을 만들었나

- **담당 노드 교체·추가**: 고정 문장을 내던 담당 노드를 LLM 답변으로 바꿀 때는 router와 그래프 구조는 두고 노드에 연결한 함수만 바꿨다. 환불 담당자는 위의 세 군데를 고쳐 추가했다.
- **구름월드 문의 라우팅**: classify → route → guide·refund·lost·counselor. 담당 노드마다 자기 안내문을 시스템 메시지에 넣어 그 범위에서만 답하게 했다. 불만·기타·예외 값은 상담원 연결(counselor)로 보낸다.
- **추가 실습**: 인사말 경로는 "잡담"만 먼저 가려내고 나머지는 기존 `route`를 그대로 불러서, 기존 경로를 건드리지 않았다. 불만 긴급도 분기는 불만이면 대상·긴급도를 딕셔너리로 뽑은 뒤 한 번 더 갈라, 안전 문제만 바로 상담원에 연결한다.
- **LLM이 판단하는 검토 노드**: 원문과 요약을 함께 주고 적합·부적합 중 하나만 내게 했다. 허용 값이 아니면 부적합으로 처리한다.
- **업무 이메일 Router + 반복**: 라우팅과 반복을 한 그래프에 넣었다. 부적합이면 검토 이유를 담당 노드 시스템 메시지에 피드백으로 넣어 router부터 다시 돈다. 같은 지시로 다시 쓰면 같은 이유로 또 떨어지기 쉽기 때문이다. 검토용 모델은 판정이 덜 흔들리게 temperature 0.1로 따로 뒀다.

## 헷갈렸던 포인트

- **조건 분기 함수가 State를 고친다고 생각하지 않았지만, 결과를 적을 때 놓쳤다.** "분실물입니다"는 counselor로 가지만 category에는 "분실물입니다"가 그대로 남는다. 경로는 고쳐도 기록은 고쳐지지 않는다.
- **예외 값을 상담원에게 보내는 이유를 "범용적이라서"라고 했다.** 예외 값은 분류가 불확실하다는 신호다. 특정 안내문으로만 답하는 노드에 보내면 엉뚱하거나 지어낸 답이 나올 수 있으니, 확실하지 않은 건 사람에게 넘긴다.
- **반복이 끝났을 때 카운터를 2라고 했다.** 카운터는 summary가 돌 때마다 오르고, `> MAX_RETRY`가 돼야 멈춘다. 그래서 3번 돌고 카운터도 3이다. `>=`로 바꾸면 2번에서 멈춘다.

## 한 줄 정리

> 라우팅은 갈 곳을 나누고 반복은 돌아갈 곳을 만든다. LLM이 낸 값은 허용 값으로 걸러 기본 경로로 보내고, 되돌아가는 길에는 업무 규칙인 카운터와 안전장치인 recursion_limit을 함께 둔다.
{: .prompt-tip }
