# src/generator/validate

post-generation validator layer로, 발행 직전 산출물을 결정론적으로 검사하는 최종 방어선이다. PR 생성에 성공했다고 발행 준비가 끝난 것은 아니며(PR-creation success ≠ publish-ready), 이 layer가 통과해야 발행 후보가 된다.

디렉터리에는 독립 실행 가능한 validator 10개가 들어 있다.

- `validate-site.js` — `articles/data/newsletters.json`, 필수 필드, 날짜 형식, briefing/legacy section heading, subscription config를 점검한다.
- `validate-quality.js` — quality gate report를 `qualityGatePolicy`(→ [[newsletter-policy-json]]) 기준으로 검증한다.
- `validate-archive.js` — `historical-archive`를 통해 과거 발행 archive 상태(status)를 검증한다.
- `validate-url-parity.js` — `assembleSite()`를 임시 디렉터리에 조립해 이동 전 공개 URL이 backing file로 해석되는지(404 회귀 없음) 본다. 순수 정적 검사다.
- `validate-localization.js` — README/AGENTS/docs와 prompt host 파일의 raw English prose 노출을 점검한다.
- `validate-seo-metadata.js` — 정적 페이지의 필수 메타 태그(절대 URL), `sitemap.xml`, `robots.txt`를 검사한다.
- `validate-pr-body.js` — PR body의 한국어 heading과 editorial decision summary 구조를 검증한다.
- `validate-public-newsletter.js` — 공개 newsletter artifact와 article contract를 검사한다.
- `validate-llm-publication-quality.js` — 유일하게 LLM(`callLlmJson`)을 호출해 발행 품질을 판정하는 검사로, P1/P2/P3 severity를 다룬다.

CLAUDE.md는 `validate`를 "encoding, hygiene, fixtures, policy, config, site, quality, localization, ..."로만 요약하며(CLAUDE.md:41) validator를 일일이 나열하지는 않는다. 실제 이 layer의 validator는 위에 나열한 9개에 더해 `validate-external-images.js`(외부 이미지 URL 검증)까지 총 10개이며, 그 정본 목록은 package.json의 `validate:*` 스크립트(`validate:site`/`quality`/`archive`/`url-parity`/`localization`/`seo`/`public`/`llm-publication-quality`/`images`)다.

연결: [[publish-safety-contract]], [[generator-publish]], [[generator-quality]], [[review-pr-publish-flow]]. 원본 안전 규칙은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) 참고.

## 구성 파일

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
*마지막 갱신: 2026-06-28*
