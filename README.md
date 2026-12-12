# 모모크로스 — 생활 기록

겨울 살림, 생활용품, 집에서 겪는 자잘한 문제를 하나씩 정리하는 블로그입니다.
https://blog.momocross.com · GitHub Pages (저장소 `daeyoonSon/blog`, `CNAME` 은 그대로 두세요)

## 구조

| 경로 | 내용 |
| --- | --- |
| `index.html` | 표지(대표 글 히어로) + 최신 글 목록 + 하단 광고 자리 |
| `posts/*.html` | 글 본문 (매거진 레이아웃 · 상품 스펙 카드) |
| `style.css` | 두 페이지가 함께 쓰는 스타일 한 장 |
| `assets/` | 로고(`momocross-logo.png`) · 마크(`momocross-mark.png`) |
| `images/` | 글 사진 |
| `CNAME` | `blog.momocross.com` (건드리지 않습니다) |

## 새 글 올리기

1. `posts/` 안에 `winter-3-items.html` 을 복사해 파일 이름을 바꿉니다.
2. `index.html` 의 `<article class="post-card">` 한 덩어리를 통째로 복사해
   `#posts-grid` 맨 위에 붙입니다.
3. `href` · 이미지 · 날짜 · 제목 · 요약과 `data-cat` / `data-cat-label` / `data-tags` 만 바꿉니다.
   카테고리 칩, 검색, 글 개수는 스크립트가 자동으로 다시 셉니다.
   (`data-tags` 는 검색에 걸릴 낱말입니다. 제목·요약에 없는 낱말을 넣어 두면 찾기 쉬워집니다.)
4. 표지에 올릴 글이면 `.featured` 카드의 링크·이미지·제목·요약도 함께 바꿉니다.
   글은 `posts-grid` 안에 쌓이므로, 글이 늘면 자동으로 2단 그리드가 됩니다.

## 지켜야 할 것

- 쿠팡 링크에는 `rel="noopener sponsored"` 를 그대로 둡니다(대가성 표시).
- 상단 대가성 안내줄과 푸터 고지는 지우지 않습니다.
- 외부 CDN·웹폰트를 넣지 않습니다 (시스템 폰트 + 로컬 `style.css`).
- 광고 자리는 `<aside class="ad-slot">` 안에 광고 코드를 넣습니다 (`index.html` 하단, 글 하단).
- 모바일 390px 에서 가로 넘침이 없어야 합니다.

## 문의

blog@momocross.com
