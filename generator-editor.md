# src/generator/editor

[[generator-reporter]]가 만든 LLM editor 초안의 **출력 계약(output contract)·결정론 수선·weekly 병합·section 조립**을 담는 layer다. 이 디렉터리에는 editor 초안을 생성하는 LLM 호출 entry point 자체는 없고, 초안이 만들어진 뒤를 검증·수선하는 코드가 모인다. CLAUDE.md의 "editor stage" 서술과 달리 LLM 클라이언트 호출은 reporter/orchestrator 쪽에 있고, 여기서는 그 결과물을 받아 처리한다.

핵심 파일은 다음과 같다.
- [editor-output-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-output-contract.js) — editor 출력 검증의 본체. `validateEditorOutputContract`가 briefing 3개·section 개수([[config-driven-policy]]의 `articlePolicy` 범위)·public_article·article_sections·HAL Signal Capsule·field hygiene·claim binding·article policy(primary bucket 최소·금지 bucket)·blocked context·선택 그룹 coverage를 순서대로 강제한다(public_article 검증이 article_sections보다 먼저). `repairEditorOutputContract`는 `EditorSemanticValidationError`가 나면 field별로 결정론 수선(`deterministicallyRepairEditorSchema`, `deterministicallyBackfillFactClaims`)을 먼저 시도하고, 안 되면 LLM `repairFn`으로 넘기되 article-preserving patch 계약([[generator-repair]]의 `checkRepairPatchContract`)으로 identity/source 변경을 차단한다. `reconcileFactClaimEvidence`는 strict 오라클(claim binding 검증)이 확인할 때만 누락·미해결 evidence_id를 후보 자신의 allowed evidence로 다시 묶고, 실패 시 fail-closed로 둔다.
- [editor-section-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-section-builders.js) — `strictArticleSections`·`buildArticleSectionsFromSectionFields`·`completeStoryPublicArticle` 등 canonical `article_sections.*`와 story public article을 기존 필드에서 결정론으로 조립한다. 새 사실을 만들지 않고 출처 범위 안에서만 채운다.
- [weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js) — weekly 중복 기사 병합용 LLM 계약(#489). `buildWeeklyMergeResolver`가 `callLlmJson`을 묶어 append | merge | reject 결정을 반환하며, merge 시 source evidence를 보존한다. [[weekly-newsletter-model]] 참조.
- [editor-contract-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-contract-helpers.js) — `EditorSemanticValidationError`, `semanticError`, 후보 인덱싱(`buildCandidateIndex`/`candidateForSection`), `sectionPolicyMetadata` 등 공유 helper.

editor가 LLM 변동성·schema 호환성에 민감하다는 점은 코드에서 드러난다. 출력 검증이 다수의 hard blocker를 fail-closed로 두고, deterministic 수선이 막히면 곧장 LLM 재수선에 의존하며, 그 재수선조차 patch 계약으로 제약된다. editor schema가 특정 모델만 수용하는 호환성 문제는 [[reason-codes-and-failure-modes]]와 [[quality-gate-llm-handoff]]에 정리돼 있다. 결정·발행 흐름의 전체 맥락은 [[pipeline]]·[[deterministic-selection-vs-llm]]·[[publish-safety-contract]]를 본다.

## 구성 파일

- [editor-contract-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-contract-helpers.js)
- [editor-output-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-output-contract.js)
- [editor-section-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-section-builders.js)
- [weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)

---
**출처(repo 원본):** [src/generator/editor/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/)  
*마지막 갱신: 2026-06-28*
