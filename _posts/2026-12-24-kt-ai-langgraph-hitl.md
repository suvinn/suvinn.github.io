---
title: "[TIL] Human-in-the-Loop"
date: 2026-12-24 22:00:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph, HITL]
---

> KT AI Academy 「Agentic AI — 멀티에이전트」 중 04 HITL(사람 승인)을 복습했다.
> HITL은 그래프를 멈추고 사람의 결정을 받아 이어 가는 구조다. 멈추고 재개하는 문법은 짧다. 어려운 건 **사람이 제대로 판단할 수 있게 무엇을 보여 주느냐**다.
{: .prompt-info }

## 1. HITL이란

**HITL(Human-in-the-Loop)**은 AI의 결정을 사람이 확인하는 단계를 시스템 안에 넣는 것이다. 이체, 이메일 발송, 환불 안내처럼 잘못되면 되돌리기 어려운 일에 쓴다.

LangGraph에서는 사람의 검토를 노드 하나(`human_review`)로 만들고, 결정에 따라 조건 분기로 갈 길을 정한다.

```
START → 생성 → human_review (정지) ─┬─ APPROVE, ABORT → END
          ↑                         └─ REVISE ─┐
          └──────── 의견을 반영해 다시 ────────┘
```

모든 단계에서 사람을 부르면 안전하지만 느리고 번거롭다. 위험한 작업에만 두거나, 여러 승인을 모아 한 번에 처리해서 **안전성과 사용성의 균형**을 맞춘다.

## 2. input()이 아니라 interrupt()

노드 안에서 `input()`으로 기다려도 사람의 답을 받을 수는 있다. 하지만 그래프가 실행 중인 채로 멈춰 있어서 웹 화면이나 메일로 승인받기 어렵다.

`interrupt()`는 멈춘 지점의 State를 저장하고 `invoke`를 끝낸다. 사람의 결정은 그래프 밖에서 받는다.

```python
def human_review(state):
    decision = interrupt({"questions": state["questions"]})   # 여기서 멈춤
    return {"human_decision": decision["decision"], "feedback": decision.get("reason", "")}

graph = builder.compile(checkpointer=MemorySaver())
config = {"configurable": {"thread_id": "resume-001"}}

graph.invoke({"resume_text": text}, config)                     # 멈출 때까지 실행
graph.invoke(Command(resume={"decision": "APPROVE"}), config)   # 재개
```

- `interrupt(값)`의 값은 검토할 사람에게 보여 줄 내용이다. `invoke` 결과의 `__interrupt__`에 담겨 나온다.
- `Command(resume=값)`의 값은 `interrupt()`의 **반환값**이 된다.
- 체크포인터와 **같은 `thread_id`**가 있어야 이어진다. 다른 `thread_id`로 재개해 보니 이어지지 않고 처음부터 새로 실행됐다.

[Supervisor 글](/posts/kt-ai-multi-agent-supervisor/)에서 본 `Command(goto=...)`는 노드가 다음 갈 곳을 정하는 것이고, `Command(resume=...)`는 밖에서 멈춘 그래프를 다시 움직이는 것이다.

> `MemorySaver`는 메모리에만 저장해서 커널이 꺼지면 사라진다. 며칠 뒤에 승인이 올 수도 있는 실제 서비스라면 DB에 저장하는 체크포인터가 필요하다.
{: .prompt-warning }

## 3. 재개하면 노드가 처음부터 다시 돈다

재개는 멈춘 줄이 아니라 **그 노드의 첫 줄부터** 다시 실행한다. 질문을 만들고, REVISE로 한 번 고치고, APPROVE하면 노드는 이렇게 실행된다.

| `invoke` | 실행된 노드 |
|---|---|
| ① 처음 실행 | 생성 → 검토(정지) |
| ② REVISE로 재개 | **검토** → 생성 → 검토(정지) |
| ③ APPROVE로 재개 | **검토** → 끝 |

LLM을 부르는 건 생성 노드뿐이라 REVISE가 n번이면 호출은 1 + n번이다.

