# reason code와 발행 실패 모드

생성이 던진 에러는 [generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js)에서 진단용 두 문자열로 분류된다. `failureStageFromError`는 에러의 `stage` 속성 또는 메시지 앞머리 `[...]` 패턴에서 단계를 뽑고(없으면 `generation`), `failureClassFromError`는 `failure_class`를 `provider_failure`(provider 미구현·API 실패), `adapter_failure`(`LlmJsonParseError`·JSON 아님·빈 응답), `domain_validation_failure`(domain 검증 실패) 중 하나로 매핑한다(해당 없으면 빈 문자열). 이 분류는 콘텐츠 사용 가능성을 판정하지 않고, 왜 막혔는지를 기록하는 순수 변환이다.

발행 가능 여부는 [public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js)의 `classifyLatestPublicState`가 결정한다. 상태를 `PUBLISH_READY`, `REVIEW_ONLY_PUBLIC_CREATED`, `DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC`, `DIAGNOSTICS_ONLY` 중 하나로 분류한다. diagnostics-only(발행차단)는 `latestDiagnosticsOnly`가 잡는데, `diagnostics_only`가 true이거나 publish/review-ready 플래그가 모두 false이면서 생성 status가 `NEEDS_FIX`, `QUALITY_NEEDS_FIX`, `UNDERFILLED_NEEDS_FIX`, `FAILED_REPAIR_REVIEWABLE`, `FAILED_RAW_ARTIFACT_VALIDATION` 중 하나일 때다. 즉 품질 게이트 미통과·repair 실패·raw artifact 검증 실패가 대표적인 발행차단 원인이다.

복구 동작(`reconcilePublicState`)은 사람이 보는 것을 안전하게 되돌린다. diagnostics-only인데 유효한 `public-retention.json`이 있으면 이전 발행본을 그대로 노출(`RETAIN_EXISTING_EDITOR_APPROVED_PUBLIC`)하고, 그렇지 않으면 `articles/data/newsletters.json`의 해당 날짜 항목을 제거해 홈/아카이브에서 숨긴다(`HIDE_EXISTING_PUBLIC_ARTIFACT_...`). retention이 있으나 무효이면 무시하고 숨기며(`INVALID_RETENTION_IGNORED`), `review_publication_ready`인데 public 구조가 깨졌으면 index 항목을 제거한다. 동시에 `syncArchivePublicationState`가 archive sidecar와 ledger를 정합화하되, 기존 항목이 기대 상태와 다르면 덮어쓰지 않고 conflict 에러를 던진다(fail-closed). 최종 status는 repo-visible `generation-status.json`과 `.tmp/`에 원자적으로 기록된다.

참고로 CLAUDE.md/메모리에 자주 언급되는 `inferReasonCode`류의 reason code는 이 두 파일이 아니라 PR body·blocked-context 쪽([generator-publish] 영역의 `pr-body-*`, `quality/claim-issue-category.js` 등)에서 다뤄진다. 여기 두 파일은 "어떤 클래스의 실패인가"와 "그 결과 public 상태를 어떻게 정리하는가"만 담당한다. 발행차단을 만났을 때는 분류된 `failure_class`/status를 보고 진짜 못 쓰는 기사인지, 파이프라인이 쓸 수 있는 기사를 막은 것인지부터 구분해야 한다.

관련: [[generator-publish]], [[publish-safety-contract]], [[review-pr-publish-flow]], [[generator-quality]], [[state-stores]].

---
**출처(repo 원본):** [src/generator/publish/generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js) · [src/generator/publish/public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js)  
*마지막 갱신: 2026-06-19*
