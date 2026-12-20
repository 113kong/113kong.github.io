---
title: 클로드 SEO 스킬 26개 — 블로그·쇼핑몰 검색 최적화
url: https://113kong.github.io/claude-seo
tags: [블로그, 실전 가이드]
date_modified: 2026-11-17T00:00:00+09:00
---

블로그

# 클로드 SEO 스킬 26개 — 블로그·쇼핑몰 검색 최적화

2026-11-17 · 별 2.9만 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/LtARTZk_L2c)

- 클로드 코드에 깔고 /seo audit 뒤에 내 사이트 주소만 넣으면 되는 무료 SEO 플러그인이에요(MIT).
- 스킬 26개, 전문 에이전트가 최대 17명까지 동시에 검색 노출·속도·콘텐츠·AI 인용 가능성을 나눠 봐요.
- 결과는 무엇부터 고칠지 순서를 매긴 실행 계획이고, 보고서는 내 컴퓨터에 Markdown 파일로 남아요.

(그림: claude-seo 공식 화면)

## 설치

#### 1. 마켓 추가

```
/plugin marketplace add AgriciDaniel/claude-seo
```

#### 2. 플러그인 설치

```
/plugin install claude-seo@agricidaniel-claude-seo
```

#### 3. 준비(처음 한 번)

```
/seo setup
```

## 쓰는 법

1. 클로드 코드 안에서 위 세 줄을 차례로 입력해요. /seo setup이 전용 파이썬 환경과 브라우저를 알아서 준비해요.
2. "/seo audit https://내사이트.com"을 입력하면 10~15분쯤 전체 점검을 해요. 한 페이지만 보려면 /seo page를 써요.
3. 보고서 맨 위 '먼저 고칠 것'부터 하나씩 고쳐요. 막히면 "이 항목 고치는 법 알려 줘"라고 이어서 물어보면 돼요.

## 스킬 26개

- **seo**— 전체 지휘. 무엇을 볼지 정하고 다른 스킬을 불러요.
- **seo-audit**— 사이트 전체 점검. 에이전트 여럿이 동시에 나눠 봐요.
- **seo-page**— 페이지 하나를 깊게 봐요.
- **seo-plan**— 블로그·쇼핑몰·지역 가게 등 업종별 SEO 계획을 세워요.
- **seo-technical**— 검색엔진이 읽기 쉬운지 기술 점검(색인·robots·리디렉션 등 9분야).
- **seo-sitemap**— 사이트맵을 점검하거나 새로 만들어요.
- **seo-images**— 이미지 용량·대체 글(alt)을 점검해요.
- **seo-hreflang**— 여러 나라 말 사이트의 언어 표시를 점검해요.
- **seo-programmatic**— 같은 틀로 페이지를 대량으로 만드는 계획을 봐요.
- **seo-google**— 서치 콘솔·페이지스피드·애널리틱스 데이터를 불러와요(구글 키 필요).
- **seo-drift**— 지난번과 비교해 순위에 영향 줄 변화를 잡아요.
- **seo-content**— 글 품질과 신뢰도(경험·전문성·권위·신뢰)를 봐요.
- **seo-content-brief**— 주제 하나로 키워드·목차·내부 링크가 담긴 글쓰기 지시서를 만들어요.
- **seo-cluster**— 검색 결과를 보고 키워드를 묶어 글 묶음을 설계해요.
- **seo-sxo**— 검색한 사람이 원하는 페이지 형태인지 봐요.
- **seo-flow**— 찾기→활용→다듬기→이기기 단계별 SEO 질문 모음(41개)을 꺼내 줘요.
- **seo-competitor-pages**— 경쟁사 비교 페이지를 만들어요.
- **seo-schema**— 검색 결과에 별점·FAQ 등이 뜨게 하는 구조화 데이터를 찾고 고치고 써요.
- **seo-geo**— 챗GPT·구글 AI 답변 등에 내 글이 인용될 가능성을 봐요.
- **seo-agentic**— AI 에이전트가 내 사이트를 읽고 쓸 수 있는지 봐요(llms.txt 등).
- **seo-local**— 지역 가게용. 구글 비즈니스 프로필·리뷰·지도 노출을 봐요.
- **seo-maps**— 지도 순위를 격자로 재고 경쟁 가게를 비교해요.
- **seo-backlinks**— 내 사이트로 오는 링크를 분석해요.
- **seo-ecommerce**— 쇼핑몰 상품 페이지와 마켓 노출을 봐요.
- **seo-image-gen**— SEO용 이미지를 AI로 만들어요(확장, 키 필요).
- **seo-dataforseo**— DataForSEO 실시간 데이터로 키워드·순위를 봐요(확장, 유료 키 필요).

전체 점검은 일부 에이전트가 Opus로 돌아 클로드 사용량이 꽤 들어요. 구글 키가 없으면 속도 점수는 추정치예요. 파이썬 3.11~3.14, 클로드 코드 1.0.33 이상이 필요해요.

[claude-seo github.com/AgriciDaniel/claude-seo ↗](https://github.com/AgriciDaniel/claude-seo)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/LtARTZk_L2c)

---
원문: https://113kong.github.io/claude-seo
