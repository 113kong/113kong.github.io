---
title: 유튜브 대본부터 예약까지, 무료 도구 5개
url: https://113kong.github.io/youtube-automation-5
tags: [유튜브 자동화, 실전 가이드]
date_modified: 2026-10-30T00:00:00+09:00
---

실전 가이드 · 유튜브 자동화

# 유튜브 대본부터 예약까지, 무료 도구 5개

2026-10-30 · 도구 5개 · 바로 쓰는 요청문 13개 · 설치 명령 3개 [유튜브 숏츠 영상 보기 ↗](https://www.youtube.com/shorts/Q0nGmgFF0G4)

### 30초 요약

- 유튜브 대본부터 예약까지 다섯 도구로 끝내요.
- 모든 도구는 무료나 오픈소스로 시작할 수 있어요.
- 도구마다 역할을 나누어 자동 파이프라인을 만들어요.

| 이런 분께 | 유튜브 제작 시간을 아끼고 싶은 1인 사업자와 직장인이에요.
| 컴퓨터 환경 | 명령어를 입력할 터미널과 파이썬 환경이 필요해요.
| 런타임 도구 | 공식 문서 기준 Node.js 22 이상과 FFmpeg가 필요해요.
| 서비스 계정 | 구글 계정과 클로드 사용 환경이 필요해요.

## 1. 시작 전 준비

- 컴퓨터에 Node.js 22 이상과 FFmpeg를 설치하세요.
- 구글 계정으로 로그인해 개발자 콘솔과 스튜디오에 접속하세요.
- 파이썬 실행 환경과 클로드 환경을 미리 준비하세요.

## 1단계 · 2. youtube-agent-skill (유튜브 스킬)

대본 작성과 썸네일 점검을 빠르게 끝내려는 사람에게 맞아요.

열한 가지 기능으로 대본을 쓰고 훅 점수를 재요. 제목과 썸네일 조합을 검사하고 편집 목록도 만들어요.

(그림: youtube-agent-skill 공식 문서 첫 화면)

**공식 문서**— Jakeschincariol/youtube-agent-skill README 첫 화면

#### 설치 (공식 문서 원문 그대로)

```
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
```

#### 쓰는 순서

1. 클로드에 저장소 주소를 붙여넣어 스킬을 설치하세요.
2. 음성 기준 문서 voice.md를 작성해 폴더에 넣으세요.
3. 원하는 명령어(예: /yt-script)로 작업을 실행하세요.

#### 바로 쓰는 요청문

```
/yt-script [주제]에 대한 숏폼 대본을 써 주고 훅 점수를 평가해 주세요.
```

```
/yt-package 제목 [영상 제목]과 썸네일 문구 [문구]의 중복과 축약을 검사해 주세요.
```

```
/yt-plan 이번 주에 제작할 롱폼 한 편과 숏폼 세 편 일정을 짜 주세요.
```

유튜브 자동 발행 기능은 없으니 직접 검토하고 올려야 해요.

## 2단계 · 3. Google Flow (구글 플로우)

장면 그림과 썸네일 이미지를 만들려는 사람에게 맞아요.

비디오와 이미지 작업을 돕는 AI 제작 도구예요. 무료 크레딧 범위 안에서 장면 이미지를 만들어요.

(그림: Google Flow 공식 사이트 첫 화면)

**공식 사이트**— labs.google/flow 첫 화면

[설치 없이 웹에서 써요 — labs.google/flow ↗](https://labs.google/flow)

#### 쓰는 순서

1. 공식 웹사이트에 접속해 구글 계정으로 로그인하세요.
2. 작업 공간에서 이미지 생성 도구를 선택하세요.
3. 필요한 장면 묘사를 입력하고 결과물을 내려받으세요.

#### 바로 쓰는 요청문

```
썸네일 배경으로 사용할 [컨셉] 스타일의 고해상도 이미지를 만들어 주세요.
```

```
[장면 설명]에 맞는 유튜브 쇼츠용 세로형 일러스트를 생성해 주세요.
```

페이지 접속 시 보안 확인이나 로그인을 요구할 수 있어요.

## 3단계 · 4. Qwen3-TTS (큐웬 티티에스)

녹음 없이 사람 같은 목소리로 내레이션을 입히려는 사람에게 맞아요.

한국어를 포함한 10개 언어로 음성을 자연스럽게 합성해요. 목소리 스타일을 조절하거나 목소리 복제도 지원해요.

(그림: Qwen3-TTS 공식 문서 첫 화면)

**공식 문서**— QwenLM/Qwen3-TTS README 첫 화면

#### 설치 (공식 문서 원문 그대로)

```
pip install -U qwen-tts
```

#### 쓰는 순서

1. 터미널에서 qwen-tts 패키지를 설치하세요.
2. 파이썬 코드나 데모 명령어로 모델을 불러오세요.
3. 대본 텍스트와 화자를 지정해 음성 파일을 저장하세요.

#### 바로 쓰는 요청문

```
Qwen3TTSModel을 사용해 한국어 대본 [대본 내용]을 Sohee 목소리로 합성하는 파이썬 코드를 작성해 주세요.
```

```
Qwen3-TTS 1.7B VoiceDesign 모델로 차분한 나레이터 음성을 만드는 코드를 알려 주세요.
```

```
qwen-tts-demo 명령어로 로컬 웹 데모를 실행하는 방법을 안내해 주세요.
```

GPU 환경과 모델 가중치 다운로드를 위한 저장공간이 필요해요.

## 4단계 · 5. HyperFrames (하이퍼프레임즈)

자막과 모션그래픽 영상을 코드로 렌더링하려는 사람에게 맞아요.

HTML과 CSS를 사용해 결정론적인 MP4 영상을 제작해요. 브라우저 미리보기와 프레임 단위 렌더링을 지원해요.

(그림: HyperFrames 공식 문서 첫 화면)

**공식 문서**— heygen-com/hyperframes README 첫 화면

#### 설치 (공식 문서 원문 그대로)

```
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

#### 쓰는 순서

1. npx hyperframes init 프로젝트명 명령어로 프로젝트를 생성하세요.
2. npx hyperframes preview 명령어로 브라우저에서 화면을 확인하세요.
3. npx hyperframes render 명령어로 MP4 영상 파일을 만드세요.

#### 바로 쓰는 요청문

```
/hyperframes 스킬을 써서 제목 텍스트가 서서히 나타나는 10초 소개 영상을 만들어 주세요.
```

```
HTML과 CSS로 자막과 오디오 트랙이 포함된 1920x1080 영상 레이아웃을 작성해 주세요.
```

```
npx hyperframes add 명령어로 데이터 차트 블록을 프로젝트에 추가해 주세요.
```

컴퓨터에 Node.js 22 이상과 FFmpeg가 설치되어 있어야 해요.

## 5단계 · 6. YouTube Data API (유튜브 에이피아이)

완성된 영상을 유튜브에 자동으로 올리고 예약하려는 사람에게 맞아요.

애플리케이션에서 유튜브 기능을 직접 제어해요. 영상 업로드와 재생목록 관리 및 검색을 지원해요.

(그림: YouTube Data API 공식 사이트 첫 화면)

**공식 사이트**— developers.google.com/youtube/v3 첫 화면

[설치 없이 웹에서 써요 — developers.google.com/youtube/v3 ↗](https://developers.google.com/youtube/v3)

#### 쓰는 순서

1. 구글 개발자 콘솔에서 API 키와 인증 정보를 발급받으세요.
2. 할당량 계산기로 요청에 필요한 할당량을 확인하세요.
3. 제공되는 코드 샘플을 활용해 업로드 스크립트를 실행하세요.

#### 바로 쓰는 요청문

```
특정 날짜와 시간에 맞춰 영상 공개를 예약하는 API 호출 예제를 보여 주세요.
```

```
내 채널의 재생목록을 조회하고 새 영상을 추가하는 스크립트를 작성해 주세요.
```

API 호출마다 할당량이 소모되므로 한도를 확인하세요.

## 7. 이어 쓰기 루틴

하나씩 따로 쓰기보다 이렇게 이어 쓰면 편해요.

| 영상 기획 단계 | youtube-agent-skill로 대본을 쓰고 제목과 썸네일 문구를 검사해요.
| 시각 에셋 준비 단계 | Google Flow에서 장면에 필요한 배경 이미지와 썸네일 그림을 만들어요.
| 오디오 합성 단계 | Qwen3-TTS를 실행해 완성된 대본을 고품질 음성 파일로 추출해요.
| 영상 제작 단계 | HyperFrames에 이미지와 음성을 넣고 MP4 영상으로 렌더링해요.
| 유튜브 배포 단계 | YouTube Data API로 완성된 영상을 원하는 시간에 맞춰 예약 업로드해요.

## 8. 자주 묻는 질문

**Q. 코딩을 전혀 몰라도 모든 도구를 쓸 수 있나요?**웹 화면을 쓰는 도구도 있지만 일부 도구는 명령어 입력이 필요해요. 인공지능 코딩 도구의 안내를 받으며 설치하면 따라갈 수 있어요.

**Q. 유튜브 업로드가 완전히 무인으로 진행되나요?**대본 생성 도구는 결과물 검토를 거치도록 설계되어 있어요. 최종 확인을 마친 뒤 API 스크립트로 업로드를 실행하세요.

**Q. 영상 렌더링 오류가 나면 어떻게 하나요?**컴퓨터에 Node.js 22 이상과 FFmpeg가 설치되었는지 확인하세요. 자세한 설치 규격은 공식 문서에서 확인하세요.

**Q. API 하루 무료 사용량이 초과되면 어쩌죠?**공식 문서의 할당량 계산기로 하루 사용량을 점검하세요. 더 많은 작업이 필요하면 사용량 한도 정책을 공식 문서에서 확인하세요.

## 9. 공식 링크

[youtube-agent-skill github.com/Jakeschincariol/youtube-agent-skill ↗](https://github.com/Jakeschincariol/youtube-agent-skill)[Google Flow labs.google/flow ↗](https://labs.google/flow)[Qwen3-TTS github.com/QwenLM/Qwen3-TTS ↗](https://github.com/QwenLM/Qwen3-TTS)[HyperFrames github.com/heygen-com/hyperframes ↗](https://github.com/heygen-com/hyperframes)[YouTube Data API developers.google.com/youtube/v3 ↗](https://developers.google.com/youtube/v3)

## 이 자료가 도움이 됐다면

매주 새 도구를 영상으로 고르고, 따라 하는 법은 여기에 쌓아요.

[**유튜브 구독**새 영상 바로 보기](https://www.youtube.com/@113kongai?sub_confirmation=1) [**다른 자료 보기**자료실 전체 목록](https://113kong.github.io) [**유튜브 숏츠 영상**해당 편 숏츠 바로보기](https://www.youtube.com/shorts/Q0nGmgFF0G4) [**댓글로 요청**다뤘으면 하는 도구를 남겨 주세요](https://www.youtube.com/@113kongai/shorts)

---
원문: https://113kong.github.io/youtube-automation-5
