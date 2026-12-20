---
title: LLM 카운슬 스킬 — 큰 결정을 자문 다섯 명에게 돌리는 클로드 스킬
url: https://113kong.github.io/llm-council
tags: [클로드, 실전 가이드]
date_modified: 2026-11-27T00:00:00+09:00
---

클로드

# LLM 카운슬 스킬 — 큰 결정을 자문 다섯 명에게 돌리는 클로드 스킬

2026-11-27 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/XzB0_cqk60M)

- 질문 하나를 생각 방식이 다른 자문 다섯 명에게 돌리고, 서로 채점하게 한 뒤 의장이 결론을 내는 클로드 스킬이에요.
- 오픈AI 창립 멤버 안드레이 카파시의 LLM Council(깃허브 별 2.7만) 방식을 올레 레만이 스킬로 옮겼어요.
- 클로드 코드와 클로드 코워크 둘 다 돼요. 터미널이 없어도 설치할 수 있어요.

(그림: aiwithremy/claude-skills-llm-council 공식 화면)

## 설치

#### 클로드에 붙여 넣기(터미널 없이)

```
이 클로드 스킬 설치해 줘. SKILL.md는 이 저장소에 있어: https://github.com/aiwithremy/claude-skills-llm-council 쓸 수 있게 설정하고, 내가 해야 할 게 있으면 알려 줘.
```

#### 파일로 설치

```
저장소의 SKILL.md를 내려받은 뒤 클로드에 "방금 받은 LLM 카운슬 SKILL.md 설치해 줘"라고 말해요.
```

#### 부르는 말

```
council this · run the council on [질문] · pressure-test this
```

## 쓰는 법

1. 클로드 새 창에 위 설치 문장을 붙여 넣어요.
2. 고민 중인 결정을 배경과 함께 적고 끝에 council this라고 붙여요.
3. 의장 정리에서 나뉜 점부터 읽고, 할 일 한 줄을 오늘 바로 해요.

## 바로 쓰는 요청문

```
council this: 지금 회사를 그만두고 온라인 강의를 시작할지 고민 중이야. 모아 둔 돈은 6개월치야.
```

```
council this: 9만 원짜리 원데이 클래스와 49만 원짜리 4주 과정 중 무엇부터 열까?
```

```
council this: 이 상세페이지 첫 화면 문구 중 약한 곳이 어디야? [문구 붙여 넣기]
```

정답이 하나인 질문(사실 확인), 글을 써 달라는 부탁, 요약에는 맞지 않아요. 자문 다섯 명을 돌려서 보통 질문보다 사용량이 더 들어요. 저장소에 라이선스 표기가 없어서 고쳐 배포하지는 마세요.

[aiwithremy/claude-skills-llm-council github.com/aiwithremy/claude-skills-llm-council ↗](https://github.com/aiwithremy/claude-skills-llm-council)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/XzB0_cqk60M)

---
원문: https://113kong.github.io/llm-council
