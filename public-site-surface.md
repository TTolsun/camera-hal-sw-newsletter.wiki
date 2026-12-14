# 공개 사이트 표면 (정적 프레젠테이션 층)

독자가 눈으로 보는 웹사이트 부분입니다. GitHub Pages가 이것을 서빙합니다.

뉴스레터의 **내용**은 newsroom 파이프라인이 만듭니다([[pipeline]]). 이 층은 그 내용을 감싸는 껍데기입니다.
정적 shell(페이지 틀), 공유 스타일, 브라우저에서 도는 클라이언트 동작이 여기에 속합니다.

**미리 알아둘 것이 하나 있습니다.** 이 층의 모양은 테스트가 리터럴로 잠가 놓은 계약입니다.
겉모습을 고치려면 테스트도 같이 고쳐야 합니다. 자세한 내용은 아래
"프레젠테이션은 테스트로 잠긴 계약이다"에 있습니다.

## 서빙되는 페이지 (4종)

### `index.html` (repo root)

손으로 관리하는 홈페이지입니다. 세 덩어리로 되어 있습니다.

- **최신 주간호** — 주간 인덱스에서 최신 호를 골라 `renderLatestIssue`가 그립니다.
  유효한 `reader_brief`가 있으면 첫 기사의 정보를 보여 줍니다. 없으면 기존 호의 표시 방식을 씁니다.
- **최신 소식** — 기본은 주간호 목록입니다. 주제를 선택하면 해당하는 개별 기사를 찾을 수 있습니다.
- **별도 편집 헤드라인** — `homepage-headline.json`의 `current_headline`을 읽습니다.
  필수 정보가 없거나 최신 호의 기사와 겹치면 이 영역은 숨깁니다.

처음 들어온 독자에게는 이 위에 **인트로 영상 배너**가 한 번 더 붙습니다. 영상은 본문 맨 앞,
최신 주간호 바로 위에서 재생되고, 화면을 가리지 않습니다. 동작은 아래 "클라이언트 JS"의
`site-intro.js` 항목에 있습니다.

이 페이지는 인라인 `<script>`로 데이터를 fetch해서 클라이언트에서 렌더합니다. 읽는 파일은 둘입니다.

- `data/newsletters-weekly.json` — 홈과 아카이브의 진실원입니다.
- `data/homepage-headline.json`

### [articles/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/archive.html)

손으로 관리하는 아카이브 페이지입니다. `body.homepage` shell을 홈과 공유합니다.
[newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js)는 상태 정규화와 카드 HTML을 제공합니다.
토픽 버튼·페이지네이션·그리드를 실제로 그리는 코드는 `archive.html`의 인라인 스크립트에 있습니다.
한 페이지 12개(`ARCHIVE_PAGE_SIZE`)라는 값도 거기에 있습니다.

### `articles/newsletters/<id>/index.html`

[[generator-render]]가 생성하는 개별 이슈 페이지입니다. 과거에 만들어진 생성 산출물([[glossary]])이라
직접 대량 수정하지 않습니다([[review-pr-publish-flow]]).

### [articles/learning/ai-engineering/index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/learning/ai-engineering/index.html)

손으로 관리하는 학습 페이지(AI Engineering Lab)입니다. 앞의 셋과 같은 셸을 쓰지만 스타일시트를
하나 더 얹습니다 — 공유 `css/styles.css` 위에 이 페이지 전용
[css/learning.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/learning.css)입니다. 자체 레이아웃은 좌우로 스크롤되는
목차 띠(`.learning-nav`)와 카드 그리드입니다.

좁은 화면(640px 이하)에서 목차는 고정을 잃고 가로 스크롤 띠가 됩니다. 링크 여덟 개 중 서너
개만 보이는데 스크롤 막대를 감춰 두어서 더 있다는 단서가 없습니다. 그래서 오른쪽 끝을 마스크로
깎아 잘린 링크를 흐리게 만듭니다. 띠 높이는 그대로 둡니다 — 그 높이가 넓은 화면의 착지 여백
계산을 유도하기 때문입니다.

