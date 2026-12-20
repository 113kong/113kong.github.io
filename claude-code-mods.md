---
title: 클로드 코드 모드 4종 — 캐시·목표·충돌·녹화
url: https://113kong.github.io/claude-code-mods
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-11-18T00:00:00+09:00
---

클로드 코드

# 클로드 코드 모드 4종 — 캐시·목표·충돌·녹화

2026-11-18 · 별 138 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/KYlLtOsfD1Y)

- 클로드 코드 안에서 도는 무료 플러그인(모드) 4개예요(MIT). 프롬프트 위에 정보를 띄우고 새 명령어를 더해 줘요.
- 캐시 키퍼는 큰 대화의 캐시 비용을, 골 미터는 /goal 진행률을, 콜리전 가드는 창 두 개의 같은 파일 수정을, 레코딩 모드는 녹화 중 개인정보를 맡아요.
- 필요한 것만 골라 깔면 돼요. 마켓 추가 한 줄 + 모드마다 설치 한 줄이에요.

(그림: claude-code-mods 공식 화면)

## 설치

#### 1. 마켓 추가(한 번만)

```
claude plugin marketplace add nateherkai/claude-code-mods
```

#### 2. 캐시 키퍼

```
claude plugin install cache-keeper@nateherk-mods
```

#### 3. 골 미터

```
claude plugin install goal-meter@nateherk-mods
```

#### 4. 콜리전 가드

```
claude plugin install collision-guard@nateherk-mods
```

#### 5. 레코딩 모드

```
claude plugin install recording-mode@nateherk-mods
```

## 쓰는 법

1. 터미널에서 claude --version으로 2.1.287 이상인지 보고, claude plugin test로 모드가 켜진 계정인지 확인해요("served off"면 아직 안 켜졌어요).
2. 위 1번을 한 번 입력하고, 쓰고 싶은 모드만 2~5번에서 골라 입력해요.
3. 새 대화를 열어요. 모드는 대화를 시작할 때 읽혀서, 열려 있던 대화에는 바로 안 보여요.

## 스킬 6개

- **캐시 키퍼 /cache**— 프롬프트 위에 캐시 남은 시간·대화 크기·다시 쓰면 드는 돈을 보여 줘요. 만료 5분 전에 노랗게 바뀌고 keep warm 버튼이 떠요.
- **/keepwarm**— 큰 대화의 캐시를 4시간(기본) 따뜻하게 유지해요. 캐시가 식은 15만 토큰 넘는 대화에 보내려 하면 먼저 물어봐요.
- **/board · /handoff**— 열린 대화를 한 판에 모아 보고, 큰 대화를 요약해 새 대화로 넘겨요.
- **골 미터 /goals**— /goal을 쓰면 과제 목록으로 진행 막대·퍼센트·남은 시간·끝날 시각을 보여 줘요. 다른 대화의 목표도 한 번에 봐요.
- **콜리전 가드 /guard**— 다른 창이 30분 안에 고친 파일을 고치려 하면 진행·워크트리로 옮기기·취소 중에 먼저 물어봐요. /guard window 60으로 시간을 바꿔요.
- **레코딩 모드 /rec**— 녹화 전에 켜면 API 키·.env 값·이메일·전화번호·금액을 화면에서 가리고, 비밀 파일은 열지 않아요. /rec off로 꺼요.

모드는 앤트로픽이 계정마다 차례로 켜 주고 있어요. 레코딩 모드는 화면만 가리고 저장된 내용은 그대로라, 올리기 전에 녹화본을 꼭 다시 보세요.

[claude-code-mods github.com/nateherkai/claude-code-mods ↗](https://github.com/nateherkai/claude-code-mods)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/KYlLtOsfD1Y)

---
원문: https://113kong.github.io/claude-code-mods
