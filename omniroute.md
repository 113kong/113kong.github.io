---
title: 옴니라우트 — 한도 끝나면 다른 모델로 자동 전환
url: https://113kong.github.io/omniroute
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-11-18T00:00:00+09:00
---

클로드 코드

# 옴니라우트 — 한도 끝나면 다른 모델로 자동 전환

2026-11-18 · 별 8.7만 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/7H6mXsWjx8s)

- AI 제공자 380곳을 내 컴퓨터의 주소 하나(localhost:20128)로 묶는 무료 오픈소스 게이트웨이예요(MIT).
- 구독 → API 키 → 저가 → 무료 순서로 네 층을 두고, 앞 층 한도가 끝나면 다음 층으로 넘겨 작업을 이어 가요.
- 무료 제공자는 150곳이 넘지만, 계정·키는 내가 직접 만들고 각 서비스 약관을 따라야 해요.

(그림: OmniRoute 공식 화면)

## 설치

#### 1. 설치(Node.js 필요)

```
npm install -g omniroute
```

#### 2. 실행 후 대시보드 열기

```
omniroute
```

#### 3. 클로드 코드에 연결

```
omniroute configure claude
```

## 쓰는 법

1. 설치하고 실행하면 대시보드가 열려요(기본 주소 localhost:20128). 제공자 화면에서 쓸 곳을 골라 내 계정이나 API 키를 연결해요.
2. Dashboard → Endpoints에서 옴니라우트 키를 복사하고, 모델을 auto로 두면 연결한 곳 중에서 알아서 골라요.
3. omniroute configure claude로 클로드 코드를 이 주소로 돌려요. 무료 한도만 쓰고 싶으면 대시보드의 Free Tiers 화면에서 남은 양을 봐요.

무료 사용량은 옴니라우트가 주는 게 아니라 각 제공자의 무료 등급을 합친 추정치예요. 서비스마다 약관이 달라서, 공식으로 허용된 무료 키만 쓰세요(약관 위험으로 표시된 곳은 자동 경로에서 빠져 있어요).

[OmniRoute github.com/diegosouzapw/OmniRoute ↗](https://github.com/diegosouzapw/OmniRoute)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/7H6mXsWjx8s)

---
원문: https://113kong.github.io/omniroute
