---
title: 레아(raea) — 브라우저 없이 GPU로 영상 렌더
url: https://113kong.github.io/raea
tags: [영상, 실전 가이드]
date_modified: 2026-11-19T00:00:00+09:00
---

영상

# 레아(raea) — 브라우저 없이 GPU로 영상 렌더

2026-11-19 · 별 2,404 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/kbTGbMsD6eA)

- React·TypeScript로 쓴 영상을 크롬 없이 내 컴퓨터 GPU에서 바로 그리는 무료 렌더 엔진이에요(계정 필요 없음).
- 공식 측정에서 36초 영상이 7.2초에 끝났어요(Remotion 25초, HyperFrames 34.5초, M5 Pro 기준).
- 설치 한 줄로 클로드 코드 스킬까지 들어가서, 클로드에게 말로 영상을 시키면 돼요.

(그림: raea 공식 화면)

## 설치

#### 1. 설치(macOS·Linux)

```
curl -fsSL https://raea.io/install | sh
```

#### 2. Windows(PowerShell)

```
irm https://raea.io/install.ps1 | iex
```

#### 3. 클로드 코드 플러그인(선택)

```
/plugin install raea --marketplace shinyobjectz/raea-skills
```

## 쓰는 법

1. 설치하면 raea 명령과 스킬(~/.claude/skills)이 같이 들어가요. 클로드 코드를 새로 열어요.
2. 클로드에게 "raea로 15초짜리 세로 홍보 영상 만들어 줘"처럼 말하면, 코드를 쓰고 raea render로 mp4를 뽑아요.
3. raea check 결과.mp4로 잘린 글자·안전 구역·음량 문제를 먼저 잡고, 한 장면만 보고 싶으면 --frame으로 그림 한 장을 뽑아요.

아직 v0.1이라 거친 곳이 있어요. macOS는 Apple Silicon만 되고, Windows가 가장 덜 시험됐어요. 라이선스는 MIT가 아닌 FSL-1.1-ALv2예요.

[raea raea.io ↗](https://raea.io)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/kbTGbMsD6eA)

---
원문: https://113kong.github.io/raea
