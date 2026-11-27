# 한글시계 (Hangul Clock)

6×6 한글 글자판에 지금 시각의 글자만 불이 들어오는 미니멀 시계. PWA로 홈 화면에 설치할 수 있습니다.

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | PWA 배포판 (manifest·service worker 포함) |
| `manifest.json` | PWA 매니페스트 (`display: standalone`, 아이콘 192/512 + maskable) |
| `sw.js` | 오프라인 캐시 (같은 출처 자산만, 외부 요청 없음) |
| `icon-192.png` · `icon-512.png` · `apple-touch-icon.png` | 아이콘 |
| `make_icons.py` | 아이콘 생성 스크립트 (Pillow) |
| `build.py` | `index.html` → `../docs/hwan-clock-app.html` 단일 파일 빌드 |
| `verify_clock.py` | Playwright 검증 59항목 (점등 규칙 1,440분 전수 + DOM 전수, UI, PWA, 오프라인, 스크린샷) |
| `verify-results.json` | 마지막 검증 결과 |

단일 HTML 원본은 `docs/hwan-clock-app.html` (PWA 태그 없이 파일 하나로 동작, 아이콘은 data URI).

## 규칙 요약

- 글자판: 1행 아침낮저녁밤 / 2행 열한두세네다 / 3행 여섯일곱덟아 / 4행 홉시정이삼사 / 5행 오십일이삼사 / 6행 오육칠팔구분
- 12:00 → `정`(4,3) + `오`(5,1) 만 점등, 표기 `정오`
- 00:00 → `밤 열두 시`
- 시간대: 아침 06–11, 낮 12–17, 저녁 18–20, 밤 21–05
- 분: 0분은 분 미점등 / 1–9 `일`~`구`+`분` / 10–19 `십`+일의 자리+`분` / 20–59 `이십`·`삼십`·`사십`·`오십`+`분`
- 1분마다 갱신 (다음 분 경계에 맞춰 스케줄)
- 저장: `localStorage['hwanClock.v1']` — `{material, light, font, wake}`

## 검증

```bash
# 로컬 라이브러리 경로가 필요한 환경
LD_LIBRARY_PATH=/workspace/tmp/libprefix2/usr/lib/x86_64-linux-gnu:/workspace/.libs/atspi \
  python3 tmp/hwan-clock/verify_clock.py
```

서버는 스크립트가 `127.0.0.1` 임의 포트로 직접 띄웁니다.

## 배포 (GitHub Pages)

1. GitHub에 `hwan-clock` 저장소를 만들고 이 폴더의 파일을 올립니다.
   (`git init && git add . && git commit && git push`)
2. `Settings → Pages → Branch: main / root → Save`
3. `https://<계정>.github.io/hwan-clock/` 접속 → 브라우저 메뉴 "홈 화면에 추가"

외부 네트워크 요청 0건, 개인정보 0건이라 공개 저장소에 올려도 안전합니다.
