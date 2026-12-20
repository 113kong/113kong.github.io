---
title: 에이전트 리치(Agent Reach) — 클로드 코드로 유튜브 자막 조사하기
url: https://113kong.github.io/agent-reach
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-11-20T00:00:00+09:00
---

클로드 코드

# 에이전트 리치(Agent Reach) — 클로드 코드로 유튜브 자막 조사하기

2026-11-20 · 별 11.3만 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/eTpa3as7YUU)

- 클로드 코드 같은 AI 에이전트가 혼자 못 읽던 곳(유튜브 자막, 깃허브, 웹페이지 등)을 읽게 해 주는 무료 오픈소스 도구예요. 깃허브 별이 11만 개를 넘었어요.
- 유튜브·깃허브·웹페이지는 로그인도 API 키도 없이 바로 돼요. 긴 영상도 자막 전체를 가져와 요약할 수 있어요.
- 설치는 클로드에게 설치 문서 링크 한 줄을 주면 알아서 해요.

(그림: Agent Reach 공식 화면)

## 설치

#### 클로드 코드에 이 한 줄을 그대로 보내요

```
Agent Reach 설치해 줘: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md
```

## 쓰는 법

1. 위 한 줄을 보내면 클로드가 uv를 깔고 agent-reach setup까지 돌려요. 명령 실행을 허락해 달라고 하면 허락해요.
2. 끝나면 기본 채널 다섯 개(유튜브·깃허브·웹·빌리빌리·V2EX)가 켜져요. "에이전트 리치 상태 봐 줘"라고 하면 되는 곳을 알려 줘요.
3. 이제 유튜브 링크를 주고 "자막 가져와서 요약해 줘"라고 하면 돼요. 아래 요청문을 그대로 붙여 넣어도 돼요.

## 바로 쓰는 요청문

```
에이전트 리치로 이 영상 자막 전체를 가져와서, 핵심 3줄과 시간대별 요점 5개로 정리해 줘: <유튜브 링크>
```

```
에이전트 리치로 유튜브에서 "<주제>" 영상 10개를 찾아 자막을 읽고, 영상마다 한 줄 요약과 겹치는 주장, 서로 다른 주장을 표로 정리해 줘.
```

```
에이전트 리치로 깃허브 저장소 <주인/이름>의 README와 최근 이슈 10개를 읽고, 이 도구를 지금 써도 되는지 장단점으로 알려 줘.
```

PyPI에 있는 agent-reach 패키지는 이 프로젝트가 아니에요. 꼭 위 GitHub 링크로 설치하세요. 유튜브 음성 받아쓰기(자막 없는 영상)만 Groq나 OpenAI 키가 필요해요. 라이선스는 MIT예요.

[Agent Reach github.com/Panniantong/Agent-Reach ↗](https://github.com/Panniantong/Agent-Reach)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/eTpa3as7YUU)

---
원문: https://113kong.github.io/agent-reach
