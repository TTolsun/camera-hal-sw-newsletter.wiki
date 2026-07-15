# src/generator/quality

## 무엇을 하는 곳인가

**발행해도 되는지 판정하는 안전 관문**입니다. editor 초안, reporter candidate, fact-checker 결과를
받아서 판정합니다. LLM이 끼지 않고 코드가 정하므로 같은 입력이면 늘 같은 결과가 나옵니다.

진입점은 [newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js)의
`buildNewsletterQualityReport`입니다. 섹션별 deduction(감점)을 모아 리포트를 만듭니다.
리포트에는 `status`(`PASS` 또는 `NEEDS_FIX`)와 metrics가 담깁니다.

## 글의 품질은 코드가 매기지 않는다

이 layer에서 가장 중요한 점입니다. [[quality-gate-llm-handoff]]에 따라 **편집 품질과 깊이 점수는
더 이상 코드가 매기지 않습니다.**

기사가 쓸 만한지는 fact-checker LLM이 판정합니다. 그 판정은 `factCheck.article_quality.publishable`
불리언 하나로 들어옵니다. 코드 주석과 `determineQualityStatus`가 이 점을 분명히 밝히고 있습니다.

코드가 보는 것은 안전 조건뿐입니다. source gap, must_fix, blocking deduction, unpublishable 기사
이 네 가지만 boolean AND로 검사합니다.

`score`(100에서 deduction을 뺀 값)는 아직 남아 있습니다. 하지만 **게이트는 이 점수를 기준값과 비교하지
않습니다.** 참/거짓 판정입니다.

## 주장을 출처에 묶기

텍스트를 다루기 좋게 다듬는 기본 함수는 [quality-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-text.js)에
모여 있습니다(`text`, `sectionText`). binding, deduction, markdown 모듈이 이것을 함께 씁니다.

claim(주장)을 후보에 맞추고 섹션을 출처에 묶는 일은 두 파일이 나눠 맡습니다.

- [candidate-claim-matching.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/candidate-claim-matching.js) —
  URL key, candidate identity, binding index를 다룹니다.
- [quality-section-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-section-binding.js) —
  섹션을 source candidate에 묶는 발행 게이트입니다. 후보가 여럿이라 애매하면
  title, date, version, api의 유사도로 우열을 가립니다.

바인딩이 실패하거나, 모호하거나, 증거가 안 맞으면 hard blocker가 됩니다. 곧 발행이 막힙니다.

## 낡은 주장 걷어내기

[stale-claims.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/stale-claims.js)의 `scrubStaleClaims`가 처리합니다.
근거가 사라졌는데 남아 있는 주장을 summary, briefing, action_items에서 제거합니다.
대상은 두 가지입니다. 드롭된 섹션의 claim, 그리고 출처가 뒷받침하지 않는 release claim입니다.
단 살아남은 final 섹션이 같은 claim을 다시 쓰고 있으면 낡은 고아로 보지 않습니다.

claim 이슈를 분류할 때는 [claim-source-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-source-binding.js)와
[claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)의 reason-code 매핑 테이블을 씁니다.

## 하나 남은 stray id 때문에 기사를 버리지 않는다

claim과 출처를 묶는 일은 fail-closed가 원칙입니다. 확실하지 않으면 막습니다.

여기에 좁은 예외가 하나 있습니다(claim-level salvage). 다음 조건을 **모두** 만족할 때만 적용됩니다.

- claim이 이미 resolved·allowed 상태의 지원 evidence를 갖고 있다.
- 유일하게 남은 차단 사유가 해석할 수 없는 redundant `unknown_evidence_id` 하나뿐이다.

이때는 그 참조 하나만 참고용(advisory)으로 강등합니다. 떠도는 id 하나 때문에 기사 전체가 버려지는 것을
막으려는 장치입니다(#651).

반대로 지원 evidence가 아예 없거나, 다른 차단 사유가 있으면 그대로 막습니다.
다른 차단 사유란 source mismatch, blocked evidence, 뒷받침 없는 fact, overclaim(과장된 주장)입니다.

## 조용한 주에 살릴 수 있는 것만 살리기

newsletter-quality 모듈은 thin-week salvage(`salvagePublishableSubset`)도 제공합니다.
전체 라인업이 `NEEDS_FIX`여도 그중 fact-check 흔적이 깨끗한 `PASS` 부분집합이 있을 수 있습니다.
그 부분집합이 최소 기사 수를 채우면, 그것만 발행하도록 다시 게이트를 겁니다.

## 나머지 검증 파일

- [public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/public-newsletter.js) — 공개 산출물 검증
- [rendered-issue-structure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/rendered-issue-structure.js) — 렌더된 issue 구조 검증
- [historical-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/historical-archive.js) — 과거 archive 상태 점검

composition, bucket, primary camera stack 정책 값은 [[config-driven-policy]]의 newsletter-policy에서 읽습니다.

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
*마지막 갱신: 2026-07-16*
