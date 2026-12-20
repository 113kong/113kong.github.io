---
title: 클로드 코드 한도가 빨리 닳을 때 — /context로 칸마다 지우기
url: https://113kong.github.io/claude-context
tags: [클로드 코드, 실전 가이드]
date_modified: 2026-12-17T00:00:00+09:00
---

클로드 코드

# 클로드 코드 한도가 빨리 닳을 때 — /context로 칸마다 지우기

2026-12-17 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/dr8ocM5__TE)

- 클로드 코드는 말을 걸 때마다 앞 대화를 다시 읽어요. 대화가 길수록 한 번에 닳는 양이 커져요.
- /context를 치면 시스템 프롬프트·시스템 도구·MCP 도구·메모리 파일·메시지·빈칸이 칸별 토큰과 퍼센트로 나와요. 큰 칸부터 줄이세요.
- 일이 바뀌면 /clear, 길어지면 /compact, 안 쓰는 MCP는 /mcp에서 꺼요. 칸 크기는 사람마다 달라요.

## 설치

#### 설치

```
따로 없어요. 클로드 코드 안에서 바로 쳐요.
```

#### 칸별 처방

```
메시지 칸이 크면 /clear 또는 /compact, MCP 도구 칸이 크면 /mcp로 끄기, 메모리 파일 칸이 크면 CLAUDE.md 줄이기, 시스템 칸은 못 지워요.
```

## 쓰는 법

1. 클로드 코드에서 /context 를 쳐서 어느 칸이 큰지 봐요.
2. 큰 칸에 맞는 아래 명령을 붙여 써요.
3. 다시 /context 를 쳐서 줄었는지 확인해요.

## 바로 쓰는 요청문

```
/context
```

```
/clear
```

```
/compact
```

```
/compact [남길 것: 지금 하는 작업 목표와 바꾼 파일 이름]만 남기고 요약해 줘
```

```
/mcp
```

```
CLAUDE.md를 읽고, 매번 꼭 필요한 규칙만 남겨 [20]줄 안으로 줄이는 안을 보여 줘. 내가 확인하기 전엔 고치지 마.
```

/clear는 대화를 비우니 이어 할 일이 있으면 /compact로 남길 것을 적어요. MCP를 끄면 그 도구는 쓸 수 없어요. 시스템 칸은 줄일 수 없고, 칸 크기는 사람마다 달라요. 화면 표시는 버전에 따라 조금 달라질 수 있어요.

[클로드 코드 /context 칸별 비우기 docs.claude.com/en/docs/claude-code/costs ↗](https://docs.claude.com/en/docs/claude-code/costs)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/dr8ocM5__TE)

---
원문: https://113kong.github.io/claude-context
