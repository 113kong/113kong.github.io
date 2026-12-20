---
title: 클로드 시트(Claude Sheets) — 말 한 줄로 표 만들기
url: https://113kong.github.io/claude-sheets
tags: [클로드, 실전 가이드]
date_modified: 2026-11-23T00:00:00+09:00
---

클로드

# 클로드 시트(Claude Sheets) — 말 한 줄로 표 만들기

2026-11-23 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/uodob_tEwDY)

- 클로드가 탭·수식·서식·드롭다운이 들어간 표를 요청 한 줄로 만들어 주는 새 기능이에요. 2026년 11월 10일에 베타로 나왔어요.
- 클로드가 칸을 고치면 바뀐 칸마다 테두리를 쳐서 무엇이 달라졌는지 보여 줘요. 팀원과 공유해 같이 고칠 수도 있어요.
- 유료 요금제(Pro 이상)면 쓸 수 있고, 다 만든 표는 .xlsx나 CSV로 내려받아요.

## 설치

#### 따로 설치할 것은 없어요

```
claude.ai에서 유료 요금제로 로그인하고, 대화창에 만들고 싶은 표를 말해요.
```

## 쓰는 법

1. claude.ai(웹·데스크톱·모바일)에서 유료 요금제로 로그인해요.
2. "가계부 표 만들어 줘"처럼 원하는 표를 한 줄로 말해요. 탭·수식·드롭다운이 필요하면 같이 적어요.
3. 고칠 곳을 말하면 클로드가 칸을 바꾸고 테두리로 표시해요. 다 되면 .xlsx나 CSV로 내려받아요.

## 바로 쓰는 요청문

```
11월 가계부 표 만들어 줘. 탭은 11월·12월·요약 세 개, 열은 날짜·항목·금액, 항목은 식비·교통·생활·저축 드롭다운, 맨 아래 합계는 수식으로.
```

```
이번 주 할 일 표 만들어 줘. 열은 할 일·담당·마감·상태, 상태는 대기·진행·끝 드롭다운, 마감이 지난 줄은 빨간색으로.
```

```
이 표에서 교통비를 15,500원으로, 생활비를 45,000원으로 고치고 합계가 맞는지 확인해 줘.
```

아직 베타라 기능은 간단한 편이에요(공식 표현: simple spreadsheet functionality). 복잡한 작업은 .xlsx로 받아 엑셀에서 마무리하세요. Team은 기본으로 켜져 있고, Enterprise는 관리자가 조직 설정 > Artifacts에서 켜야 해요.

[Claude Sheets claude.com/resources/articles/sheets-whiteboards-data ↗](https://claude.com/resources/articles/sheets-whiteboards-data)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/uodob_tEwDY)

---
원문: https://113kong.github.io/claude-sheets
