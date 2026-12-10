# 오리픽 · OPIc 말하기 연습

IH~AL까지, 내 이야기로 말하기. 질문을 듣고 영어로 말하면 받아 적고, 유형별·항목별로 내 수준을 보여주는 OPIc 연습 앱.

**웹앱 주소: https://wsujy.github.io/duck-opic/**

한 개의 `index.html`이 두 곳에서 그대로 돌아갑니다.

| | Claude 아티팩트 | 웹앱(PWA, 이 저장소) |
|---|---|---|
| 질문 음성 | Claude 음성 | 브라우저 음성 합성 |
| 받아쓰기 | Claude 받아쓰기 | 브라우저 음성 인식(Web Speech API) |
| 기록 저장 | 계정에 동기화 | 이 기기 브라우저 + 파일 내보내기/가져오기 |
| AI 채점·초안·영어 스크립트 | 됨 | 아직 없음(다음 단계: 서버 함수 + Claude API) |
| Drive 백업 | 됨 | 없음 |

`index.html` 맨 앞의 작은 스크립트(shim)가 Claude 밖에서만 켜져서 브라우저 기능을 같은 모양으로 연결합니다.

## 파일
- `index.html` — 앱 전체
- `manifest.webmanifest`, `icons/` — 홈 화면 설치용
- `sw.js` — 서비스 워커. **네트워크 우선**이라 열 때마다 최신 버전을 받고, 캐시는 오프라인일 때만 씀
- `version.json` — 배포마다 바뀌는 빌드 번호. 앱으로 돌아올 때 비교해서 새 버전이면 자동 새로고침(연습 중엔 기다림)
- `.github/workflows/pages.yml` — `main`에 푸시하면 GitHub Pages로 자동 배포

## 수정 → 반영 흐름
1. `index.html` 수정 후 `main`에 푸시
2. GitHub Actions가 1~2분 안에 Pages에 배포
3. 폰에서 앱을 다시 열거나 다른 앱 갔다 돌아오면 새 버전으로 바뀜

## 처음 한 번 설정
- 저장소 **Settings → Pages → Source: GitHub Actions**
- 폰 브라우저에서 주소 열기 → **홈 화면에 추가**

## 로컬에서 보기
```bash
python3 -m http.server 8000
```
브라우저에서 http://localhost:8000 (마이크는 https 또는 localhost에서만 켜짐)

## 브라우저 지원
- 받아쓰기: 크롬(안드로이드·PC)이 가장 안정적. 아이폰 사파리는 불안정할 수 있음
- 질문 음성: 대부분 브라우저 지원, 목소리는 기기마다 다름

## ⚠️ 주의
서베이 설정(일 경험 없음, 학생 아님, 혼자 거주 등)과 스크립트 속 경험은 **OPIc 시험 전용 가상 설정**입니다.
