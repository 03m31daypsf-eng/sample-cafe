# 카페 모퉁이 — 샘플 원페이지 사이트

홈페이지가 필요한 동네 가게에 보여줄 **데모용 샘플**입니다. 실제 업체가 아니라 가상의 카페(서울 연남동 컨셉)이고, 페이지 하단에 그 사실을 명시해 두었습니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체 (섹션·문구·구조) |
| `styles.css` | 디자인 전체 (색·타이포·반응형) |
| `assets/hero-interior.jpg` | 히어로 배경 (AI 생성 이미지) |
| `assets/menu-latte.jpg` | 메뉴 섹션 사진 (AI 생성 이미지) |
| `assets/fonts/PretendardVariable.woff2` | Pretendard 가변 폰트 (SIL OFL 1.1, 상업적 사용 가능) |
| `preview-mobile.png` | 390px 폭 전체 페이지 스크린샷 (로컬 작업용, 저장소에는 미포함) |
| `preview-desktop.png` | 1280px 폭 전체 페이지 스크린샷 (로컬 작업용, 저장소에는 미포함) |
| `preview-mobile-hero.png` / `preview-desktop-hero.png` | 첫 화면만 (SNS·DM 첨부용, 저장소에는 미포함) |
| `preview-dark-mode-hero.png` / `preview-dark-mode-full.png` | 390px 폰 다크 모드(첫 화면 / 전체), 저장소에는 미포함 |
| `make-previews.py` | 스크린샷을 다시 만드는 스크립트 (헤드리스 크로미움 / Playwright, 저장소에는 미포함) |

## 보는 방법

`index.html`을 브라우저로 열면 됩니다. 폰에서는 파일을 열기 어려우니, 실제 확인은 배포 후 링크로 보는 편이 좋습니다. 로컬에서 서버로 띄우려면:

```bash
cd projects/sample-cafe
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 구성

1. **히어로** — 가게 이름, 한 줄 소개, 영업시간, 오시는 길/인스타그램 버튼
2. **메뉴** — 시그니처 4종(가격 포함) + 사진
3. **공간** — 여덟 자리 소개와 특징 3가지
4. **오시는 길** — 주소, 영업시간 표, 오는 방법, 약도 카드, 네이버 지도 링크
5. **문의** — 인스타그램 DM / 전화 / 카카오톡 채널
6. **푸터** — 샘플 고지

## 실제 가게에 쓸 때 바꿀 것

- 상호·문구·주소·전화번호·영업시간 (`index.html` 안에서 검색해 교체)
- `href="#"` 또는 예시 링크: 인스타그램 주소, 카카오톡 채널 주소, 네이버 지도 링크
- 사진: 가게 실제 사진으로 교체 (같은 비율 4:5 / 5:4 권장)
- 폰트: 배포 시에는 2MB 가변 폰트 대신 Pretendard 공식 CDN의 `pretendardvariable-dynamic-subset.css`를 쓰면 첫 로딩이 가볍습니다.
- 배포: GitHub 저장소에 올린 뒤 저장소 설정의 Pages에서 `main` 브랜치 루트를 지정하면 `https://아이디.github.io/sample-cafe/` 주소가 생깁니다(빌드 설정 없이 정적 파일 그대로). Vercel이나 Cloudflare Pages에 연결해도 됩니다.

## 참고

- 모든 이미지는 AI로 생성한 이미지라 저작권 걱정 없이 샘플로 쓸 수 있습니다.
- 외부 스크립트·추적 코드는 넣지 않았습니다. 폰트·이미지·CSS 모두 로컬 파일이라 인터넷이 없어도 페이지가 그대로 보입니다.
- 다크모드 대응: 라이트(크림) 테마와 다크(딥 에스프레소) 테마를 함께 제공합니다. `index.html`의 `<meta name="color-scheme" content="light dark">`와 `styles.css`의 `html { color-scheme: light dark; }`가 안드로이드 크롬·삼성 인터넷의 강제 다크(Auto dark) 색 반전을 막고, 실제 색은 `styles.css` 마지막의 `@media (prefers-color-scheme: dark)` 블록이 담당합니다. 폰의 다크 모드 설정을 따라 자동으로 바뀝니다.
- 다크 모드 주의: 다크 테마는 색 변수(`:root`)를 덮어쓰는 방식이라, 나중에 색을 바꿀 때는 라이트 값과 다크 값(`@media` 블록 안의 `:root`)을 함께 고쳐 주세요. 사진·약도 SVG처럼 색이 직접 박힌 곳(`.map-base`, `.map-blocks`, `.map-roads`, `.map-route`)은 다크용 색이 따로 지정되어 있습니다.
