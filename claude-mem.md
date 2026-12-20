---
title: 클로드 멤(claude-mem) — 지난 작업을 기억하는 클로드 코드
url: https://113kong.github.io/claude-mem
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-11-19T00:00:00+09:00
---

클로드 코드

# 클로드 멤(claude-mem) — 지난 작업을 기억하는 클로드 코드

2026-11-19 · 별 11.7만 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/99__g1oymqI)

- 클로드 코드가 작업 중 읽은 파일·고친 내용을 자동으로 요약해 내 컴퓨터(~/.claude-mem)에 저장하고, 새 창에서 불러와 이어서 일하게 해 주는 오픈소스 플러그인이에요(Apache-2.0).
- "로그인 버그 어떻게 고쳤지?"처럼 물으면 지난 기록에서 찾아 줘요.
- 메모를 쓰는 AI는 설치 때 고릅니다. 전용 관찰 비서는 카드 등록 30일 체험이고, 내 Anthropic 요금제를 고르면 내 사용량에서 나가요.

(그림: claude-mem 공식 화면)

## 설치

#### 1. 설치(한 줄)

```
npx claude-mem install
```

#### 2. 또는 플러그인으로

```
/plugin marketplace add thedotmack/claude-mem
```

#### 3. 이어서

```
/plugin install claude-mem
```

## 쓰는 법

1. 설치할 때 메모를 쓸 AI를 고릅니다. 카드 없이 쓰려면 내 Anthropic 요금제(또는 OpenRouter·Gemini 키)를 고르세요.
2. 클로드 코드를 새로 열고 평소처럼 일하면, 읽은 파일·고친 내용이 자동으로 요약돼 쌓여요.
3. 새 창에서 "지난번에 로그인 버그 어떻게 고쳤어?", "어제 어디까지 했지?"처럼 물어보세요. 지난 기록을 찾아 답해요.

비밀번호·키처럼 민감한 내용은 <private>…</private>로 감싸면 저장하지 않아요. 기록은 내 컴퓨터 ~/.claude-mem에 있어요. "무료"는 아니에요: 메모 비용은 고른 AI 요금에서 나가요.

[claude-mem github.com/thedotmack/claude-mem ↗](https://github.com/thedotmack/claude-mem)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/99__g1oymqI)

---
원문: https://113kong.github.io/claude-mem
