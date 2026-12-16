---
title: "[voca-note] 다시 틀리면 처음부터: 복습 간격을 세는 방식"
date: 2026-12-16 22:25:00 +0900
categories: [개발 일지, voca-note]
tags: [devlog, voca-note, 간격 복습, 보충 문제]
---

> 손으로 쓴 단어 노트를 찍어 올리면 AI가 헷갈리는 표현을 성격별로 나누고 복습 문제를 만들어 주는 앱, **voca-note**를 만들고 있습니다.
> 오늘은 코드를 고치지 않고 문제만 풀었습니다. 풀다가 "복습에서 또 틀리면 3일·7일은 언제부터 세지?"가 궁금해져서 로직을 확인했고, 12/17 보충 문제 10개를 만들었습니다.
{: .prompt-info }

## 오늘 한 일

**1. Day 12를 하루 늦게 풀었습니다**

어제 일지에는 "오늘 밤 Day 12 당일 세트를 푼다"고 적었지만, 실제로는 오늘 '어제 당일 세트'로 풀었습니다. 전날 당일 세트를 못 풀면 다음 날 하루 분량 안에서 그 세트가 먼저 자리를 잡고, 복습은 그만큼 줄어듭니다. 그래서 오늘 복습 세트는 20문제가 아니라 12문제였고, 남은 8문제는 '복습 더 하기'로 나왔습니다.

| 세트 | 결과 |
| --- | --- |
| 어제 당일 세트 (Day 12) | 15문제 중 13 |
| 복습 세트 | 12문제 중 9 |
| 복습 더 하기 | 8문제 중 8 |

**2. 다시 틀리면 간격은 어디서부터 셀까**

복습을 하다가 궁금한 게 생겼습니다. 복습에서 또 틀린 단어는, 틀린 걸 맞힌 다음부터 3일·7일을 새로 세는 걸까요?

앱의 복습 로직을 확인해 보니 그렇게 되어 있었습니다. 한 항목은 이 순서로 움직입니다.

| 지금 | 결과 | 다음에 볼 날 |
| --- | --- | --- |
| 처음 풀 때 | 맞힘 | 3일 뒤 |
| 아무 단계 | 틀림 또는 '헷갈려요' | 다음 날 (보충 문제) |
| 틀린 다음 날 | 맞힘 | 맞힌 날부터 3일 뒤 |
| 3일 뒤 복습 | 맞힘 | 그날부터 7일 뒤 |
| 7일 뒤 복습 | 맞힘 | 졸업 (가끔 점검 문제로만) |

7일 뒤 복습에서 틀려도 '다음 날 → 3일 → 7일'을 처음부터 다시 밟습니다. '확실해요'를 눌렀던 단어도 점검 문제에서 틀리면 마찬가지입니다. 7일은 처음 공부한 날이 아니라 3일 뒤 복습을 맞힌 날부터 셉니다.

어제 틀리고 오늘 보충 문제를 맞힌 advocate(옹호자)로 보면 12/19에 다시 나오고, 그때 맞히면 12/26, 거기서도 맞히면 졸업입니다.

**3. 같은 자리를 세 번 틀린 accountable to**

accountable to / for는 12/13, 12/15, 오늘까지 세 번 연속 같은 자리에서 틀렸습니다. 세 번 모두 보고할 사람 앞에 to 대신 for를 골랐습니다. 그래서 아직 3일 단계에 들어가지 못하고 내일 다시 나옵니다.

보충 문제를 같은 빈칸 모양으로 세 번 냈는데도 틀린 거라, 내일은 모양을 바꿨습니다. 전치사를 고르는 대신 "Ms. Ito is **accountable to** the regional director"의 뜻이 '~에게 보고하고 설명할 의무가 있다'인지 '~에 대해 책임이 있다'인지 고르게 했습니다.

**4. 12/17 보충 10개**

| 이유 | 개수 | 항목 |
| --- | --- | --- |
| 오늘 틀림 | 5 | be capable of, prevent vs hinder, accountable to, well-deserved advancement, concentrate A on B |
| 다시 볼 차례인데 낼 문제가 없음 | 5 | be entitled to, disturbing, be required for, fascinated, stagnant |

12/17 복습 세트는 20문제이고 보충 10개가 모두 들어갑니다.

## 오답 노트

| 문제 | 고른 답 | 정답 | 판단 기준 |
| --- | --- | --- | --- |
| The new printer is capable ___ printing 50 pages per minute. | to | of | 뒤가 -ing면 capable of. to는 be able to do 쪽 |
| Regular maintenance helps ___ costly equipment failures. | hinder | prevent | 아예 일어나지 않게 막으면 prevent, 늦추면 hinder |
| All outside contractors are accountable ___ the city council, which reviews their work every quarter. | for | to | 보고할 사람·기관 앞은 to, 책임질 일 앞은 for. 세 번째 |
| After ten years of hard work, Mr. Tan received a well-deserved ___ to senior engineer. | advantage | advancement | to senior engineer가 붙는 건 승진(advancement) |
| The team decided to concentrate ___ efforts on improving customer service. | on its | its | concentrate A on B. 뒤에 on B가 있으면 빈칸은 목적어 자리 |

## 다음

- 12/17 복습 세트를 풀고, 그 기록으로 12/18 보충 문제를 만듭니다.
- accountable to를 뜻으로 물었을 때는 맞히는지 봅니다.
- Day 13을 공부해 노트 사진을 올리고, 정리해서 당일 세트를 만듭니다.

## 한 줄 정리

다시 틀린 단어는 '다음 날 → 3일 → 7일'을 처음부터 다시 밟는다는 걸 확인했고, 같은 자리를 세 번 틀린 단어는 묻는 모양을 바꿨습니다.
