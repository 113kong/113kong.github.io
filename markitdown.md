---
title: 마크잇다운(MarkItDown) — PDF를 클로드가 읽기 쉬운 글자 파일로 바꾸는 무료 도구
url: https://113kong.github.io/markitdown
tags: [클로드, 실전 가이드]
date_modified: 2026-11-27T00:00:00+09:00
---

클로드

# 마크잇다운(MarkItDown) — PDF를 클로드가 읽기 쉬운 글자 파일로 바꾸는 무료 도구

2026-11-27 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/nfATaP3S9dQ)

- 마이크로소프트가 공개한 무료 도구예요(MIT). 깃허브 별 19.8만 개.
- PDF·워드·엑셀·파워포인트·HTML·CSV 같은 문서를 마크다운(.md) 글자 파일로 바꿔요. 제목·목록·표 모양은 살려요.
- 클로드는 PDF를 쪽마다 글자와 그림으로 함께 읽어서 사용량이 많이 들어요. 글이 많은 문서는 먼저 .md로 바꿔서 주면 덜 들어요.

(그림: microsoft/markitdown 공식 화면)

## 설치

#### 설치(터미널 한 줄, 파이썬 3.10 이상)

```
pip install 'markitdown[all]'
```

#### 바꾸기

```
markitdown 회의자료.pdf -o 회의자료.md
```

#### 클로드 코드에 연결(MCP)

```
pip install markitdown-mcp 다음에 claude mcp add markitdown -- markitdown-mcp
```

#### 클로드 데스크톱에 연결

```
설정 → 개발자 → 설정 편집에서 mcpServers에 "markitdown": {"command": "markitdown-mcp"} 추가 후 다시 켜기
```

## 쓰는 법

1. 터미널에서 pip install 'markitdown[all]' 한 줄로 설치해요.
2. markitdown 파일.pdf -o 파일.md 로 바꾸고, 그 .md 파일을 클로드에 올려요.
3. 자주 쓰면 MCP로 연결해 두고 "이 PDF 마크잇다운으로 바꿔서 읽어 줘"라고 말해요.

## 바로 쓰는 요청문

```
이 PDF 마크잇다운으로 바꿔서 읽고, 결정된 것만 표로 정리해 줘
```

```
~/Downloads/보고서.docx 마크다운으로 바꿔서 세 줄 요약해 줘
```

```
이 엑셀 파일 마크다운 표로 바꿔서 월별 합계 알려 줘
```

사진·도표·손글씨가 중요한 문서는 PDF 그대로 주세요. 마크잇다운은 글자와 구조만 옮겨서 그림 속 내용은 빠질 수 있어요. 회사 문서는 내 컴퓨터에서만 돌려요.

[microsoft/markitdown github.com/microsoft/markitdown ↗](https://github.com/microsoft/markitdown)

[**다른 자료 보기**자료실 전체 목록](https://113kong.github.io)[**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/nfATaP3S9dQ)

---
원문: https://113kong.github.io/markitdown
