# J.A.R.V.I.S. 비서 · 음성 PWA

박시환 님의 개인 인공지능 비서 HUD를 Chrome에 설치할 수 있는 PWA(Progressive Web App)로 묶은 버전입니다.

- **음성 명령** — 마이크 오브를 누르고 말하면 Chrome의 `SpeechRecognition`(`ko-KR`, 실시간 interim 결과)이 받아 적고, 마지막 문장을 한국어 일정 명령 파서에 넘깁니다. 예: “세 시 치과 추가”, “점심 약속 취소”, “운동 삭제”, “일정 알려줘”
- **음성 안내** — 처리 결과를 `speechSynthesis`로 짧게 읽어 줍니다. 헤더의 스피커 버튼으로 켜고 끌 수 있고, 설정은 `localStorage`에 남습니다.
- **일정·알림 관리** — 추가/완료/취소/삭제, 메시지 답장/취소/삭제, 실행 취소(토스트). 모든 데이터는 브라우저 `localStorage`에만 저장됩니다.
- **오프라인** — `sw.js` 서비스 워커가 앱 셸을 캐시해 네트워크가 없어도 열립니다.

## 설치

Chrome(Android·데스크톱)에서 <https://sihwanp.github.io/jarvis-hud-pwa/> 를 연 뒤 주소창의 설치 아이콘 또는 메뉴 → **앱 설치**를 선택하세요. 홈 화면/독에 standalone 창으로 추가됩니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | HUD 화면 + 음성 인식 + 명령 파서 |
| `manifest.json` | 앱 이름·아이콘·standalone 설정 |
| `icon.svg`, `icon-192.png`, `icon-512.png` | 앱 아이콘 |
| `sw.js` | 오프라인 캐시 서비스 워커 |

## 참고

- 음성 인식은 Chrome 계열 브라우저에서만 동작합니다(마이크 권한 허용 필요). iOS Safari 등에서는 입력창으로 명령을 적으면 됩니다.
- 예시 일정과 메시지는 데모용 샘플이며, 첫 실행 때 한 번만 채워집니다.
