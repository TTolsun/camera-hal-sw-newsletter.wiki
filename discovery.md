# src/discovery layer

수집한 후보를 **보강하는** layer입니다. Gemini에게 새 출처를 물어 후보를 늘리고, 후보마다 근거를 붙이고
점수를 매깁니다.

여기서 LLM이 하는 일에는 분명한 한계가 있습니다. LLM은 뉴스레터 기사를 쓰지 않습니다.
**discovery intent(proposal), 즉 제안만** 냅니다. 출처 연결(source binding)과 근거(evidence)는
결정론 코드(같은 입력이면 늘 같은 결과가 나오는, LLM이 끼지 않는 코드)가 책임집니다. ([[glossary]])

## 새 출처 찾기

[gemini-source-discovery.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-source-discovery.js)가 맡습니다.
Gemini가 topic-gap proposal과 candidate URL을 제안합니다. 그 제안이 곧바로 후보가 되지는 않습니다.
registry domain 허용(`isUrlAllowed`)·중복·fetch·parser 추출(`parseSourceSpecificItems`)을 거쳐야
candidate로 승격합니다.

승격하는 방식은 날짜가 확인되는 근거(dated evidence)가 있는지에 따라 갈립니다.

- dated evidence가 있는 URL — `short`/main 자격을 줍니다(`hasDatedEvidence`).
- dated evidence가 없는 URL — 거부하지 않습니다. 대신 `finalSelectionEligibility:'watchlist'`,
  `source_gap_risk:true`, `reference_only:true`로 표시해 승격합니다.

예외가 하나 있습니다. parser-backed release source는 concrete versioned 추출이 없으면 hard-reject합니다.

proposal과 validation report는 artifact(사람이 검토하라고 남기는 파일)로 기록합니다.

## 중복 출처 골라내기

[check-source-duplicates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/check-source-duplicates.js)가 맡습니다.
URL과 제목을 기준으로 비슷한 것끼리 cluster로 묶습니다. 그 안에서 manual-seed와 reliability 순으로
대표(canonical)를 하나 고릅니다. 순위는 `canonicalRank`로 정하며 manual-seed=0, official=1,
upstream=2, official_release_note=3입니다.

대표로 뽑히지 못한 나머지는 `duplicate_of_selected_source`로 표시합니다.
오래된 항목은 `stale_claim_risk`로 표시하며, 기준 경계는 45일과 90일입니다.

## 후보에서 사실 뽑아내기

[extract-source-facts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/extract-source-facts.js)가 맡습니다.
candidate마다 fact 객체를 만듭니다. claims, evidence_text, camera/HAL relevance 등이 들어갑니다.
fetch를 썼는지에 따라 validation mode를 `source_fetch` 또는 `metadata_only`로 붙입니다.

## seed 근거 확장

[seed-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/seed-evidence.js)가 맡습니다. 사람이 수동으로 넣은 seed URL을
fetch합니다. 이때 SSRF 가드를 겁니다. HTTPS만 허용하고, private/internal host와 DNS로 풀었을 때
private으로 나오는 주소를 막고, redirect를 제한합니다.

그다음 문서 안의 outgoing link를 따라가 primary/linked evidence pack을 만들고,
이를 manual candidate와 병합합니다.

## 근거 검증

[validate-candidate-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/validate-candidate-evidence.js)가 맡습니다.
`source_gap_risk`, `stale_claim_risk=high`, 근거 없는 claim 같은 것을 fail-closed로 판정합니다.
확실하지 않으면 통과시키지 않는다는 뜻입니다. 판정 결과는 `final_selection_blocked` 또는
`editor_review_required`로 표시합니다.

## 호출량 예산

[gemini-usage-budget.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-usage-budget.js)가 맡습니다.
`config/newsroom-budget.json`을 기준으로 stage별 호출 수를 집계하고 soft/hard limit을 적용합니다.

한도에 걸렸을 때의 처리는 stage 종류에 따라 다릅니다.

- optional stage — hard limit에서 skip합니다.
- required stage — 계속 진행하되 over-limit으로 기록합니다.

## 출처 후보 점수화

[score-source-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/score-source-candidates.js)가 맡습니다.
reliability·relevance·HAL relevance·technical depth·recency·evidence strength를 가중합합니다.
거기서 duplicate/stale/marketing penalty를 뺍니다. 결과로 `source_quality_score`를 내고
strong/review/weak/blocked bucket을 매깁니다.

## 코드 확인 사항

linked-evidence의 본체 구현은 이 layer에 없습니다. types/schema/extractor/link-classifier/resolver,
impact-classifier, event-bundle-builder, diagnostics까지 총 8개이며, [[shared]] layer의
[src/shared/evidence/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/)에 있습니다.

discovery 코드는 이를 직접 import해 씁니다. 예를 들어
[seed-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/seed-evidence.js)는 link-classifier를 직접 import합니다.
예전에는 이들을 한데 묶어 re-export하던 `src/discovery/index.js` 배럴이 있었지만 제거되었습니다.
지금은 소비자가 `src/shared/evidence/` 모듈을 직접 참조합니다(직접 import 원칙).

이 layer는 [[collector]]의 수집을 보강하며 [[deterministic-selection-vs-llm]] 원칙과
[[publish-safety-contract]]를 따릅니다.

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
- [extract-source-facts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/test/unit/evidence/extract-source-facts.test.js)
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
*마지막 갱신: 2026-08-30*
