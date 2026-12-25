# 도서퀴즈 · 독서퀴즈 — 김주연 작가 책 퀴즈 서재

김주연 작가가 펴낸 책 9권을 카드뉴스 · 인포그래픽 · 플래시카드 · 랜덤 독서 퀴즈로 만나 보는 공개 웹사이트입니다.

- 라이브 주소: https://01030243529g.github.io/
- 책별 바로가기: `https://01030243529g.github.io/?book=<slug>`

## 수록 도서 (9권)

| slug | 책 제목 |
| --- | --- |
| `pickle-ai` | 피클AI로 심플하게! 스마트하게! 스무스하게 살아가기 |
| `business-story` | 권오진의 경영스토리 |
| `ai-automation` | AI 자동화 맡기고, 확인하고, 승인한다. |
| `wani-pocket` | 와니의 상상주머니 |
| `the-beginning` | 시작, 그 떨리는 설렘에 대하여 |
| `into-memory` | 기억 속으로 |
| `mipil` | 엄마만 미필이야! |
| `living-with-parrots` | 얘랑 살아봤더니… |
| `enough-effort` | 애쓴 마음으로 충분해 |

## 구성

- `index.html` — 단일 페이지 앱 (디자인·데이터·스크립트 내장, 외부 빌드 없음)
- `covers/` — 책 앞표지 이미지 9장
- `robots.txt`, `sitemap.xml` — 검색엔진 크롤링 안내
- `.nojekyll` — GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 서빙

## 수정 방법

이 저장소는 사용자 사이트(`01030243529g.github.io`) 저장소라서 GitHub Pages가 **`main` 브랜치 루트**에서 바로 배포됩니다 (별도 `gh-pages` 브랜치 없음).

1. `main` 브랜치에서 `index.html`을 고치고 커밋합니다.
2. `git push origin main` 합니다.
3. 30초~2분 안에 https://01030243529g.github.io/ 에 반영됩니다.

검색 노출용 설정: `<title>`, `meta description/keywords`, `canonical`, OpenGraph, Twitter 카드, JSON-LD(`WebSite`, 9권 `ItemList`), `robots.txt`, `sitemap.xml`이 들어 있습니다.
