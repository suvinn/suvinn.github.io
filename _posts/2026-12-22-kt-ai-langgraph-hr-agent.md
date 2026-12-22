---
title: "[TIL] 인사규정 Agent 만들기 — 라우팅, 답변 검토, 피드백을 넣은 재작성 반복"
date: 2026-12-22 18:00:00 +0900
categories: [부트캠프, KT AI Academy]
tags: [KT AI, LangGraph]
---

> KT AI Academy 「Agentic AI — LangGraph 기초」의 종합 실습이다. 직원 인사 문의를 분류해 담당 노드가 인사규정 조항을 근거로 답하는 Agent를 만들었다.
> 라우팅만 있을 때는 쉬웠는데, 검토와 재작성을 붙이자 **엣지 하나, 타입 표기 하나** 때문에 그래프가 멈추거나 끝없이 돌았다.
{: .prompt-info }

## 1. 무엇을 만들었나

```
START → classify ─┬─ 휴직 → leave      ─┐
                  ├─ 승진 → promotion  ─┤
                  ├─ 보직 → transfer   ─┼→ review ─┬─ 적합 → END
                  ├─ 정년 → retire     ─┘          ├─ 부적합 → 같은 담당 노드
                  │                                └─ 재작성 2회 초과 → hr_desk
                  └─ 기타·예외 값 → hr_desk → END
```

- **classify**: 문의 유형을 하나만 출력하는 분류 노드다.
- **담당 노드**: 자기가 맡은 조항만 시스템 메시지에 넣고, 그 범위에서 조항 번호를 인용해 답한다.
- **review**: 답변이 조항 번호를 인용했는지 확인하는 검토 노드다.
- **hr_desk**: 규정으로 답할 수 없는 문의를 인사팀 담당자에게 넘기는 노드다. LLM을 부르지 않고 고정 문장을 낸다.

## 2. 라우팅: 허용 값 확인과 기본 경로를 한 줄로

```python
def route(state):
    category_map = {"휴직": "leave", "승진": "promotion", "보직": "transfer"}
    return category_map.get(state["category"], "hr_desk")
```

`.get()`의 두 번째 값이 기본 경로다. "기타"도, LLM이 목록에 없는 값을 낸 경우도 모두 `hr_desk`로 간다. 테스트 문의 5개가 모두 기대한 노드로 갔다.

## 3. 경로 추가: 기존 함수를 다시 쓴다

정년 문의를 받는 `retire` 노드를 추가했다. 조건 분기 함수는 **정년만 먼저 확인하고 나머지는 `route`에 맡긴다.**

```python
def route_retire(state):
    if state["category"] == "정년":
        return "retire"
    return route(state)
```

처음에는 `route`의 매핑을 통째로 복사해서 정년만 더했다. 동작은 같지만, 그러면 기존 경로가 바뀔 때 두 곳을 고쳐야 한다.

## 4. 검토: LLM의 판단을 세 번 거른다

review는 `{'판단': '부적합', '피드백': '...'}` 형태의 딕셔너리를 문자열로 내고, `ast.literal_eval`로 변환한다.

```python
parsed = ast.literal_eval(result.content)
review_result = parsed.get("판단", "부적합")       # 키가 빠지면 부적합
if review_result not in ("적합", "부적합"):         # 목록 밖의 값이면 부적합
    review_result = "부적합"
if review_result == "부적합":
    retry_count += 1
feedback = parsed.get("피드백", "")                # 키가 빠지면 빈 값
```

확실하지 않으면 모두 부적합으로 처리한다. 부적합이면 카운터가 올라가므로, 이상한 값이 계속 나와도 상한에서 끝난다.

## 5. 재작성: 피드백은 State로 전달한다

같은 지시로 다시 쓰면 같은 이유로 또 떨어지기 쉽다. 그래서 검토 이유를 담당 노드의 시스템 메시지에 넣었다. 담당 노드 4개는 역할과 조항만 다르고 구조가 같아서, 하나씩 고치지 않고 **노드 함수를 만들어 주는 함수**로 묶었다.

