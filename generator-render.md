# src/generator/render

## 이 layer는 무엇인가

사람이 실제로 보는 뉴스레터 파일을 찍어내는 곳입니다. 만들어 내는 것은 HTML과 Markdown 같은
정적 산출물입니다. 용어가 낯설면 [[glossary]]를 보세요.

## 페이지 렌더링

`newsletter-renderer.js`가 issue를 `buildHtml`/`buildMarkdown`으로 렌더링합니다.

두 함수의 `locale` 옵션은 기본값이 `ko`이며, `en`을 전달하면 영문 UI를 렌더합니다.
공개 문구는 `locale/ko.js`와 `locale/en.js`에 있고, 내부 검토 보고서는 한국어를 유지합니다.

출처 URL과 기사 순서를 유지하면서 제목 등 표시 문구만 번역합니다.
`applyTranslation(issue, translation, { sourceText })`에 넘기는 `sourceText`는 UTF-8 원문 그대로입니다.
[[generator-translate]]가 모델 호출, 기사별 출처 제목 ID, 한영 대조와 부분 재시도를 맡습니다.
[translation-checks.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-checks.js)는 번역본도
`validate:public`과 같은 `validatePublicArticle`로 확인합니다. 이 함수는 검사 중 `public_article`을
정규화해 입력에 다시 넣으므로 원본을 보존하려면 사본을 넘겨야 합니다. (#1190, #1191, #1193, #1359)

`weekly-newsletter-page.js`는 발행 가능한 editor draft 하나를 weekly issue 페이지로 조립합니다
([[weekly-newsletter-model]] 참고). **이 빌더는 중복을 다시 걸러내지 않습니다.** 받은 section을
그대로 렌더합니다.

중복 판정 권한은 [[generator-reporter]]의 `weekly-duplicate-merge.js`에 있는 `resolveWeeklyArticles`
한 곳뿐입니다. `findWeeklyDuplicate`도 그 파일 안에서 정의되고 그 파일 안에서만 불립니다. 권한을
한 곳에 모은 이유는 이렇습니다. 렌더 단계에서 비슷한 기사를 다시 떨구면, 편집 단계가 "둘 다 유지"로
내린 결정이 `issue.json`에 남지 않습니다. 그러면 태그와 기사 수가 실제 발행 페이지와 어긋나고,
다음 실행이 같은 기사를 LLM에 또 물어보게 됩니다. (#931)

빌더가 따로 하는 일은 표시값을 계산해 렌더러에 넘기는 것입니다.

- 주 경계(`weekly_key`·시작일·끝일)를 계산하고, 대상 주(coverage)가 있으면 제목만 그쪽으로 바꿉니다.
- 히어로 부제(`summary`)는 에디터 레터(`intro_letter`)를 먼저 사용합니다. 저장된 레터는 공개 입력 지문
  (`intro_letter_source_hash`)이 지금 기사와 같고 결정론 검사를 통과할 때만 씁니다(레터 채택 규칙은
  [[generator-editor]]). 레터가 없으면 그 주 기사 headline에서 요약을 만들고, 기사 제목도 없으면
  `draft.summary`를 사용합니다. 이미지 수리처럼 이미 발행된 호를 다시 그릴 때는
  `preservePublishedProse`로 저장된 문장·순서를 그대로 둡니다.
- 제목 아래에는 "이번 주 핵심" 상자가 들어갑니다. [reader-brief.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reader-brief.js)가
  최종 공개 기사에서 기사별 제목·리드·의미 문장과 anchor를 결정론으로 뽑고(새 LLM 호출 없음), 렌더러는
  기사마다 제목과 한 문장만 보여 줍니다. 기사가 **정확히 1건**인 호는 상자가 본문 첫머리를 되풀이할
  뿐이라 상자를 넣지 않고 소개 문장을 제목 아래에 둡니다. 기사 순서·anchor·태그·이미지는
  [article-display.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/article-display.js) 하나가 정해 본문과 상자가 같은 값을 씁니다.
- 이슈 index·markdown route를 정하고 `buildHtml`/`buildMarkdown`을 불러 결과를 함께 돌려줍니다.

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
게이트가 통과시킵니다. 금지 방향도 예외 없이 모든 호에 적용합니다. 예전에는 이 규칙이 생기기
전에 발행된 호 53건이 이미 그 캡션을 달고 있어서 발행 대상 호에만 걸었지만, 그 53건을 지운
뒤로 예외를 둘 이유가 사라졌습니다. 예외를 되살리면 과거 호에 가짜 출처 캡션이 다시 들어가도
게이트가 통과시킵니다.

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

## 버전 비교와 기기 우회 표

[reader-guides.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/reader-guides.js)가 인식한 버전 비교와 실무 체크리스트는
렌더러가 별도 블록으로 보여 줍니다. 번역 검사는 항목별 수치와 식별자가 유지됐는지도 확인합니다.

[weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)가 대상 주에 맞게
[[state-stores]]의 기기 우회 장부를 읽습니다. 쿼크 코드 변경에 직접 등장하는 기기(`diff_code`)만
주간호에 싣습니다. 해당 기기가 없거나 표 생성이 실패하면 표를 생략합니다.
최근 4주 요약은 네 주를 빠짐없이 조회했다는 기록이 있을 때만 붙입니다. (#1387)

## 영문판 렌더링

[english-edition.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/english-edition.js)가 한국어 `issue.json`과 번역 문구
`translation.en.json`을 합쳐 영문 페이지를 만듭니다. [english-locale.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/english-locale.js)는
영문판이 연결된 주간호마다 현재 원본에 번역을 적용할 수 있는지 확인합니다. (#1195)
원본이 바뀌었을 때의 처리와 공개 전 검사는 [[generator-translate]]를 보세요.

## 관련 페이지

[[generator-publish]], [[generator-editor]], [[generator-quality]], [[pipeline]].

## 구성 파일

- [device-workarounds.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js) — 대상 주의 공개 가능한 기기와 최근 4주 요약을 고릅니다.
- [translation-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/translation-state.js) — 원본에 맞지 않는 번역과 색인 정보를 정리합니다.

- [apply-translation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/apply-translation.js) — 원본 해시와 기사 키를 검사하고 번역 문구만 적용합니다. 기사 `id`가 없으면 `sectionIdentity`, 참고 기사는 URL이 키입니다.
- [english-edition.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/english-edition.js) — `issue.json`과 `translation.en.json`으로 주간호 영문판을 렌더하고 두 인덱스의 `en` 필드와 sitemap을 갱신합니다.
- [ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/locale/ko.js) — 한국어 공개 UI 문구입니다.
- [en.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/locale/en.js) — 영어 공개 UI 문구입니다.
- [review-report-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/review-report-renderer.js) — 내부 검토 보고서를 한국어로 렌더합니다.

- [article-display.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/article-display.js) — 기사 순서·anchor·태그·최종 이미지를 정하는 순수 helper입니다. 본문 렌더러와 reader brief가 함께 씁니다.
- [article-image-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/article-image-resolver.js)
- [generate-sitemap.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/generate-sitemap.js)
- [newsletter-image-audit-labels.ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-image-audit-labels.ko.js)
- [newsletter-image-audit.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-image-audit.js)
- [newsletter-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-renderer.js)
- [newsletter-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-schema.js)
- [reader-brief.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reader-brief.js) — 최종 공개 기사로 "이번 주 핵심"용 projection(`reader_brief`)을 만듭니다. 주간 목록 항목과 영문판에도 같은 값이 실립니다.
- [reference-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js)
- [seo-metadata.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/seo-metadata.js)
- [weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)
- [weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js)

- [archive-article-tags.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/archive-article-tags.js) — 과거 공개 페이지의 기사별 topic 태그를 계획·적용합니다. 근거가 모호한 옛 분류는 AOSP 같은 정밀 분류로 바꾸지 않고, 기존 category 범위 밖의 바이트는 그대로 둡니다(#1317).
- [archive-publication.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/archive-publication.js) — 이미 공개된 파일만 읽는 아카이브 경계입니다. 공개 문장·출처·이미지·앵커 보존 검사와 옛 날짜 페이지 복원을 제공하며, 지원하지 않는 마크업은 실패로 닫습니다(#1317).

---
**출처(repo 원본):** [src/generator/render/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/render/) · [articles/assets/js/newsletter-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/assets/js/newsletter-archive.js) · [src/generator/translate/translation-checks.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-checks.js) · [src/generator/reporter/reader-guides.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/reader-guides.js) · [src/generator/validate/english-locale.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/english-locale.js)  
*마지막 갱신: 2026-12-15*
