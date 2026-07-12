# 공개 사이트 표면 (정적 프레젠테이션 층)

GitHub Pages가 서빙하는 공개 사이트의 표면 층이다. newsroom 파이프라인([[pipeline]])이 뉴스레터 콘텐츠를 만든다면, 이 층은 그 콘텐츠를 감싸는 정적 shell·공유 스타일·클라이언트 동작이다.

## 서빙되는 페이지 (3종)

- **`index.html`(repo root)** — 손으로 관리하는 홈페이지. **featured 히어로**(`homepage-headline.json`의 current_headline; 데이터가 없으면 마크업에 있는 정적 브랜드 히어로가 H1을 유지) + **"최신 소식" 그리드**(모든 주간호를 토픽 chip 필터·정렬과 함께 이미지-포워드 카드로) + subscription 섹션(기본 hidden). 인라인 `<script>`로 `data/newsletters-weekly.json`(홈/아카이브 진실원)·`data/homepage-headline.json`·`config/subscription.json`을 fetch해 클라이언트에서 렌더한다. (구 latest-card/archive-preview/headline-card 구조는 Camera SW Newsroom 리디자인(2026-07, PR #770–776)에서 제거됨.)
- **[articles/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/archive.html)** — 손으로 관리하는 아카이브 페이지. `body.homepage` shell을 공유하고 [newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js)로 토픽 필터·정렬·페이지네이션을 렌더한다.
- **`articles/newsletters/<id>/index.html`** — [[generator-render]]가 생성하는 개별 이슈 페이지. 과거 생성 산출물이라 직접 대량 수정하지 않는다([[review-pr-publish-flow]]).

세 종류 모두 공유 스타일시트 하나(`css/styles.css`)를 링크한다 → CSS를 고치면 홈·아카이브·모든 이슈 페이지에 **구조 변경 없이 일관 반영**된다.

## 디자인 언어 (Camera SW Newsroom)

Apple Newsroom 계열의 조용한 편집 룩(정본 방향은 repo root `DESIGN.md`). Pretendard(jsdelivr CDN) 타이포, 흰/파치먼트(`#f5f5f7`) 캔버스, **단일 blue 액센트 `#0066cc`**(hover `#0052a3`), flat elevation(장식 그라디언트·하드 셰도우 없음). 공유 chrome은 세 페이지에 일관: 헤더 = HALley 로고(`HALley-logo.png`) + "Camera SW Newsroom" 워드마크(‘Newsroom’ muted) + nav(홈/아카이브/GitHub — PR #780에서 한글화), 푸터 = 3-컬럼(뉴스레터/주제/리소스, 리소스에 "RSS (지원예정)"류 노트) + 법적 표기(`Camera SW Newsletter` 유지). 카드는 이미지-포워드(16:9 썸네일 + uppercase 토픽 kicker + 톱 기사 headline + 주 meta). 이슈 페이지는 760px 단일 리딩 컬럼·마스코트 없는 히어로·"2026 W##" 타이틀·풀폭 스택 이미지·회색 take 박스. 리디자인은 PR #770–776로 main 반영 후, handoff 재정렬 PR #779–784(2026-07-10)가 풀블리드 순백 셸(페이지 배경 `#ffffff`, 프레임·장식 그라디언트 제거)·한글 nav·이슈 평문 흐름(카드 프레임 없이 hairline 구분, 아웃라인 번호 `01` + bucket 카테고리 눈썹, 하단 내비)으로 정렬했고, 이어 PR #787–791(2026-07-12)이 handoff 정밀도를 더 맞췄다 — 초록 HALley 마스코트 복원(#785의 파랑 리컬러를 handoff mockup 초록으로 되돌림, 파일명·CSS blue 액센트는 불변), featured 히어로 fallback을 풀블리드 대신 중앙 브랜드 그래픽(`.featured-img.is-brand`)으로, 아카이브를 한 페이지(page size 12)로, 페이지 전환을 슬라이드-업으로. weekly 10개(`2026-W19`~`2026-W28`) 페이지는 PR #778(2026-07-09)에 이어 PR #784가 최종 레이아웃으로 재렌더 발행 — 구 레이아웃으로 남은 것은 커밋 소스(`issue.json`)가 없어 재렌더 불가한 레거시 daily 27개뿐(#777에서 아카이브 유지로 종결).

## 공유 CSS

[articles/css/styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css)가 유일한 정본 스타일시트다. 디자인 토큰(`--space-*`·`--radius-*`·`--shadow-*`·색·`--focus-ring`), 반응형 breakpoint, `:focus-visible` 링, `prefers-reduced-motion`, `.sr-only`를 담는다. (과거 존재하던 `hero-override.css`는 어떤 서빙 HTML도 링크하지 않던 죽은 파일이라 #750에서 제거됐다 — 이제 서빙 CSS는 `styles.css` 하나뿐이다.)

## 클라이언트 JS

- [newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js) — 아카이브 토픽/정렬/페이지 상태 정규화, URL canonicalization(`buildCanonicalArchiveUrl`), 안전 href 해소(`getSafeNewsletterHref`: 조작된 href를 안전한 주/일 경로로 폴백), 이미지-포워드 카드 HTML 렌더(`renderArchiveCard`: 16:9 썸네일 + kicker + 톱 기사 headline + 주 meta). 홈 "최신 소식" 그리드와 아카이브 그리드가 이 함수를 공유한다. Node module로도 export되어 테스트된다.
- [site-header.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-header.js) — 공유 헤더를 `[data-site-header]` 요소에 mount(`mountSiteHeaders`). nav 항목은 홈/아카이브/GitHub. (서빙 페이지는 헤더/푸터를 직접 마크업으로 하드코딩하며, 이슈 페이지 헤더/푸터는 [[generator-render]]의 `homepageHeaderHtml`/`siteFooterHtml`가 렌더한다.)

## 조립 (assemble)

`index.html`은 repo root에, CSS/JS/데이터는 `articles/` 아래에 나뉘어 있어 **디스크에서 바로 열면 fetch가 404**다. [assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js)가 repo-root `index.html`과 `articles/*`(css/·assets/·newsletters/·data/)를 `_site/` 웹 루트로 평탄화해 서빙 URL(`css/styles.css`, `assets/js/…`)을 보존한다(#262 phase 6, `repoLocalPath`가 디스크상 `articles/` 접두를 매핑). URL parity는 `assemble-site-url-parity.test.js`가 검증한다.

## 프레젠테이션은 테스트로 잠긴 계약이다 (비자명)

이 표면 층은 결정론 테스트로 고정된 계약이다. 표면을 고칠 때 반드시 지켜야 한다.

- **CSS 구조 계약** — [homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js)가 `styles.css`를 읽어 **특정 셀렉터·선언·기하값·단일 blue 액센트(`#0066cc`)를 리터럴로 assert**한다(`readStylesheet`/`exactSelectorBlock`/`assertCssDeclaration`). 예: 페이지 배경 순백 `#ffffff`(`.homepage`·`.newsletter-issue-page`, 그라디언트 없는 풀블리드), issue hero는 장식 glow 없는 평문(`.issue-hero::before` 부재를 테스트가 assert), `.archive-page-button.is-current` 배경 `#0066cc`; archive-grid 컬럼(1fr → 2col `@700px` → `.archive-page`·`.latest-grid` 3col `@1000px`); `.featured-hero` grid + `.featured-thumb` 16:9 + `.featured-title` clamp; 이슈 페이지 `.wrap` `min(100% - 44px, 760px)`·issue-hero 단일 컬럼(`grid-template-columns: 1fr`)·`.issue-story-number`·`.camera-hal-takeaway`. 셀렉터 포맷(`.newsletter-card,\n.archive-card`처럼 콤마+개행)까지 정확히 일치해야 한다. 같은 테스트가 `index.html`의 featured 히어로·"최신 소식" 섹션·nav 마크업도 리터럴 assert한다. → 디자인 의도를 바꾸려면 **테스트를 함께 수정**해야 한다(게이트 약화가 아니라 의도 반영). (리디자인에서 구 초록 tagline 히어로·latest/headline 카드 CSS 약 400줄과 그 테스트 단언을 제거하고, `homepage-archive.test.js`의 shell 테스트는 라이브 shell-width 계약만 남김.)
- **HTML 계약** — [validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js)가 강제한다: `index.html`은 `data/newsletters-weekly.json`·`data/homepage-headline.json`·`config/subscription.json`을 repo-relative로 fetch하고 subscription 섹션은 기본 hidden·`data-subscription-action` 앵커·form/input/button 금지; `archive.html`은 `body.homepage`+`newsletter-archive.js`+10개 `data-*` hook; nav 라벨 홈/아카이브/GitHub; 이슈 페이지는 `issue-briefing`/`issue-section`/`source-list`/`reference-list` 클래스와 source-list의 https 링크 필수; anchor 여닫음 수 일치. [[generator-validate]]가 이 검증기의 상위 layer다.

관련 페이지: [[generator-render]], [[generator-validate]], [[generator-publish]], [[github-workflows]], [[weekly-newsletter-model]].

## 구성 파일

- [index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/index.html)
- [articles/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/archive.html)
- [articles/css/styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css)
- [articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js)
- [articles/assets/js/site-header.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-header.js)
- [assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js)
- [validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js)
- [homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js)

---
**출처(repo 원본):** [index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/index.html) · [articles/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/archive.html) · [articles/css/styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css) · [articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js) · [articles/assets/js/site-header.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-header.js) · [src/generator/publish/assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js) · [src/generator/validate/validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js) · [src/shared/test/workflow/homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js)  
*마지막 갱신: 2026-07-13*
