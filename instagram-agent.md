---
title: 인스타그램 에이전트 스킬 13개 — 인스타 운영 반복 작업 맡기기
url: https://113kong.github.io/instagram-agent
tags: [인스타, 실전 가이드]
date_modified: 2026-11-17T00:00:00+09:00
---

인스타

# 인스타그램 에이전트 스킬 13개 — 인스타 운영 반복 작업 맡기기

2026-11-17 · 별 6,344 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/03zRvSBdrWA)

- 클로드 코드에 링크 하나만 붙여 넣으면 깔리는 무료 인스타 운영 스킬 묶음이에요(MIT). 가입·API 키·계정 연결이 없어요.
- 릴스 대본(후킹 공식 26개), 캡션, 댓글·답글, 프로필 100점 채점, 주간 계획, 바이럴 리서치까지 13가지를 나눠 맡아요.
- 스킬은 글을 써 줄 뿐이고 게시는 하지 않아요. 올리는 건 내가 확인하고 직접 해요.

(그림: instagram-agent-skill 공식 화면)

## 설치

#### 1. 가장 쉬운 방법(클로드에게 붙여 넣기)

```
https://github.com/Jakeschincariol/instagram-agent-skill 이 스킬을 설치하고 /ig-reel이 되는지 확인해 줘
```

#### 2. 플러그인으로(마켓 추가)

```
/plugin marketplace add Jakeschincariol/instagram-agent-skill
```

#### 3. 플러그인으로(설치)

```
/plugin install instagram-agent
```

## 쓰는 법

1. 클로드 코드를 열고 위 1번 문장을 그대로 붙여 넣어요. 플러그인 방식이 편하면 2·3번 두 줄을 차례로 입력해요.
2. templates/voice.md를 ~/.claude/instagram/voice.md로 복사해 내 말투를 10분만 채워요. 내 릴스 세 개를 주고 "이걸로 voice.md 써 줘"라고 해도 돼요. 모든 스킬이 이 파일을 읽어요.
3. "/ig-reel 카페 창업 3개월 후기"처럼 아이디어를 넣어 보세요. 후킹 세 개와 점수, 대본, 화면 글, 박자표가 나와요.

## 스킬 13개

- **/ig-reel**— 아이디어 하나를 릴스로. 후킹 공식 26개 중 세 개를 골라 점수를 매기고, 대본·화면 글·박자표까지 써요.
- **/ig-viral**— 내 분야에서 지금 터지는 릴스를 찾아, 그 계정 평소보다 몇 배 터졌는지로 순위를 매기고 공식을 짚어요.
- **/ig-caption**— 캡션을 쓰고 검사해요. 피드에서 '더 보기' 전에 보이는 첫 125자를 그대로 보여 줘요.
- **/ig-carousel**— 넘겨 보는 게시물. 넘기게 만드는 표지, 장마다 글, 1080×1350 파일까지.
- **/ig-story**— 하루치 스토리 순서, 어떤 스티커가 무슨 일을 하는지, DM으로 이어지는 흐름.
- **/ig-profile**— 프로필을 12항목 채점표로 100점 만점 채점하고, 깎인 곳부터 고쳐 써요.
- **/ig-plan**— 한 주 계획. 무엇을 어떤 형식으로 언제 올릴지, 소통할 계정 10곳까지.
- **/ig-human**— AI 티 지우기. 줄표·상투어·보이지 않는 문자를 걷어 내고 다섯 가지로 다시 채점해요.
- **/ig-comment**— 남의 게시물에 다는 댓글. 게시물 종류에 맞춰 아홉 가지 유형 중에서 골라 써요.
- **/ig-reply**— 내 게시물 댓글 정리. 키워드·문의·질문·응원·잡음으로 나눠 그 순서대로 답글을 써요.
- **/ig-dm**— 키워드 자료 보내기, 첫 메시지, 협업 제안, 후속 메시지 두 번.
- **/ig-repurpose**— 영상·팟캐스트·뉴스레터 하나를 한 주치 릴스와 넘겨 보는 게시물로 나눠요.
- **/ig-audit**— 이미 올린 게시물 돌아보기. 조회수 대신 평소 대비 배수와 도달 대비 공유 수로 순위를 매겨요.

스킬은 게시하지 않아요. 써 준 글을 확인하고 올리는 건 내 몫이에요. /ig-reel·/ig-human의 검사 도구는 파이썬 파일이라 클로드 코드에서 써야 제대로 돌아요. 해시태그는 게시물당 다섯 개까지만 넣게 맞춰져 있어요.

[instagram-agent-skill github.com/Jakeschincariol/instagram-agent-skill ↗](https://github.com/Jakeschincariol/instagram-agent-skill)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/03zRvSBdrWA)

---
원문: https://113kong.github.io/instagram-agent
