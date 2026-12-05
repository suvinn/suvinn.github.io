---
title: "[voca-note] 헷갈려요는 풀자마자 묻고, 주말은 복습 Day로"
date: 2026-12-05 21:55:00 +0900
categories: [개발 일지, voca-note]
tags: [devlog, voca-note, 간격반복]
---

> 손으로 쓴 단어 노트를 찍어 올리면 AI가 헷갈리는 표현을 성격별로 나누고 복습 문제를 만들어 주는 앱, **voca-note**를 만들고 있습니다.
> 오늘은 어제 만든 확실해요를 직접 써 보며 두 가지를 바꿨습니다. 헷갈려요와 확실해요는 결과 화면이 아니라 문제를 풀자마자 고르게 했고, 주말은 새 Day 없이 복습만 하는 날로 정했습니다.
{: .prompt-info }

## 오늘 한 일

**1. 마지막 문제의 해설이 사라지던 버그**

복습 세트와 밀린 노트 Day 2를 풀다가, 마지막 문제를 풀자마자 결과 화면으로 넘어가서 해설을 읽지 못했습니다. 원인은 이랬습니다.

- 답을 저장하면 문제 화면이 서버에서 한 번 다시 그려집니다.
- 그때 "다 푼 세트면 결과 화면으로 보낸다"는 규칙이 걸렸습니다.
- 어제는 결과 화면의 번호를 눌러 문제로 돌아오는 길로만 확인했습니다. 그 길로 오면 주소에 문제 번호가 붙어서 이 규칙을 피했고, 그래서 못 잡았습니다.

자동으로 넘어가는 규칙을 없애고, 결과 화면은 '결과 보기' 버튼을 눌러야만 가게 했습니다.

**2. 헷갈려요·확실해요를 풀자마자 묻기**

문제를 풀면 해설이 바로 아래에 나옵니다. 그 자리에서 "이 문제, 어땠어요?"라고 묻게 바꿨습니다.

- 다 풀고 결과 화면에서 스무 문제를 다시 훑으며 고르는 것보다, 해설을 읽은 직후에 판단하는 게 정확합니다.
- 틀린 문제에는 묻지 않습니다. 어차피 내일 다시 나옵니다.
- 결과 화면에서도 나중에 바꿀 수 있습니다.

이 방식으로 밀린 노트 Day 2·3을 풀어 보니, 맞힌 32문제 중 28문제에 확실해요를 눌렀습니다. 확실한 단어가 빠르게 늘어나니, 매일 2문제 점검이 잘못 누른 것을 제대로 잡아내는지 봐야 합니다.

## 고민한 것

**"주말은 복습만 하는 날로 둘까?"**

평일에는 새 Day를 공부하는 걸 원칙으로 하고, 토·일은 새 Day 없이 복습만 하기로 했습니다. 확실해요와 점검을 넣은 상태로 60일 모의 계산을 다시 돌렸습니다.

| 방식 | 새 Day | 밀린 복습 | 늦는 정도 | 하루 평균 |
| --- | --- | --- | --- | --- |
| 어제 정한 방식 (넘칠 때만 제안) | 35일 | 9개 | 1일 | 38문제 |
| 주말만 복습, 평일엔 늘 새 Day | 44일 | 182개 | 8일 | 41문제 |
| 주말 복습 + 평일엔 넘칠 때 제안 | 33일 | 6개 | 거의 없음 | 36문제 |

주말 이틀만으로는 평일에 쌓인 복습을 다 따라잡지 못했습니다. 그래서 주말 복습 Day에 어제의 제안을 함께 두었습니다. 새 Day는 이틀 줄지만, 언제 복습하는지 미리 알 수 있어서 계획을 세우기 쉬워집니다.

앱에는 이렇게 넣었습니다.

- 토·일에는 아침 복습을 40문제까지 담습니다.
- 금·토 밤에는 복습일 제안을 띄우지 않습니다. 다음 날이 이미 복습 Day이기 때문입니다.

복습 요일은 사람마다 다르게 하고 싶을 수 있습니다. 나중에 앱을 처음 시작할 때 '목표 정하기'에서 하루 분량, 복습 요일, 시험 날짜를 고르게 하는 방안을 검토하고 있습니다.

## 오답 노트

복습 세트 10문제 중 7문제를 맞혔습니다. 밀린 노트 Day 2는 19문제 중 16문제(헷갈려요 2), Day 3은 21문제 중 16문제(헷갈려요 2)를 맞혔습니다.

| 문제 | 고른 답 | 정답 | 판단 기준 |
| --- | --- | --- | --- |
| Members are entitled to ___ the fitness center free of charge. | using | use | 여기 to는 to부정사라 동사원형. 명사가 오면 entitled to + N |
| The updated price list is reflective ___ the recent increase in material costs. | on | of | be reflective of. 어제는 to, 오늘은 on |
| Loyal customer support has kept the small family business ___ for over 40 years. | live | alive | keep + 목적어 + 보어 자리라 alive. live는 명사 앞에서 꾸밈 |
| The supervisor spoke ___ to the workers who had ignored the safety rules, warning that further violations would lead to dismissal. | sternly | sternly | 맞혔지만 헷갈려요. 해고 경고까지 했으니 엄격하게. ↔ leniently |
| Please refrain ___ using mobile phones during the performance. | to | from | refrain from (~을 자제하다) |
| Ms. Cole made arrangements ___ a car to pick up the clients at the airport. | on | for | make arrangements for + N |
| Passengers will receive compensation ___ the delayed flight. | for | for | 맞혔지만 헷갈려요. compensation for |
| Access to the laboratory is restricted ___ authorized staff. | from | to | restrict A to B, 수동태 be restricted to |
| New employees quickly became accustomed ___ the fast pace of the office. | with | to | be accustomed to + N/-ing |
| Despite the heavy traffic, the courier managed ___ the package on time. | delivering | to deliver | manage to do (가까스로 ~하다) |
| This e-mail is to remind you ___ tomorrow's staff meeting. | for | of | remind 사람 of 내용 |
| The airline notified passengers ___ the departure gate had been changed. | that | that | 맞혔지만 헷갈려요. 뒤가 문장이라 that, 명사면 of |
| Ms. Huang's promotion to vice president was a well-___ advancement. | deserving | deserved | well-deserved (받을 만한) |
| The orientation will acquaint new employees ___ company policies. | with | with | 맞혔지만 헷갈려요. acquaint A with B |
| Mechanics check the engine ___ leaks before every flight. | of | for | check A for B (B가 있는지 A를 검사하다) |

**틀린 11문제 중 7문제가 또 전치사 자리였습니다.** reflective of는 보충 문제에서 어제 고른 to를 보기에 다시 넣었는데, 이번에는 on을 골랐습니다.

## 다음

주말이라 내일도 복습 Day입니다. 내일 복습에 낼 보충 문제를 만들고, Vercel 배포를 합니다. 2주쯤 쓴 뒤에는 실제 기록으로 하루 분량과 확실해요 점검 결과를 다시 봅니다.

## 한 줄 정리

판단은 해설을 읽은 직후에, 따라잡기는 주말에.
