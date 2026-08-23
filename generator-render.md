# src/generator/render

## 이 layer는 무엇인가

사람이 실제로 보는 뉴스레터 파일을 찍어내는 곳입니다. 만들어 내는 것은 HTML과 Markdown 같은
정적 산출물입니다. 용어가 낯설면 [[glossary]]를 보세요.

## 페이지 렌더링

`newsletter-renderer.js`가 issue를 `buildHtml`/`buildMarkdown`으로 렌더링합니다.

`weekly-newsletter-page.js`는 발행 가능한 editor draft 하나를 weekly issue 페이지로 조립합니다
([[weekly-newsletter-model]] 참고). weekly 페이지는 두 가지를 더 합니다.

- 같은 주제가 겹치면 `findWeeklyDuplicate`로 중복을 제거합니다.
- 요약 문구를 실제 기사 headline에서 만들어 냅니다.

## 대상 주 표시

weekly 페이지는 발행 주(`weekly_key`)와 대상 주(coverage)를 함께 보여줍니다
([[weekly-newsletter-model]]의 이중 정체성). 제목·kicker·아카이브 카드가 대상입니다.

표시는 세 variant로 갈립니다(`issueCoverageVariant`, newsletter-renderer.js).

- `iso_week` — coverage 3필드(`coverage_week_key`·시작일·끝일)가 모두 유효합니다.
  제목과 kicker를 대상 주로 바꾸고, "발행 WNN" 보조 배지를 답니다.
- `legacy_rolling` — 실제 ISO 주가 아닌 rolling 조회 범위입니다. 주 라벨을 붙일 근거가 없으므로
  날짜 범위만 "대상" 접두로 보여줍니다.
- `unverified` — `coverage_mode`가 명시적으로 unverified이거나, `weekly_key`는 있는데 coverage
  필드가 통째로 없는 과거호입니다. 모르는 기간을 발행 주 날짜로 아는 것처럼 꾸미지 않고
  **"대상 기간 미확인"**으로 표시합니다.

아카이브·홈 카드의 판정 정본은
[articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js)의
`entryCoverageVariant`입니다. 이슈 페이지(`issueCoverageVariant`)와 같은 규칙을 씁니다 —
기준이 갈리면 카드와 이슈 페이지가 서로 다른 기간을 보여주기 때문입니다. (#933)

## 카드에 붙는 topic 태그

`weeklyTopicTags`(newsletter-renderer.js)가 그 주 기사(section)들의 relevance bucket을 아카이브·홈
카드의 topic 태그로 집계합니다. 변환은 `BUCKET_TOPIC_TAGS` 맵이 맡습니다
(Camera HAL/Android/Driver/Image Processing/AI/SoC Platform). lead 기사의 topic은 `tags[0]`이고,
이것이 카드 kicker가 됩니다.

`weekly-newsletter-output.js`는 카드 분류에 이 값을 씁니다. 이슈 레벨 `editor.tags`는 기본값이
단조로워서 쓰지 않습니다.

## 기사 이미지 resolver

`article-image-resolver.js`가 fallback 계약을 **코드로 강제**합니다. 두 조각이 있습니다.

- `FALLBACKS` — 로컬 대체 이미지들입니다(`assets/images/fallback/*.svg`).
- `fallbackKindForSection` — section label을 보고 ai/cpp/android/default 중 하나를 고릅니다.

내려가는 조건은 셋 중 하나입니다. selected image가 없거나, HTTPS가 아니거나, 검증에 실패한
경우입니다. 그러면 로컬 fallback으로 내려갑니다.

외부 URL이 HTTP 검증을 통과해도 그대로 쓰지 않습니다. `selectedImageHasValidCandidate`로
출처(provenance) candidate가 metadata audit까지 통과해야 씁니다. 통과하지 못하면 fallback으로
대체합니다. 이것은 **기사 이미지를 아무 URL로나 바꾸지 않는다**는 계약과 일치합니다
([[publish-safety-contract]]).

## 출처 캡션은 출처에서 온 그림에만 붙습니다

기사 그림 아래에는 `이미지: [출처 제목](출처 URL)` 형태의 캡션이 붙습니다. 그런데 **로컬
fallback 그림에는 붙이지 않습니다.** 그 그림은 어느 기사에서도 오지 않았기 때문입니다. 붙이면
그 기사에서 가져온 그림처럼 보입니다.

판정 기준은 **최종적으로 렌더되는 경로**입니다(`isFallbackImagePath`, [[shared]]의
`render/image-candidates.js`). `resolvedImage.usedFallback` 플래그는 쓰지 않습니다. 이유가
둘입니다. 첫째, 플래그가 false인데 경로는 이미 fallback인 발행물이 실재합니다. 둘째, 렌더
결과만 보는 품질 게이트는 경로로 판정할 수밖에 없어서, 렌더러만 플래그를 더 보면 두 층의
답이 갈립니다.

품질 게이트는 이 규칙을 **양방향으로** 검사합니다([[generator-quality]]의
`rendered-issue-structure.js`). 출처에서 온 그림에는 캡션 출처 링크를 요구하고, fallback
그림에 출처 캡션이 붙어 있으면 거꾸로 막습니다. 한쪽만 검사하면 가짜 출처가 다시 생겨도
게이트가 통과시킵니다. 단 금지 방향은 발행 대상 호에만 적용합니다 — 이 규칙이 생기기 전에
발행된 호에는 이미 그 캡션이 들어 있어, 전체에 적용하면 내용과 무관한 PR까지 막힙니다.

## 이미지 audit과 메타데이터

- `newsletter-image-audit.js` — image candidate를 content-type·크기·tracking/logo 패턴 등으로
  점검합니다. 결과에는 한글 reason label을 붙입니다(`newsletter-image-audit-labels.ko.js`).
  ([[reason-codes-and-failure-modes]])
- `seo-metadata.js` — site base URL, 기본 OG image, 필수 SEO/share 메타 태그 세트
  (canonical, Open Graph, Twitter card), sitemap XML 빌더를 모아둡니다.
- `generate-sitemap.js` — `articles/data/newsletters-weekly.json`에서 weekly issue를 읽어
  `articles/sitemap.xml`을 만듭니다. 이 산출물은 publish PR commit allowlist를 통해 main에
  반영됩니다.

## 코드 메모에 적힌 주의점

- **디스크 경로 주의.** 서빙 URL의 `assets/`는 디스크에서 `articles/assets/` 아래에 있습니다.
  `repoLocalPath`가 `articles/` 접두를 붙이기 때문입니다(#262 phase 6).
- `weekly-newsletter-page.js`는 자기 자신이 순수 빌더라고 밝힙니다. daily 파이프라인이 이 파일을
  직접 호출하지는 않습니다.

## 관련 페이지

[[generator-publish]], [[generator-editor]], [[generator-quality]], [[pipeline]].

## 구성 파일

- [article-image-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/article-image-resolver.js)
- [generate-sitemap.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/generate-sitemap.js)
- [newsletter-image-audit-labels.ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-image-audit-labels.ko.js)
- [newsletter-image-audit.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-image-audit.js)
- [newsletter-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-renderer.js)
- [newsletter-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-schema.js)
- [reference-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js)
- [seo-metadata.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/seo-metadata.js)
- [weekly-deep-dive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-deep-dive.js)
- [weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)
- [weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js)

---
**출처(repo 원본):** [src/generator/render/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/) · [articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js)  
*마지막 갱신: 2026-08-23*
