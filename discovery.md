# src/discovery layer

candidate를 보강하는 Gemini source discovery layer. LLM은 newsletter article이 아니라 **discovery intent(proposal)**만 만들고, source binding과 evidence는 결정론 코드가 책임진다. 주요 책임은 다음과 같다.

- **source discovery** ([gemini-source-discovery.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-source-discovery.js)): Gemini가 topic-gap proposal과 candidate URL을 제안하면, registry domain 허용(`isUrlAllowed`)·중복·fetch·parser 추출(`parseSourceSpecificItems`)을 거쳐 candidate로 승격한다. dated evidence가 있는 URL은 `short`/main 자격(`hasDatedEvidence`)으로, dated evidence가 없는 URL도 거부하지 않고 `finalSelectionEligibility:'watchlist'`·`source_gap_risk:true`·`reference_only:true`로 표시해 승격한다(parser-backed release source만 concrete versioned 추출이 없으면 hard-reject). proposal과 validation report를 artifact로 기록한다.
- **source 중복 검사** ([check-source-duplicates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/check-source-duplicates.js)): URL/제목 기반 cluster로 묶어 manual-seed·reliability 순으로 canonical을 고르고(`canonicalRank`: manual-seed=0, official=1, upstream=2, official_release_note=3), 나머지는 `duplicate_of_selected_source`로, 오래된 항목은 `stale_claim_risk`(45/90일 경계)로 표시한다.
- **source fact 추출** ([extract-source-facts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/extract-source-facts.js)): candidate마다 fact 객체(claims, evidence_text, camera/HAL relevance 등)를 만든다. fetch 사용 여부에 따라 `source_fetch` 또는 `metadata_only` validation mode를 붙인다.
- **seed evidence 확장** ([seed-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/seed-evidence.js)): 수동 seed URL을 SSRF 가드(HTTPS 전용, private/internal host·DNS resolved private 주소 차단, redirect 제한)로 fetch하고 outgoing link를 따라가 primary/linked evidence pack을 만든 뒤 manual candidate와 병합한다.
- **evidence 검증** ([validate-candidate-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/validate-candidate-evidence.js)): `source_gap_risk`/`stale_claim_risk=high`/근거 없는 claim 등을 fail-closed로 판정해 `final_selection_blocked` 또는 `editor_review_required`로 표시한다.
- **usage budget** ([gemini-usage-budget.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-usage-budget.js)): `config/newsroom-budget.json` 기준으로 stage별 호출을 집계하고 soft/hard limit을 적용한다. optional stage는 hard limit에서 skip하고, required stage는 계속 진행하되 over-limit으로 기록한다.
- **source candidate 점수화** ([score-source-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/score-source-candidates.js)): reliability·relevance·HAL relevance·technical depth·recency·evidence strength를 가중합하고 duplicate/stale/marketing penalty를 빼서 `source_quality_score`와 strong/review/weak/blocked bucket을 매긴다.

코드 확인 사항: linked-evidence 본체 구현(types/schema/extractor/link-classifier/resolver, impact-classifier, event-bundle-builder, diagnostics — 총 8개)은 [[shared]] layer의 [src/shared/evidence/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/)에 있고, discovery 코드(예: [seed-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/seed-evidence.js)는 link-classifier를 직접 import)는 이를 직접 import해 소비한다. 과거 이들을 한데 묶어 re-export하던 `src/discovery/index.js` 배럴은 제거되었고, 소비자는 `src/shared/evidence/` 모듈을 직접 참조한다(직접 import 원칙). 이 layer는 [[collector]] 수집을 보강하며 [[deterministic-selection-vs-llm]] 원칙과 [[publish-safety-contract]]를 따른다.

## 구성 파일

- [check-source-duplicates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/check-source-duplicates.js)
- [extract-source-facts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/extract-source-facts.js)
- [gemini-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-client.js)
- [gemini-source-discovery-boundary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-source-discovery-boundary.js)
- [gemini-source-discovery.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-source-discovery.js)
- [gemini-usage-budget.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-usage-budget.js)
- [linked-evidence-candidate-expansion.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/linked-evidence-candidate-expansion.js)
- [score-source-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/score-source-candidates.js)
- [seed-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/seed-evidence.js)
- [linked-evidence-candidate-expansion.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/collect/linked-evidence-candidate-expansion.test.js)
- [source-discovery-handoff.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/collect/source-discovery-handoff.test.js)
- [gemini-usage-budget.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/common/gemini-usage-budget.test.js)
- [impact-classifier.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/impact-classifier.test.js)
- [linked-evidence-extractor.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/linked-evidence-extractor.test.js)
- [linked-evidence-link-classifier.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/linked-evidence-link-classifier.test.js)
- [linked-evidence-resolver.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/linked-evidence-resolver.test.js)
- [linked-evidence-schema.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/linked-evidence-schema.test.js)
- [source-aware-linked-evidence-baseline.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/source-aware-linked-evidence-baseline.test.js)
- [validate-candidate-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/validate-candidate-evidence.test.js)
- [validate-candidate-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/validate-candidate-evidence.js)

---
**출처(repo 원본):** [src/discovery/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/)  
*마지막 갱신: 2026-06-28*
