# src/generator/render

newsletter 정적 산출물(HTML/Markdown)을 만들어 내는 render layer다. `newsletter-renderer.js`가 issue를 `buildHtml`/`buildMarkdown`으로 렌더링하고, `weekly-newsletter-page.js`가 발행 가능한 editor draft 하나를 weekly issue 페이지로 조립한다([[weekly-newsletter-model]] 참고). weekly 페이지는 같은 주제 중복을 `findWeeklyDuplicate`로 제거하고, 요약 문구를 실제 기사 headline에서 생성한다. `weeklyTopicTags`(newsletter-renderer.js)는 그 주 기사(section)들의 relevance bucket을 아카이브/홈 카드의 topic 태그로 집계하며(`BUCKET_TOPIC_TAGS` 맵: Camera HAL/Android/Driver/Image Processing/AI/SoC Platform, lead 기사 topic=`tags[0]`=카드 kicker), `weekly-newsletter-output.js`가 이슈 레벨 `editor.tags`(단조로운 기본값) 대신 이를 카드 분류로 쓴다.

article image resolver는 `article-image-resolver.js`에 있고 fallback 계약을 코드로 강제한다. `FALLBACKS`(`assets/images/fallback/*.svg`)와 `fallbackKindForSection`(section label로 ai/cpp/android/default 선택)을 두고, selected image가 없거나 HTTPS가 아니거나 검증 실패면 로컬 fallback으로 내려간다. 외부 URL이 HTTP 검증을 통과해도 `selectedImageHasValidCandidate`로 출처(provenance) candidate가 metadata audit을 통과해야만 그대로 쓰고, 아니면 fallback으로 대체한다 — 임의 URL 대체 금지 계약과 일치한다([[publish-safety-contract]]).

`newsletter-image-audit.js`는 image candidate를 content-type·크기·tracking/logo 패턴 등으로 점검하고 한글 reason label(`newsletter-image-audit-labels.ko.js`)을 붙인다([[reason-codes-and-failure-modes]]). `seo-metadata.js`는 site base URL·기본 OG image·필수 SEO/share 메타 태그 세트(canonical, Open Graph, Twitter card)와 sitemap XML 빌더를 모은다. `generate-sitemap.js`는 `articles/data/newsletters-weekly.json`에서 weekly issue를 읽어 `articles/sitemap.xml`을 생성하며, 그 산출물은 publish PR commit allowlist로 main에 반영된다.

코드 메모상 디스크 경로 주의: 서빙 URL의 `assets/` 는 디스크에서 `articles/assets/` 아래에 있고(`repoLocalPath`가 `articles/` 접두를 붙인다, #262 phase 6), `weekly-newsletter-page.js`는 자기 자신을 daily 파이프라인이 직접 호출하지 않는 순수 빌더라고 밝힌다.

관련 페이지: [[generator-publish]], [[generator-editor]], [[generator-quality]], [[pipeline]].

## 구성 파일

- [article-image-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/article-image-resolver.js)
- [generate-sitemap.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/generate-sitemap.js)
- [newsletter-image-audit-labels.ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-image-audit-labels.ko.js)
- [newsletter-image-audit.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-image-audit.js)
- [newsletter-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-renderer.js)
- [newsletter-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-schema.js)
- [reference-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js)
- [seo-metadata.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/seo-metadata.js)
- [weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)
- [weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js)

---
**출처(repo 원본):** [src/generator/render/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/)  
*마지막 갱신: 2026-07-13*
