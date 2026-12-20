---
title: 애니메이션 스킬 6종 — 촬영 없이 릴스 만들기
url: https://113kong.github.io/animation-skills
tags: [영상, 실전 가이드]
date_modified: 2026-11-15T00:00:00+09:00
---

영상

# 애니메이션 스킬 6종 — 촬영 없이 릴스 만들기

2026-11-15 · 별 714 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/OLkvN3CSnTQ)

- 클로드 코드에 명령 한 줄로 릴스 애니메이션을 만들어요.
- 그래프·3D 지도·폰 분해도·라인아트·막대 인간·3D 만화, 6종이에요.
- 인스타 안전 영역 미리보기 시트도 같이 나와요.

(그림: Claude Animation Skills 공식 화면)

## 설치

#### 준비물 (맥)

```
brew install ffmpeg node
```

#### 설치

```
git clone https://github.com/artemnovitckii/claude-animation-skills.git ~/claude-animation-skills
cd ~/claude-animation-skills && ./install.sh
```

#### 막대 인간·3D 만화도 쓸 때 (모델 약 1GB)

```
./install.sh --voice
```

## 쓰는 법

1. 클로드 코드를 열고 /graph, /map-route처럼 스킬 이름 뒤에 원하는 걸 적어요. 예: /map-route home to the gym, 2.8 km
2. 2D는 약 10초, 3D는 약 1분 30초면 mp4(1080×1920)가 나와요.
3. 같이 나온 sheet.jpg로 글자가 안전 영역 안에 있는지 확인해요.

맥이나 리눅스에서 돼요. ffmpeg, Node.js 18 이상, Python 3.9 이상이 필요해요.

[Claude Animation Skills github.com/artemnovitckii/claude-animation-skills ↗](https://github.com/artemnovitckii/claude-animation-skills)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/OLkvN3CSnTQ)

---
원문: https://113kong.github.io/animation-skills
