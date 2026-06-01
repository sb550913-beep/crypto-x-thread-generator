# 크립토 X 스레드 생성기 (Crypto X Thread Generator)

유튜브 영상 하나를 붙여넣으면, 자막을 가져와 **크립토 주제의 X(트위터) 스레드**로 자동 변환해 주는 설치형 웹앱(PWA)입니다. 콘텐츠 제작 파이프라인에서 실제로 쓰려고 직접 만든 도구예요.

> Paste a YouTube URL → it pulls the transcript and turns it into a ready-to-post crypto-focused X (Twitter) thread, plus optional Ghibli-style cover images. A single-file installable PWA.

---

## 주요 기능 / Features

- 📺 **유튜브 → X 스레드 자동 변환** — 영상 URL만 넣으면 자막을 분석해 스레드 초안 생성
- 🧵 **스레드 단위 출력** — 게시물 개수, 길이, 톤을 자유롭게 조정 (refine)
- 🎨 **커버 이미지 생성** — 지브리풍 이미지 자동 생성 (선택)
- 📱 **PWA** — 홈 화면에 설치해 앱처럼 사용 (오프라인 셸 + 서비스 워커)
- 🔑 **키는 브라우저에만 저장** — API 키는 서버로 전송되지 않고 `localStorage`에만 보관

## 동작 방식 / How it works

1. YouTube 영상 메타데이터 — **YouTube Data API v3**
2. 자막 추출 — **RapidAPI (youtube-transcriptor)**
3. 스레드 생성 — **OpenAI GPT-4o / GPT-4o-mini** (또는 Google Gemini 2.0 Flash)
4. 이미지 생성 — **OpenAI Images API**

## 사용법 / Usage

별도 빌드/설치가 필요 없는 **정적 웹앱**입니다.

1. 이 저장소를 받습니다.
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. `index.html`을 브라우저에서 직접 열거나, 간단한 로컬 서버로 띄웁니다.
   ```bash
   # 예: 파이썬 내장 서버
   python -m http.server 8000
   # http://localhost:8000 접속
   ```
   > PWA 설치/서비스 워커까지 테스트하려면 `http://localhost`처럼 서버로 띄우는 걸 권장합니다.
3. 앱 안의 입력칸에 본인 API 키를 넣습니다.

## 필요한 API 키 / Required API keys

| 키 | 발급처 | 용도 |
|----|--------|------|
| YouTube Data API | [Google Cloud Console](https://console.cloud.google.com) | 영상 메타데이터 |
| RapidAPI | [rapidapi.com](https://rapidapi.com/nextapi01/api/youtube-transcriptor) | 자막 추출 |
| OpenAI API | [platform.openai.com](https://platform.openai.com) | 스레드 · 이미지 생성 |
| Google AI (Gemini) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | 대체 생성 모델 (선택) |

> 🔒 입력한 키는 브라우저 `localStorage`에만 저장되며, 이 앱은 키를 외부 서버로 보내지 않습니다.

## 라이선스 / License

[MIT](LICENSE)
