# 제주소반 단골 스탬프 (PWA)

제주소반해장국 금당점의 단골 스탬프 카드 웹앱입니다. 앱스 스크립트 웹앱과 같은 구글 시트를
사용하며, 상단 안내 문구 없이 빠르게 열리는 설치형 웹앱(PWA)으로 GitHub Pages에서 제공됩니다.

- 손님용: https://woodongjjin.github.io/jejusoban-stamp/?mode=guest
- 사장님용: https://woodongjjin.github.io/jejusoban-stamp/

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면 전체(손님용·사장님용 한 파일). 사장님 화면은 PIN 확인 후 열립니다. |
| `hero.webp` | 첫 화면 배경 사진 |
| `manifest.json` | 앱 이름·아이콘·테마 (홈 화면에 설치할 때 사용) |
| `sw.js` | 서비스 워커 — 두 번째부터 빠르게 열리도록 화면·이미지 캐시 |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | 앱 아이콘 |

## 참고

- 데이터(단골·방문·쿠폰)는 이 저장소에 없습니다. 모두 구글 시트에 있고,
  앱은 구글 앱스 스크립트 웹앱 API를 통해 읽고 씁니다.
- 사장님 화면의 암호는 서버(앱스 스크립트)에서 확인하므로 이 파일들에는 들어 있지 않습니다.
