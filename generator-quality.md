# src/generator/quality

quality layer는 editor 초안과 reporter candidate, fact-checker 결과를 받아 발행 가능 여부를 판정하는 결정론(deterministic) 안전 게이트다. 진입점은 [newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js)의 `buildNewsletterQualityReport`로, 섹션별 deduction을 모아 `status`(PASS / NEEDS_FIX)와 metrics를 담은 리포트를 만든다.

핵심은 [[quality-gate-llm-handoff]]대로 편집 품질·깊이 점수는 더 이상 코드가 매기지 않는다는 점이다. 코드 주석과 `determineQualityStatus`가 명시하듯, 기사 유용성 판정은 fact-checker LLM의 `factCheck.article_quality.publishable` 불리언이 맡고, 코드는 source gap·must_fix·blocking deduction·unpublishable 기사만 boolean AND로 검사한다. `score`(100 - deductions)는 남아 있으나 게이트는 threshold 비교가 아니다.

quality 텍스트 정규화 primitive는 [quality-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-text.js)(`text`/`sectionText`)에 모여 binding·deduction·markdown 모듈이 공유한다. claim matching과 section binding은 [candidate-claim-matching.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/candidate-claim-matching.js)(URL key·candidate identity·binding index)와 [quality-section-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-section-binding.js)(title/date/version/api 유사도 tie-break로 섹션을 source candidate에 묶는 발행 게이트)가 담당한다. 바인딩 실패·모호·증거 불일치는 hard blocker가 된다.

stale claims는 [stale-claims.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/stale-claims.js)의 `scrubStaleClaims`가 처리한다. 드롭된 섹션의 claim이나 출처로 뒷받침되지 않는 release claim을 summary/briefing/action_items에서 제거하고, 살아남은 final 섹션이 같은 claim을 재사용하면 stale 고아로 보지 않는다. claim 이슈 분류는 [claim-source-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-source-binding.js)와 [claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)의 reason-code 매핑 테이블을 쓴다. claim-source 바인딩은 fail-closed가 원칙이지만, claim이 이미 resolved·allowed 지원 evidence를 갖고 유일한 blocker가 해석 불가한 redundant `unknown_evidence_id` 하나뿐이면 그 참조만 advisory로 강등해(claim-level salvage, #651) stray id 하나로 기사 전체가 drop되는 것을 막는다 — 지원 evidence가 전무하거나 다른 blocker(source mismatch·blocked evidence·미지원 fact·overclaim)가 있으면 그대로 fail-closed다.

newsletter-quality 모듈은 thin-week salvage(`salvagePublishableSubset`)도 제공해, 전체 라인업이 NEEDS_FIX여도 fact-check 흔적이 깨끗한 PASS 부분집합이 최소 기사 수를 채우면 그 부분집합만 발행하도록 재게이트한다. public 산출물 검증은 [public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/public-newsletter.js), 렌더된 issue 구조 검증은 [rendered-issue-structure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/rendered-issue-structure.js), 과거 archive 상태 점검은 [historical-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/historical-archive.js)가 맡는다. composition·bucket·primary camera stack 정책 값은 [[config-driven-policy]]의 newsletter-policy에서 읽는다.

## 구성 파일

- [candidate-claim-matching.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/candidate-claim-matching.js)
- [claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)
- [claim-source-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-source-binding.js)
- [historical-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/historical-archive.js)
- [newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js)
- [public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/public-newsletter.js)
- [quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js)
- [quality-markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-markdown.js)
- [quality-section-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-section-binding.js)
- [quality-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-text.js)
- [rendered-issue-structure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/rendered-issue-structure.js)
- [section-scope-fallback-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/section-scope-fallback-rules.js)
- [stale-claims.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/stale-claims.js)

---
**출처(repo 원본):** [src/generator/quality/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/)  
*마지막 갱신: 2026-06-28*
