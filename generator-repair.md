# src/generator/repair

repair layer는 LLM "repair" 단계가 만든 결과를 **기사 정체성(article identity)을 보존하는 텍스트 편집으로만** 제한하는 계약을 담당한다. 디렉터리에는 [src/generator/repair/repair-patch-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/repair-patch-contract.js) 단 한 파일만 있으며(#482), IO·LLM 호출·공유 상태 없는 순수 transform이다.

핵심 동작은 두 가지다.

- `checkRepairPatchContract(baseEditor, repairedEditor)`: 마지막으로 유효했던 editor와 repair된 editor를 비교해 위반을 모두 보고한다. section 개수 변경, section 추가/삭제(stable key 기준), section 순서 변경, 그리고 보호 필드(`source_candidate_hash`, source binding의 title+url, `coverage_type`, `published_date`, `candidate_id`) 변경을 잡아낸다. headline·category·body·verified_facts 같은 reader-facing prose는 의도적으로 보호 대상이 아니다(패치 가능 텍스트).
- `applyRepairPatches(baseEditor, patches)`: field 단위 `replace` 패치를 적용하되, 패치 경로의 최상위가 `article_sections` 또는 `public_article`(`PATCHABLE_SECTION_ROOTS`)일 때만 허용한다. 패치를 모두 먼저 검증하고, 하나라도 불법이면 base를 그대로 반환한다(mutate 전에 fail) — 따라서 계약 위반이 출력을 오염시킬 수 없다.

이 모듈은 과거 orchestrator가 repair 모델의 전체 editor-JSON 재작성을 받아들이고 identity drift를 사후 **탐지**만 하던 방식(화재 보고서)을 사전 차단하는 **방화벽**(firewall)으로 바꾼 것이다. 위반은 `repair_patch_contract_violation` reason code로 표면화된다([[reason-codes-and-failure-modes]] 참고).

이 layer는 [[generator-editor]] 산출물을 입력으로 받고 source binding을 보호한다는 점에서 [[publish-safety-contract]], [[deterministic-selection-vs-llm]]의 결정론적 방어선과 같은 계열이다. CLAUDE.md는 repair를 layer로만 짧게 언급하는데, 실제 코드 기준으로 repair layer의 구현 책임은 이 patch-contract 한 모듈에 한정된다.

---
**출처(repo 원본):** [src/generator/repair/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/) · [src/generator/repair/repair-patch-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/repair-patch-contract.js)  
*마지막 갱신: 2026-06-19*
