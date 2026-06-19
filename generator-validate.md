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

CLAUDE.md는 이 layer를 "site/quality/archive/url-parity/localization/seo/pr-body/public-newsletter/llm-publication-quality"로 서술하나, 코드에는 그 밖에 `validate-external-images.js`(이미지 URL 검증)도 함께 존재한다.

연결: [[publish-safety-contract]], [[generator-publish]], [[generator-quality]], [[review-pr-publish-flow]]. 원본 안전 규칙은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) 참고.

---
*마지막 갱신: 2026-06-19*