잠금은 [learning-page.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/learning-page.test.js)에 있고,
디자인 방향의 정본은 repo 루트 `DESIGN.md`입니다.

### 네 종류의 공통점
네 종류 모두 [styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css)를 사용합니다. 화면별로 추가 파일도 읽습니다.
예를 들어 홈은 [homepage.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/homepage.css)와 [site-intro.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/site-intro.css)를,
학습 페이지는 [learning.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/learning.css)를 함께 불러옵니다.

## 디자인 언어 — 지금 모습 (Camera SW Newsroom)

방향의 정본은 repo root `DESIGN.md`입니다. 아래는 그 방향을 따른 현재 상태입니다.
전체 인상은 Apple Newsroom 계열의 조용한 편집 룩입니다.

### 색과 글꼴

- 타이포 — Pretendard(jsdelivr CDN).
- 캔버스 — 흰색과 파치먼트(`#f5f5f7`).
- 액센트 — **단일 blue `#0066cc` 하나뿐**입니다. hover는 `#0052a3`.
- 텍스트 — 보조 텍스트 `--muted`와 3차 메타 `--text-tertiary`가 둘 다 `#6e6e73`입니다.
  더 밝은 회색은 흰 배경과 파치먼트에서 WCAG AA 4.5:1을 못 넘기기 때문입니다.
  두 층은 색이 아니라 크기와 트래킹으로 구분합니다. 값이 같아도 합치거나 alias 하지 마세요.
- elevation — flat입니다. 장식 그라디언트도 하드 셰도우도 없습니다.
- 셸 — 풀블리드 순백입니다. 페이지 배경은 `#ffffff`이고 프레임과 장식 그라디언트가 없습니다.

### 공유 chrome (세 페이지에 일관)

- 헤더 — HALley 로고(`HALley-logo.png`) + "Camera SW Newsroom" 워드마크('Newsroom'은 muted)
  + nav(홈/아카이브/GitHub).
- 푸터 — 3-컬럼(뉴스레터/주제/리소스)입니다. 리소스에는 "RSS (지원예정)"류 노트가 붙습니다.
  아래에 법적 표기가 있고, 여기는 `Camera SW Newsletter`를 유지합니다.
- HALley 마스코트는 초록입니다.

### 카드

이미지-포워드입니다. 16:9 썸네일 + uppercase 토픽 kicker + 톱 기사 headline + 주 meta로 구성합니다.

홈의 최신 호에서는 대체 이미지를 생략하고, 카드에서는 장식으로 표시합니다.
아카이브는 한 페이지에 12개를 보여 줍니다.

### 이슈 페이지

- 넓은 화면에서 최대 1036px인 본문 바깥 영역과 한 열짜리 상단 소개 영역.
- 대상 주와 발행 주 표시는 [[generator-render]]의 기간 판정 규칙을 따릅니다.
- 풀폭 스택 이미지.
- 회색 take 박스.
- 본문은 평문 흐름입니다. 카드 프레임 없이 hairline으로 구분하고, 아웃라인 번호 `01`과
  bucket 카테고리 눈썹이 붙고, 하단에 내비가 있습니다.

## 공유 CSS

[styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css)에는 다음 공통 규칙이 있습니다.

- 디자인 토큰 — `--space-*`·`--radius-*`·`--shadow-*`·색·`--focus-ring`.
- 반응형 breakpoint.
- `:focus-visible` 링.
- `prefers-reduced-motion`.
- `.sr-only`.

## 한국어와 영어 선택

기본 언어는 한국어입니다. 공통 헤더의 언어 버튼으로 한국어와 English를 선택합니다.
영문 홈은 [articles/en/index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/en/index.html), 영문 아카이브는
[articles/en/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/en/archive.html)에서 제공하며, 배포 URL은 `/en/`으로 시작합니다.

