# src/generator/validate

## 이 layer는 무엇인가

발행 직전에 산출물이 안전한지 검사하는 **마지막 방어선**입니다. 검사는 결정론적입니다.
LLM이 끼지 않고 코드가 판정한다는 뜻입니다. 용어가 낯설면 [[glossary]]를 보세요.

여기서 꼭 기억할 것이 하나 있습니다. **PR이 만들어졌다고 발행 준비가 끝난 게 아닙니다**
(PR-creation success ≠ publish-ready). 이 layer를 통과해야 비로소 발행 후보가 됩니다.

## validator 10개

디렉터리에는 각각 따로 실행할 수 있는 validator 10개가 들어 있습니다.

- `validate-site.js` — `articles/data/newsletters.json`, 필수 필드, 날짜 형식,
  briefing/legacy section heading을 점검합니다. 기사 그림의 출처 캡션
  계약도 여기서 겁니다. 예전에는 날짜 폴더 호에만 걸려 있었지만, 지금은 독자가 실제로 여는
  주간호 페이지에도 같은 검사를 겁니다 — 걸려 있지 않던 동안 주간호는 캡션 규칙을 하나도 받지
  않았습니다.
- `validate-quality.js` — quality gate report를 `qualityGatePolicy` 기준으로 검증합니다
  (→ [[newsletter-policy-json]]).
- `validate-archive.js` — `historical-archive`를 통해 과거 발행 archive 상태(status)를 검증합니다.
- `validate-url-parity.js` — `assembleSite()`를 임시 디렉터리에 조립해, 이동 전 공개 URL이 backing
  file로 해석되는지 봅니다. 404 회귀가 없는지 확인하는 것입니다. 순수 정적 검사입니다.
- `validate-localization.js` — 검사 함수 6개로 한국어 표시값과 raw English prose를 함께 봅니다.
  README/AGENTS/docs와 prompt host 파일에 영어 prose가 노출되는지 보고, 발행 산출물의 issue title,
  홈 헤드라인 데이터, 최신 공개 artifact, source registry의 usageHint에 한국어 표시값이 있는지도
  봅니다. 제목 판정 규칙은 `src/shared/common/issue-title.js` 한곳에서 읽습니다. 실제로 2026-09-07
  실행을 막은 것이 이 경로입니다 (#1106).
- `validate-seo-metadata.js` — 정적 페이지의 필수 메타 태그(절대 URL)와 `sitemap.xml`,
  `robots.txt`를 검사합니다.
- `validate-pr-body.js` — PR body의 한국어 heading과 editorial decision summary 구조를 검증합니다.
- `validate-public-newsletter.js` — 공개 newsletter artifact와 article contract를 검사합니다.
  주간호 페이지에도 같은 콘텐츠 계약 레인이 있습니다(`validateIndexedWeeklyNewsletters`).
  색인된 주간호 전부를 검사하되, 이번에 변경된 주간 키(와 이번 발행 주 키)만 hard fail이고
  나머지 과거 호는 경고로만 남습니다 — 과거 호 하나가 어긋났다고 이후 모든 발행 검증이 막히지
  않게 하기 위해서입니다. issue.json 이미지 필드 같은 구조 검사는 이 레인이 아니라 발행 시점
  게이트가 맡습니다.
- `validate-llm-publication-quality.js` — 발행 품질을 판정합니다. **10개 중 유일하게 LLM
  (`callLlmJson`)을 호출하는 검사이며** P1/P2/P3 severity를 다룹니다.
- `validate-external-images.js` — 외부 이미지 URL을 검증합니다.

## 어떻게 실행되나 (10개가 한곳에 모여 있지 않다)

CLAUDE.md는 `validate`를 "encoding, hygiene, fixtures, policy, config, site, quality,
localization, ..."로만 요약하며(CLAUDE.md:52) validator를 일일이 나열하지 않습니다.

실행 경로는 두 갈래입니다. **한 목록만 봐서는 10개를 다 찾을 수 없으니 주의하세요.**

- **9개는 package.json의 `validate:*` 스크립트로 실행됩니다** —
  `validate:site`/`quality`/`archive`/`url-parity`/`localization`/`seo`/`public`/
  `llm-publication-quality`/`images`.
- **`validate-pr-body.js` 하나는 npm 스크립트가 없습니다.**
  workflow가 직접 부릅니다(`.github/workflows/newsletters-03-editor-pr.yml`).
  (2026-07-16 코드로 확인.)

## 연결

[[publish-safety-contract]], [[generator-publish]], [[generator-quality]], [[review-pr-publish-flow]].
원본 안전 규칙은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)를 참고하세요.

## 구성 파일

- [validate-translation-parity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-translation-parity.js)

- [english-locale.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/english-locale.js) — 선택 en 필드와 영문 파일을 검증하며 날짜 인덱스를 주간 인덱스와 대조합니다.

- [validate-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-archive.js)
- [validate-external-images.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-external-images.js)
- [validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js)
- [validate-localization.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-localization.js)
- [validate-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-pr-body.js)
- [validate-public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-public-newsletter.js)
- [validate-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-quality.js)
- [validate-seo-metadata.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-seo-metadata.js)
- [validate-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-site.js)
- [validate-url-parity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-url-parity.js)

---
**출처(repo 원본):** [src/generator/validate/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/)  
*마지막 갱신: 2026-09-28*
