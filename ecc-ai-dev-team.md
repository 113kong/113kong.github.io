---
title: ECC — 클로드 코드를 개발팀처럼 일하게 하는 무료 플러그인
url: https://113kong.github.io/ecc-ai-dev-team
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-12-03T00:00:00+09:00
---

클로드 코드

# ECC — 클로드 코드를 개발팀처럼 일하게 하는 무료 플러그인

2026-12-03 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/LyBdZtE4Tm8)

- ECC(Everything Claude Code)는 AI 에이전트 72명과 스킬 328개를 클로드 코드에 한 번에 넣는 무료(MIT) 플러그인이에요. 깃허브 별은 31만 개가 넘어요.
- 바로 코드를 짜지 않고 계획 → 테스트 → 검토 순서로 일하고, 다 만들면 앞 대화를 모르는 검토 담당이 처음부터 다시 봐요.
- 설치는 클로드 코드에서 명령어 두 줄이면 돼요. 단, 공식 저장소(affaan-m/ECC)에서만 까세요.

(그림: ECC (Everything Claude Code) 공식 화면)

## 설치

#### 설치 두 줄(클로드 코드 입력창에)

```
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

#### 설치 확인

```
새 세션을 열고 /plugin list 에서 ecc@ecc 가 켜져 있는지 봐요.
```

#### 처음 쓰기 좋은 명령어 3개

```
/ecc:plan "만들 기능 설명" — 계획 담당이 작업 순서를 세워요
tdd-workflow — 테스트부터 쓰고 구현해요(스킬 이름으로 부탁)
/code-review — 방금 만든 걸 검토 담당이 다시 봐요
```

#### 공식 주소

```
github.com/affaan-m/ECC · npm ecc-universal · 플러그인 이름 ecc@ecc · ecc.tools
```

## 쓰는 법

1. 클로드 코드 입력창에 설치 두 줄을 차례로 넣어요.
2. 만들 기능이 있으면 /ecc:plan 뒤에 한 줄로 설명해요. 계획이 나오면 확인하고 진행해요.
3. 다 만들면 /code-review 로 다시 보게 해요.

## 바로 쓰는 요청문

```
/ecc:plan "예약 페이지에 로그인 기능 추가"
```

```
tdd-workflow 스킬로 이 기능을 테스트부터 써서 만들어 줘.
```

```
/code-review 방금 바꾼 파일만 봐 줘.
```

공식이 아닌 복사본·미러에는 악성 코드가 섞일 수 있다고 공식 README가 경고해요. 무료는 오픈소스 쪽이고, 비공개 저장소용 ECC Pro(GitHub 앱)는 한 사람당 월 19달러부터예요.

[ECC (Everything Claude Code) github.com/affaan-m/ECC ↗](https://github.com/affaan-m/ECC)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/LyBdZtE4Tm8)

---
원문: https://113kong.github.io/ecc-ai-dev-team
