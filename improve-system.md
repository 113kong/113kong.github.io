---
title: 클로드가 내 실수에서 배우게 하는 /improve-system
url: https://113kong.github.io/improve-system
tags: [쇼츠, 실전 가이드]
date_modified: 2026-12-29T00:00:00+09:00
---

# 클로드가 내 실수에서 배우게 하는 /improve-system

클로드 코드는 대화를 내 컴퓨터의 ~/.claude/projects 폴더에 남겨요. 그 기록에서 반복 실수와 손작업을 찾게 하는 스킬이에요.

## 두 번만 붙여 넣으면 돼요

1.

### 1스킬 만들기

클로드 코드에 통째로 붙여 넣어요

아래 내용 그대로 ~/.claude/skills/improve-system/SKILL.md 파일을 만들어 줘. --- name: improve-system description: 지난 클로드 코드 대화 기록에서 반복 실수, 반복해서 한 말, 손으로 하는 반복 작업을 찾아 고칠 방법을 제안한다. 사용자가 /improve-system 이라고 치거나 "내가 자꾸 반복하는 게 뭐야" 라고 물을 때 쓴다. --- # improve-system ## 읽기 - ~/.claude/projects 아래 *.jsonl 가운데 최근 7일 것만 본다. 사용자가 날짜 수를 말하면 그만큼. - 파일을 통째로 읽지 않는다. 짧은 파이썬으로 내가 친 말, 도구 오류, 중간에 멈춘 곳만 뽑는다. - 비밀번호, 토큰, 키처럼 보이는 글자는 ***로 가린다. 어디에도 보내거나 저장하지 않는다. ## 찾기 두 번 넘게 나온 것만 센다. 1. 내가 고쳐 달라고 다시 말한 실수 2. 여러 대화에서 똑같이 설명한 내용 3. 매번 손으로 순서대로 시키는 작업 ## 보고 열 줄 안으로. 줄마다 날짜, 내가 한 말, 고칠 방법(CLAUDE.md에 넣을 한 줄 / 새 스킬 / 자동 실행)을 적는다. 시간을 가장 많이 아끼는 것부터. ## 적용 내가 번호를 골라 승인한 것만 만든다. 만들기 전에 파일 내용을 먼저 보여 준다. 있던 줄은 지우지 않는다.

이 글은 113에서 새로 썼어요. 영상 원작자의 파일이 아니에요.

2.

### 2돌리기

일주일에 두 번

/improve-system

30일치를 보려면 /improve-system 30일

## 알아 두세요

- 클로드 코드는 오래된 기록을 지워요(기본 30일). 더 남기려면 settings.json의 cleanupPeriodDays를 늘리세요.
- 읽은 내용은 평소 대화처럼 클로드에게 전달돼요. 기록에 비밀번호나 키를 붙여 넣은 적이 있으면 조심하세요.

## 영상

[유튜브에서 보기](https://www.youtube.com/shorts/awpG7EpeKIk)

## 출처

- [클로드 자가개선 홍익인간](https://www.youtube.com/shorts/ipgFGpqunxs)

12월 27일에 공식 페이지 설명으로 확인했어요. 직접 써 본 후기는 아니에요.

---
원문: https://113kong.github.io/improve-system
