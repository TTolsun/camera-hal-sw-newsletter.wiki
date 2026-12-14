# src/generator/validate

## 이 layer는 무엇인가

발행 직전에 구조·출처·이미지·번역이 계약에 맞는지 검사합니다.
대부분은 코드로 판정합니다. 별도 품질 검사인 `validate-llm-publication-quality.js`는 LLM도 호출합니다.

여기서 꼭 기억할 것이 하나 있습니다. **PR이 만들어졌다고 발행 준비가 끝난 게 아닙니다**
(PR-creation success ≠ publish-ready). 이 layer를 통과해야 비로소 발행 후보가 됩니다.

## 무엇을 검사하나

- `validate-site.js` — 발행 인덱스, 필수 필드, 날짜 형식,
  briefing/legacy section heading을 점검합니다. 기사 그림의 출처 캡션
  계약도 여기서 겁니다. 예전에는 날짜 폴더 호에만 걸려 있었지만, 지금은 독자가 실제로 여는
  주간호 페이지에도 같은 검사를 겁니다 — 걸려 있지 않던 동안 주간호는 캡션 규칙을 하나도 받지
  않았습니다.
- `validate-quality.js` — 품질 보고서를 정책값과 대조합니다. 이번 생성의 엄격한 검사 대상과
  과거 호에 대한 처리 차이는 [[publish-safety-contract]]를 보세요.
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
- `validate-llm-publication-quality.js` — `callLlmJson`으로 발행 품질을 판정하고 P1/P2/P3 심각도를 다룹니다.
- `validate-external-images.js` — 외부 이미지 URL을 검증합니다.
- `validate-translation-parity.js` — 영문판이 있는 호의 외부 링크와 기사·참고 링크 순서를
  한국어 원본의 렌더 결과와 대조합니다. 번역하지 않은 호는 따로 집계합니다. ([[generator-translate]])

## 어떤 명령으로 실행하나

`validate-*.js` 실행 파일은 11개입니다. 이 중 10개는 [package.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/package.json)의
`validate:*` 명령으로 실행합니다. `english-locale.js`는 이들이 호출하는 보조 모듈입니다.

- `npm run validate`에는 `validate:quality`가 포함됩니다.
- `npm run validate:post-generation`에는 `validate:llm-publication-quality`가 포함됩니다.
  두 묶음은 서로 다릅니다. 둘 다 `validate:translation-parity`를 실행합니다.
- [03 워크플로](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)는 PR을 만들기 전에
  `validate-pr-body.js`를 Node로 직접 실행해 본문의 판정과 발행 상태가 일치하는지 확인합니다.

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
**출처(repo 원본):** [src/generator/validate/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/validate/) · [package.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/package.json) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)  
*마지막 갱신: 2026-12-15*
