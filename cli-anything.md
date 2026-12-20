---
title: CLI-Anything — 연동 기능 없는 앱도 클로드에 연결하는 플러그인
url: https://113kong.github.io/cli-anything
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-11-28T00:00:00+09:00
---

클로드 코드

# CLI-Anything — 연동 기능 없는 앱도 클로드에 연결하는 플러그인

2026-11-28 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/AuLf6iq0TXc)

- 클로드가 앱의 소스 코드를 읽고, 그 앱을 다루는 명령어 도구(CLI)를 직접 만들게 하는 클로드 코드 플러그인이에요.
- 홍콩대 데이터 지능 연구실(HKUDS)이 공개했고 깃허브 별 6.6만, Apache-2.0 라이선스로 무료예요.
- 김프·블렌더·리브레오피스·OBS처럼 이미 만든 CLI 79개는 CLI-Hub에서 바로 받아 쓸 수 있어요.

(그림: HKUDS/CLI-Anything 공식 화면)

## 설치

#### 클로드 코드 플러그인(두 줄)

```
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
```

#### 내 앱 연결하기

```
/cli-anything ./gimp   또는   /cli-anything https://github.com/blender/blender
```

#### 이미 만든 CLI 받기(CLI-Hub)

```
pip install cli-anything-hub
cli-hub list
cli-hub install gimp
```

## 쓰는 법

1. 클로드 코드에서 플러그인 명령어 두 줄을 차례로 넣어요.
2. CLI-Hub 목록(cli-hub list)에 쓰는 앱이 있으면 cli-hub install로 받고, 없으면 /cli-anything 뒤에 앱 폴더나 깃허브 주소를 넣어요.
3. "사진 폴더 이미지 전부 가로 1080으로 줄여 줘"처럼 하고 싶은 일을 말로 부탁해요.

## 바로 쓰는 요청문

```
김프로 이 폴더 사진 전부 가로 1080으로 줄이고 jpg로 저장해 줘.
```

```
리브레오피스로 이 docx 파일들 전부 PDF로 바꿔 줘.
```

```
블렌더로 이 3D 파일 정면 렌더 한 장 뽑아 줘.
```

김프·블렌더·리브레오피스 같은 원래 앱은 컴퓨터에 따로 깔아 둬야 해요. 소스 코드가 없는 앱은 결과가 많이 약해져요. 새로 만드는 7단계는 시간과 사용량이 꽤 들어요.

[HKUDS/CLI-Anything github.com/HKUDS/CLI-Anything ↗](https://github.com/HKUDS/CLI-Anything)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/AuLf6iq0TXc)

---
원문: https://113kong.github.io/cli-anything
