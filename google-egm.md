---
title: Google EGM — 코끼리와 금붕어로 설계 검토
url: https://113kong.github.io/google-egm
tags: [클로드, 실전 가이드]
date_modified: 2026-11-16T00:00:00+09:00
---

클로드

# Google EGM — 코끼리와 금붕어로 설계 검토

2026-11-16 · 별 1.8만 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/dYnEuZWwCy4)

- 구글이 무료로 공개한 클로드 코드 플러그인이에요(Apache-2.0).
- 코끼리는 대화를 기억하며 설계 문서를 쓰고, 금붕어는 문서만 읽고 빠진 곳을 찾아요.
- 리뷰 명령 하나로 실제 코드와 설계가 맞는지도 확인해요.

(그림: elephant-goldfish-model 공식 화면)

## 설치

#### 클로드 코드 설치 (두 줄)

```
claude plugin marketplace add google/elephant-goldfish-model
claude plugin install egm@egm
```

## 쓰는 법

1. 설치 뒤 클로드 코드를 새로 열어요.
2. 설계 문서가 있으면 "/egm:egm-review docs/설계.md"로 금붕어 검토를 받아요.
3. 새 기능은 /egm:egm-brainstorm → /egm:egm-draft → /egm:egm-review 순서로 써요. 문서와 코드가 어긋난 곳은 /egm:egm-drift-report로 봐요.

## 스킬 7개

- **brainstorm**— 아이디어를 따져 보고 개념 요약(concepts_brief.md)을 써요.
- **draft**— 요약이나 메모를 설계 문서로 바꿔요. 절마다 멈춰 의견을 물어요.
- **resolve**— 검토에서 나온 지적을 하나씩 정리하고 고칠 것을 정해요.
- **bootstrap**— 이미 있는 코드베이스의 문서를 새로 만들거나 고쳐요.
- **review**— 기억 없는 새 에이전트들이 다섯 단계로 설계를 검토해요.
- **review-loop**— 검토자와 기준을 골라 원하는 문서를 검토해요.
- **drift-report**— 저장된 문서와 지금 코드를 비교해 어긋난 곳을 알려 줘요.

금붕어 검토는 새 하위 에이전트를 띄울 수 있는 환경에서만 돌아가요. 검토가 테스트나 사람 판단을 대신하지는 않아요.

[elephant-goldfish-model github.com/google/elephant-goldfish-model ↗](https://github.com/google/elephant-goldfish-model)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/dYnEuZWwCy4)

---
원문: https://113kong.github.io/google-egm
