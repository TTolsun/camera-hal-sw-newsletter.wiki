# src/discovery layer

수집한 후보를 **보강하는** layer입니다. 수동 후보에 이미 붙어 있는 링크를 따라가 후보를 늘리고,
후보마다 근거를 붙이고 점수를 매깁니다.

여기서 LLM이 하는 일에는 분명한 한계가 있습니다. LLM은 뉴스레터 기사를 쓰지 않습니다.
**이미 수집된 링크 가운데 기사 가치가 있는 것을 고르기만** 합니다. 출처 연결(source binding)과
근거(evidence)는 결정론 코드(같은 입력이면 늘 같은 결과가 나오는, LLM이 끼지 않는 코드)가
책임집니다. ([[glossary]])

## 링크를 따라 후보 넓히기

[linked-evidence-candidate-expansion.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/linked-evidence-candidate-expansion.js)가
맡습니다. 수집 단계에서 보존해 둔 후보의 outgoing link를 분류·정규화하고, 중복과 이미 아는 URL을
뺍니다. 남은 링크 목록을 Gemini(`source_discovery` 단계)에게 보내 기사 가치가 있는 것만 고르게 합니다.

- LLM은 URL과 링크 문맥만 봅니다. 이 선택 호출은 추가 fetch를 하지 않습니다.
- 고른 링크는 `origin: 'gemini_linked_discovery'` 후보가 됩니다. 다른 후보와 똑같은 selection
  게이트(출처 연결, 출처 없는 main 금지)를 받습니다.
- 호출이 실패하거나 고른 것이 없어도 이 단계는 실패하지 않습니다.

[gemini-source-discovery-boundary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-source-discovery-boundary.js)가 이
단계의 진입점입니다. seed 근거 확장과 linked 파생 결과를 수동 후보와 병합하고 리포트를 씁니다.
이 단계가 새로 더하는 후보는 그 두 경로가 전부입니다.

예전에는 Gemini에게 새 출처 URL을 직접 묻는 proposal 단계가 있었습니다. 검색 도구 없이 수동 후보
목록을 보고 답하는 구조라, 13주 중 12주는 수동 후보에 이미 있는 것만 냈습니다. 그래서 단계 전체를
지웠습니다. proposal 산출물(`proposal_validation_report` 등)도 더는 만들지 않습니다. 과거 호에 커밋된
proposal 산출물은 그대로 둡니다. (#1256)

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

Gerrit 변경 주소(android-review 등)는 HTML을 읽지 않습니다. 변경 페이지는 PolyGerrit이 브라우저에서
그리는 화면이라 받아 온 HTML에 제목·날짜·본문이 없기 때문입니다. 대신 `resolveGerritChangeUrl`
([[shared-collect]]의 gerrit-camera-changes)이 REST 상세를 읽어 목록 수집기와 같은 모양의 후보를
만듭니다. 후보를 만들지 못한 seed는 pass로 숨지 않고 이유와 함께 실패로 남습니다.

### seed 후보의 근거 점수

seed 후보도 목록 수집 후보와 같은 정본으로 근거를 판정합니다. 파서 항목 그대로를
[수집기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)의 `rawItemEvidenceMetadata`에 넘기고, 이 함수는 `normalizeCandidate`와 같은
backfill·마크업 제거·길이 상한을 거쳐 `evidenceMetadata`를 부릅니다.

- 이유: reporter 자격 검사는 `evidence_score >= 6`을 요구합니다. 예전 seed는 점수 없이 자체 규칙(날짜+사실
  문장)으로 main 자격만 주장해서, 선정은 통과하고 reporter에서 강등되었습니다. 그러면 선정 그룹 누락
  검사로 생성 전체가 진단 전용이 됩니다(2026-10-26 Gerrit 4375770 실측, PR #1355).
- 파서 항목이 없는 seed 페이지는 `seed_page` 종류로 둡니다. 정본 추론은 등록부 감시 페이지를 보고
  `rolling_page`로 판정해 모든 seed를 출처 공백으로 만들기 때문입니다. `seed_page`는 날짜 항목과 같이
  날짜·컴포넌트·동작 변경을 모두 요구합니다.
- seed 근거가 약해서 생긴 출처 공백은 seed 자신의 자격 필드에만 겁니다. `source_quality` blocker로
  실으면 병합 때 같은 URL의 더 강한 수집 후보까지 강등됩니다.
- 수집기가 출처당 8건 상한(`source_cap`)으로 놓친 기사를 사람이 seed로 살리는 것이 이 경로의 쓰임입니다.

## 원문 조회와 발행 자격은 어떻게 다른가

[gemini-source-discovery-boundary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-source-discovery-boundary.js)의
`compareEvidenceTargets`는 최종 선정 자격을 먼저 비교하고 그다음
[검토 신호](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/reader-review.js)를 봅니다.
공식 릴리스의 테스트 실패 감지나 중단된 작업 재개 변경은 품질 등급이 낮더라도 조회 대상에 들어갈 수 있습니다.
최종 선정 자격이 있고 중복이 아니며, 출처 공백이 없고 본문 출처로 허용되어야 합니다.
조회 기회가 생겨도 품질 등급이나 발행 자격은 올라가지 않습니다.

## 근거 검증

[validate-candidate-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/validate-candidate-evidence.js)가 맡습니다.
`source_gap_risk`, `stale_claim_risk=high`, 근거 없는 claim 같은 것을 fail-closed로 판정합니다.
확실하지 않으면 통과시키지 않는다는 뜻입니다. 판정 결과는 `final_selection_blocked` 또는
`editor_review_required`로 표시합니다.

## 호출량 예산

[gemini-usage-budget.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/discovery/gemini-usage-budget.js)가 맡습니다.
[newsroom-budget.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/config/newsroom-budget.json)의 호출 수 한도와 전체 요청 횟수를 비교합니다.
단계별 집계에는 실패한 시도도 포함됩니다. [[newsroom-workflow]]의 비용 경고와는 다른 제한입니다.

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
[src/shared/evidence/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/evidence/)에 있습니다.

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
**출처(repo 원본):** [src/discovery/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/discovery/) · [src/shared/collect/reader-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/reader-review.js) · [src/shared/cli/collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js) · [config/newsroom-budget.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/config/newsroom-budget.json)  
*마지막 갱신: 2026-12-15*
