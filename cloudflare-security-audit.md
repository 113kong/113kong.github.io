---
title: Cloudflare 보안 감사 스킬 — 배포 전 보안 점검
url: https://113kong.github.io/cloudflare-security-audit
tags: [클로드, 실전 가이드]
date_modified: 2026-11-15T00:00:00+09:00
---

클로드

# Cloudflare 보안 감사 스킬 — 배포 전 보안 점검

2026-11-15 · 별 7.2만 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/GA6gm5sYIJE)

- 클라우드플레어가 무료로 공개한 보안 감사 스킬이에요(MIT).
- 여러 에이전트가 나눠 찾고, 다른 에이전트가 진짜 위험인지 다시 따져요.
- 위치와 이유를 담은 보고서가 나와요. 여러 번 돌릴수록 더 찾아요.

(그림: security-audit-skill 공식 화면)

## 설치

#### 설치 (Node.js 필요)

```
npx skills add https://github.com/cloudflare/security-audit-skill \
  --skill security-audit
```

## 쓰는 법

1. 점검할 앱 폴더에서 클로드 코드를 열어요.
2. "security audit this codebase"라고 요청해요.
3. 보고서는 ~/security-audit-skill/<저장소 이름>/run-N 폴더의 REPORT.md에 생겨요. 한 번에 절반쯤 찾으니 여러 번 돌려요.

앱 코드를 직접 실행해 확인하는 단계는 인터넷이 막힌 격리 환경(샌드박스)에서만 하세요. 없으면 그 항목은 '확인 필요'로 남겨요.

[security-audit-skill github.com/cloudflare/security-audit-skill ↗](https://github.com/cloudflare/security-audit-skill)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/GA6gm5sYIJE)

---
원문: https://113kong.github.io/cloudflare-security-audit