```python
def make_agent(role, rules):
    def agent(state: HRLoopState):
        feedback = state.get("feedback", "")       # 첫 답변에서는 빈 값
        sys_msg = SystemMessage(f"""# 역할: 인사팀 {role} 안내 담당
        # 지침: 조항 범위에서 근거 번호를 인용해 답변, 피드백이 있으면 반영
        # 피드백: {feedback}
        # 조항: {rules}""")
        result = llm.invoke([sys_msg, state["messages"][0]])
        return {"messages": result, "answer": result.content}
    return agent

builder.add_node("leave", make_agent("휴직", LEAVE_RULES))
```

## 6. 되돌아가는 길과 끝나는 길

```python
def route_after_review(state):
    if state["review_result"] == "적합":
        return "done"
    if state["retry_count"] > MAX_RETRY:           # MAX_RETRY = 2
        return "hr_desk"
    return route_retire(state)                     # 같은 담당 노드로
```

엣지는 이렇게 나눴다.

- 담당 노드 4개 → `review`
- `hr_desk` → `END`

`hr_desk`는 검토를 받지 않는다. 반복을 끝내려고 가는 곳이라, 여기서 다시 review로 이어지면 끝나지 않는다.

## 7. 상한 초과 경로를 코드 수정 없이 테스트하기

LLM이 조항을 잘 인용하면 부적합 경로는 거의 실행되지 않는다. 그래서 **검토 호출만 가로채 항상 부적합을 돌려주는 가짜 LLM**으로 바꿔 돌렸다. 담당 노드는 진짜 LLM을 그대로 쓴다.

```python
class FakeReviewLLM:
    def __init__(self, real):
        self.real = real
    def invoke(self, messages):
        if "인용 검토 AI" in messages[0].content:   # review의 호출만 가로챔
            return AIMessage("{'판단': '부적합', '피드백': '조항 번호를 인용하세요'}")
        return self.real.invoke(messages)
```

```
classify → promotion → review(부적합 1) → promotion → review(부적합 2)
        → promotion → review(부적합 3) → hr_desk
```

처음 답변 1번에 재작성 2번, 모두 3번 답한 뒤 담당자에게 넘어갔다.

## 헷갈렸던 포인트

- **되돌아갈 때 노드 이름이 아니라 유형 이름을 돌려줬다.**
  - 처음 코드: 부적합이면 `state["category"]`를 반환했다. 값이 "승진"이라 조건부 엣지에 없는 이름이었고 `KeyError`가 났다.
  - 고친 코드: 유형을 노드 이름으로 바꿔 주는 `route_retire(state)`를 반환한다.
  - 적합 경로만 실행해 봐서 몰랐다. 분기는 모든 갈래를 한 번씩 돌려 봐야 한다.
- **`hr_desk`도 review로 연결했다.** 상한을 넘어 `hr_desk`로 가도 다시 review로 돌아가고, 또 부적합이면 `hr_desk`로 간다. 카운터가 있어도 끝나지 않는 구조였다.
- **review에서 피드백을 저장했는데 왜 담당 노드에서 또 꺼내는지 몰랐다.** 노드끼리는 값을 직접 주고받지 않고 State로만 주고받는다. review는 State에 **쓰고**, 담당 노드는 State에서 **읽는다**.
- **노드 함수의 State 타입에 없는 키는 노드에 전달되지 않는다.** `feedback`은 `HRLoopState`에만 있다. 담당 노드의 인자를 `HRState`로 적으면 피드백이 늘 빈 값인데 오류도 나지 않는다.
- **카운터가 있으면 `recursion_limit`은 필요 없는 줄 알았다.** 필수는 아니다. 하지만 카운터는 재시도 횟수를 정하는 업무 규칙이고, `recursion_limit`은 `hr_desk` 사례 같은 연결 실수를 막는 안전장치다. 이 그래프의 가장 긴 정상 경로가 8단계이므로 15 정도면 넉넉하다.

## 한 줄 정리

> 반복을 붙일 때는 되돌아가는 길보다 끝나는 길을 먼저 확인한다. 적합, 상한 초과, 예외 값까지 갈래마다 한 번씩 돌려 봐야 그래프가 정말 끝나는지 알 수 있다.
{: .prompt-tip }
