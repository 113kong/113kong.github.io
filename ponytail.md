---
title: 포니테일(Ponytail) — 클로드 코드가 짧은 코드를 쓰게 하는 무료 스킬
url: https://113kong.github.io/ponytail
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-11-24T00:00:00+09:00
---

클로드 코드

# 포니테일(Ponytail) — 클로드 코드가 짧은 코드를 쓰게 하는 무료 스킬

2026-11-24 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/Q8TXOkC3Tvk)

- 포니테일은 클로드 코드가 새 코드를 짜기 전에 이미 있는 기능(저장소 코드·표준 라이브러리·브라우저 기본 기능)부터 찾게 하는 무료 스킬이에요. 깃허브 별 19만 개가 넘어요(MIT).
- 날짜 입력창 하나를 시키면 스킬 없이는 335줄, 포니테일은 10줄로 끝냈어요. 개발자 측정으로 코드 53%, 토큰 45%가 줄었어요.
- 보안·검증·에러 처리는 빼지 않고, 위험한 로직 98%엔 작은 테스트를 붙여요. /ponytail-review로 버그와 보안 문제도 짚어 줘요.

(그림: Ponytail 공식 화면)

## 설치

#### 1. 마켓 추가(한 번만)

```
/plugin marketplace add DietrichGebert/ponytail
```

#### 2. 포니테일 설치

```
/plugin install ponytail@ponytail
```

## 쓰는 법

1. 설치하면 매 세션 자동으로 켜져요. 강도는 /ponytail lite·full·ultra로 바꾸고, /ponytail off로 꺼요.
2. 코드를 고친 뒤 /ponytail-review를 치면 바뀐 곳과 주변 코드까지 읽고 버그·보안·테스트 빠진 곳·지울 코드를 알려 줘요.
3. 프로젝트 전체를 보고 싶으면 /ponytail-audit을 쳐요. 가장 먼저 고칠 것부터 순서대로 정리해 줘요.

## 바로 쓰는 요청문

```
이 기능을 새로 짜기 전에, 저장소에 이미 있는 코드나 브라우저 기본 기능으로 될지 먼저 찾아 줘.
```

```
/ponytail-review 방금 고친 것만 봐 줘. 꼭 고쳐야 할 것부터 알려 줘.
```

```
/ponytail-debt 미뤄 둔 shortcut 주석을 모아서 언제 다시 볼지 표로 정리해 줘.
```

설치는 깃허브 DietrichGebert/ponytail이나 npm @dietrichgebert/ponytail에서만 해요. .exe·.dll이 들어 있는 사본은 가짜예요. 프롬프트 위 비용 막대(band)는 클로드 코드 2.1.290 이상, 터미널·데스크톱 앱에서만 보여요.

[Ponytail github.com/DietrichGebert/ponytail ↗](https://github.com/DietrichGebert/ponytail)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/Q8TXOkC3Tvk)

---
원문: https://113kong.github.io/ponytail