영문 홈에는 번역이 있는 호만 표시합니다. 영문 아카이브는 번역이 없는 호도 한국어 제목과
`Korean only` 배지로 표시하고 한국어 원문에 연결합니다. `en`에는 제목과 요약, HTML·Markdown 경로가
있습니다. 영문판의 `reader_brief`가 있으면 영문 화면에서 이를 사용합니다.
날짜 인덱스의 주간호 항목도 대응하는 주간 인덱스와 같은 영문 주차 경로를 가리킵니다.

언어 버튼은 이미 있는 페이지로 이동하며, 클릭할 때 번역하지 않습니다.
과거 한국어 페이지에 `data-alternate-href`가 없으면 English 선택 시 영문 아카이브로 이동합니다.
조립기는 헤더 스크립트가 없는 과거 페이지의 배포용 사본에 스크립트를 추가합니다.
저장소의 과거 발행 HTML은 이 과정에서 수정하지 않습니다. (#1193)

## 클라이언트 JS

- [newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js) — 아카이브의 토픽/정렬/페이지
  상태를 정규화합니다. URL canonicalization은 `buildCanonicalArchiveUrl`이 합니다.
  안전 href 해소는 `getSafeNewsletterHref`가 하는데, 조작된 href를 안전한 주/일 경로로 폴백합니다.
  이미지-포워드 카드 HTML은 `renderArchiveCard`가 렌더합니다(16:9 썸네일 + kicker + 톱 기사 headline
  + 주 meta). 홈 "최신 소식" 그리드와 아카이브 그리드가 이 함수를 공유합니다.
  Node module로도 export되어 테스트됩니다.
- [site-header.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-header.js) — 공유 헤더를 `[data-site-header]` 요소에
  mount합니다(`mountSiteHeaders`). nav 항목은 홈/아카이브/GitHub입니다.
  다만 서빙 페이지는 헤더/푸터를 직접 마크업으로 하드코딩합니다.
  이슈 페이지의 헤더/푸터는 [[generator-render]]의 `homepageHeaderHtml`/`siteFooterHtml`가 렌더합니다.
- [site-intro.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-intro.js) — 홈 진입 인트로 영상
  (`assets/video/camera-hal-intro.mp4`, 16:9, 10초)을 배너로 붙입니다. 한국어 홈과 영문 홈이 이 파일과
  [site-intro.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/site-intro.css)를 함께 씁니다.
  - **어디에 붙나:** `#main-content`의 맨 앞, 최신 주간호 바로 위입니다. 재생 중에도 스크롤과 링크를
    그대로 쓸 수 있습니다.
  - **끝나면:** 마지막 장면("Camera HAL. Evolving with AI.")이 배너로 남고, 버튼이 건너뛰기/Skip에서
    닫기/Close로 바뀝니다. 닫으면 배너가 접히며 제거됩니다.
  - **언제 안 뜨나:** 같은 세션에서 이미 봤을 때(세션 쿠키 `camera_hal_intro_seen=1`)와 사용자가
    움직임 줄이기(`prefers-reduced-motion`)를 켰을 때입니다. 영상을 4초 안에 재생하지 못하거나 오류가
    나면 배너를 접고, 이때는 쿠키를 남기지 않습니다.
  - **크기:** 배너 높이는 `clamp(180px, 30vw, 340px)`입니다. 영상 위아래가 조금 잘리므로
    `object-position: center 40%`로 제목 문구가 보이게 맞췄습니다.
  - 예전에는 화면 전체를 덮는 modal(`dialog.showModal()`)이었습니다. 매주 돌아오는 독자가 세션마다
    최대 14초를 기다려야 해서, 화면을 막지 않는 배너로 바꿨습니다(#1394).

## 조립 (assemble)

파일이 두 군데로 나뉘어 있습니다. `index.html`은 repo root에 있고, CSS/JS/데이터는 `articles/` 아래에
있습니다. 그래서 **디스크에서 바로 열면 fetch가 404**입니다.

[assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js)가 이 문제를 풉니다.
repo-root `index.html`과 `articles/*`(css/·assets/·newsletters/·data/)를 `_site/` 웹 루트 하나로
평탄화합니다. 이때 서빙 URL(`css/styles.css`, `assets/js/…`)은 그대로 보존합니다.
평탄화 자체는 파일 복사로 합니다(`copyDirContents`).

서빙 경로를 디스크 경로로 되돌리는 일은 **다른 곳에서** 합니다. `articles/` 접두를 붙여 주는
`repoLocalPath`는 [article-image-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/article-image-resolver.js)에
있고, 이미지가 실제로 있는지 확인할 때 품질 검사와 이미지 검증이 씁니다. assemble 단계와는
무관합니다.

URL parity는 `assemble-site-url-parity.test.js`가 검증합니다.

## 프레젠테이션은 테스트로 잠긴 계약이다 (비자명)

이 표면 층은 결정론 테스트로 고정된 계약입니다. 표면을 고칠 때 반드시 지켜야 합니다.
계약은 두 갈래입니다. CSS는 테스트가 잠그고, HTML은 검증기가 잠급니다.

### CSS 구조 계약

[homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js)가 `styles.css`를
직접 읽습니다. 그리고 특정 셀렉터·선언·기하값·단일 blue 액센트(`#0066cc`)를 **리터럴로 assert**합니다.
쓰는 헬퍼는 `readStylesheet`·`exactSelectorBlock`·`assertCssDeclaration`입니다.

리터럴로 잠긴 값의 예입니다.

- 페이지 배경 순백 `#ffffff` — `.homepage`·`.newsletter-issue-page`. 그라디언트 없는 풀블리드입니다.
- issue hero는 장식 glow 없는 평문 — 테스트가 `.issue-hero::before`가 **없다**는 것을 assert합니다.
- `.archive-page-button.is-current` 배경 `#0066cc`.
- 아카이브 그리드의 열 수는 기본 1개, 700px부터 2개, 1000px부터 3개입니다.
- 홈의 `.reader-issue` 기본 그리드는 `minmax(0, 1fr)`입니다.
- 이슈 페이지 `.wrap`의 기본 너비는 `min(100% - 44px, 1036px)`입니다.
- issue-hero 단일 컬럼 — `grid-template-columns: 1fr`.
- `.issue-story-number`·`.camera-hal-takeaway`.
- `:root`의 `--text-tertiary` `#6e6e73` — 정렬 chevron은 data URI라 `var()`를 못 씁니다.
  같은 값을 손으로 한 번 더 적어 두었고, 테스트가 토큰과 리터럴을 함께 잠급니다.

잠기는 것은 값만이 아닙니다. 셀렉터 포맷까지 정확히 일치해야 합니다.
예를 들어 `.newsletter-card,\n.archive-card`처럼 콤마 뒤 개행까지 맞아야 합니다.

같은 테스트가 `index.html`의 마크업도 리터럴로 assert합니다.
최신 호, 별도 헤드라인, 최신 소식과 내비게이션이 대상입니다.

**→ 디자인 의도를 바꾸려면 테스트를 함께 수정해야 합니다.**
이것은 게이트를 약화하는 것이 아니라 바뀐 의도를 반영하는 것입니다. 둘을 구별하세요.

### HTML 계약

[validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js)가 강제합니다.
[[generator-validate]]가 이 검증기의 상위 layer입니다.

- `index.html` — `data/newsletters-weekly.json`·`data/homepage-headline.json`을
  repo-relative로 fetch해야 합니다.
- `archive.html` — `body.homepage` + `newsletter-archive.js` + 10개 `data-*` hook이 있어야 합니다.
- nav 라벨 — 홈/아카이브/GitHub.
- 이슈 페이지 — `issue-briefing`/`issue-section`/`source-list`/`reference-list` 클래스가 있어야 하고,
  source-list에는 https 링크가 필수입니다.
- anchor 여닫음 수가 일치해야 합니다.

## 바뀌어 온 과정

- **리디자인 본체** — PR #770–776(2026-07)이 Camera SW Newsroom 룩을 main에 반영했습니다.
  이때 구 latest-card/archive-preview/headline-card 구조가 제거됐습니다.
  구 초록 tagline 히어로와 latest/headline 카드 CSS 약 400줄, 그리고 그것을 잠그던 테스트 단언도
  함께 제거했습니다. `homepage-archive.test.js`의 shell 테스트는 라이브 shell-width 계약만 남겼습니다.
- **죽은 CSS 제거** — `hero-override.css`는 어떤 서빙 HTML도 링크하지 않던 죽은 파일이라
  #750에서 제거됐습니다.
- **handoff 재정렬** — PR #779–784(2026-07-10)가 풀블리드 순백 셸(페이지 배경 `#ffffff`,
  프레임·장식 그라디언트 제거)·한글 nav·이슈 평문 흐름(카드 프레임 없이 hairline 구분,
  아웃라인 번호 `01` + bucket 카테고리 눈썹, 하단 내비)으로 정렬했습니다.
  nav 한글화는 PR #780입니다.
- **handoff 정밀도** — PR #787–791(2026-07-12)이 handoff 정밀도를 더 맞췄습니다.
  초록 HALley 마스코트를 복원했고(#785의 파랑 리컬러를 handoff mockup 초록으로 되돌림.
  파일명과 CSS blue 액센트는 불변), featured 히어로 fallback을 풀블리드 대신 중앙 브랜드
  그래픽(`.featured-img.is-brand`)으로 바꿨고, 아카이브를 한 페이지(page size 12)로 만들었고,
  페이지 전환을 슬라이드-업으로 바꿨습니다.
- **이슈 페이지 재렌더** — weekly 10개(`2026-W19`~`2026-W28`) 페이지는 PR #778(2026-07-09)에 이어
  PR #784가 최종 레이아웃으로 재렌더 발행했습니다.
- **날짜 폴더는 구 레이아웃으로 남습니다** — `issue.json`이 없어 재렌더가 불가능하기 때문입니다.
  daily 시절 페이지를 그대로 두기로 한 결정은 #777에서 아카이브 유지로 종결했습니다.

  전환기에는 두 경로를 함께 썼습니다. 예를 들어 2026-07-27 생성은 `2026-07-27/`에
  HTML·Markdown을, `2026-W31/`에 그 두 파일과 `issue.json`을 썼습니다.
  현재 [생성 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)는 주간 경로만 만듭니다.
  과거 날짜 경로는 기존 링크를 유지하기 위해 남겨 둡니다.

관련 페이지: [[generator-render]], [[generator-validate]], [[generator-publish]], [[github-workflows]], [[weekly-newsletter-model]].

## 구성 파일

- [index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/index.html)
- [articles/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/archive.html)
- [articles/css/styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css)
- [articles/css/homepage.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/homepage.css)
- [articles/en/index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/en/index.html)
- [articles/en/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/en/archive.html)
- [articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js)
- [articles/assets/js/site-header.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-header.js)
- [articles/assets/js/site-intro.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-intro.js)
- [articles/css/site-intro.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/site-intro.css)
- [assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js)
- [validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js)
- [homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js)

---
**출처(repo 원본):** [index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/index.html) · [articles/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/archive.html) · [articles/assets/js/site-intro.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-intro.js) · [articles/css/site-intro.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/site-intro.css) · [articles/learning/ai-engineering/index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/learning/ai-engineering/index.html) · [articles/css/styles.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/styles.css) · [articles/css/learning.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/learning.css) · [src/shared/test/workflow/learning-page.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/learning-page.test.js) · [articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js) · [articles/assets/js/site-header.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/site-header.js) · [src/generator/publish/assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js) · [src/generator/validate/validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js) · [src/shared/test/workflow/homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js) · [articles/css/homepage.css](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/css/homepage.css) · [articles/en/index.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/en/index.html) · [articles/en/archive.html](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/en/archive.html) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)  
*마지막 갱신: 2026-12-15*