그래서 `interrupt` 앞에 LLM 호출을 두면 안 된다. 노드를 줄이려고 답변 작성과 검토를 하나로 합쳤다고 해 보자.

```python
def refund_and_review(state):
    draft = llm.invoke([...]).content
    decision = interrupt({"answer": draft})
    return {"answer": draft, "human_decision": decision["decision"]}
```

APPROVE로 재개하는 순간 `draft`를 다시 만든다. 여섯 번씩 돌려 봤다.

| | LLM 호출 | 승인한 답변과 전달된 답변 |
|---|---|---|
| 한 노드로 합침 | 2번 | 6번 모두 **다름** |
| 노드를 나눔 | 1번 | 6번 모두 같음 |

합치면 담당자는 A를 승인했는데 고객은 B를 받는다. 오류도 나지 않는다. 비용보다 이게 더 큰 문제다. **아무도 확인하지 않은 답이 승인된 답으로 나간다.**

## 4. 실습: 환불 답변 승인

놀이공원의 환불 문의에 답변 초안을 쓰고, 담당자가 승인해야 전달되는 Agent를 만들었다. 기준이 되는 안내문은 이렇다.

- 이용일 전날까지 취소하면 전액 환불
- 이용일 당일 취소는 50%
- 이용 개시 후에는 환불 없음
- 기상 악화로 야외 어트랙션의 절반 이상이 멈춘 날은 당일 취소도 전액 환불

내가 담당자가 되어 REVISE로 한 번 고치게 한 다음 승인했다. 그래프는 설계대로 멈추고 이어졌다. 그런데 승인한 최종 답변의 마지막 문장이 틀려 있었다.

> 이용 전 취소는 **언제든지** 전액 환불 가능하니 참고해 주세요.

당일 취소는 이용 전이어도 50%다. 첫 답변에는 없던 문장이 고치면서 들어왔고, 나는 그대로 승인했다. 담당자에게 보여 준 건 문의와 답변뿐이었다. 비교할 기준이 화면에 없었다.

```python
# 고치기 전
interrupt({"question": state["question"], "answer": state["answer"]})
# 고친 뒤: 기준이 되는 안내문을 함께 보여 준다
interrupt({"question": state["question"], "answer": state["answer"], "안내문": REFUND_INFO})
```

### LLM에게 먼저 걸러 달라고 하면

사람에게 가기 전에 LLM이 안내문과 대조하게 하면 어떨까. 틀린 최종 답변을 지침을 바꿔 가며 10번씩 판정시켜 봤다.

| 지침 | 틀린 답변을 잡은 횟수 |
|---|---|
| 안내문과 다르면 fail (판정부터 출력) | 0번 |
| 문장마다 안내문을 옮겨 적고 비교한 뒤 판정 | 7번 |
| 위 지침 + "언제든지"처럼 조건을 없애는 표현을 전날, 당일, 이용 개시 후에 각각 대입 | 10번 |

맞는 답변은 세 지침 모두 10번 다 통과시켰다. 근거를 먼저 쓰게 하니 나아졌다. 다만 마지막 지침은 답이 어디서 틀렸는지 **알고 나서** 쓴 것이다. 다음에 나올 다른 실수까지 잡는다는 뜻은 아니다. LLM 검토는 사람의 일을 줄여 줄 뿐 대신하지는 못한다.

## 헷갈렸던 포인트

- **재개하면 어디서 이어지나.** REVISE로 재개하면 바로 생성 노드로 간다고 생각했다 → `human_review`가 처음부터 한 번 더 실행되고, 이번에는 `interrupt()`가 결정을 돌려주면서 끝까지 간다. 그다음에 생성 노드로 간다.
- **첫 `invoke`가 하는 일.** 사람의 결정까지 받아 온다고 생각했다 → 검토할 내용을 내놓고 멈추는 데까지다. 결정은 다음 `invoke`에서 `Command(resume=...)`로 들어간다.

## 한 줄 정리

> 사람을 넣는다고 저절로 안전해지지 않는다. 승인한 것이 그대로 나가야 하고, 승인하는 사람 앞에 비교할 기준이 있어야 한다.
{: .prompt-tip }
