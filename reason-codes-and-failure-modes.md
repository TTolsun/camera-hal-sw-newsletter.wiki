# reason code와 발행 실패 모드

주간 페이지가 이미 보이는데도 이번 실행이 실패할 수 있습니다.
먼저 `generation-status.json`에서 이번 실행이 파일을 썼는지 확인하세요.
이전 주간호가 남아 있다는 사실만으로는 새 원고가 관문을 통과했는지 알 수 없습니다.

## 실패한 단계 찾기

생성 중에 던져진 에러는
[generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js)가
진단용 문자열 두 개로 분류합니다.

**`failureStageFromError`** — 어느 단계에서 났는지 뽑습니다.
에러에 `stage`가 있으면 그 값을 쓰고, 없으면 `generation`으로 기록합니다.
에러 메시지 앞의 대괄호에서 단계를 추측하던 방식은 제거했습니다(#981).

**`failureClassFromError`** — 어떤 부류인지 정합니다. 셋 중 하나입니다.

- `provider_failure` — provider 미구현이나 API 실패.
- `adapter_failure` — `LlmJsonParseError`, JSON이 아님, 빈 응답.
- `domain_validation_failure` — domain 검증 실패.

해당 없으면 빈 문자열입니다.

여기까지가 전부입니다.
**기사를 쓸 수 있는지 없는지는 여기서 정하지 않습니다.**
왜 막혔는지 기록하는 순수 변환일 뿐입니다.

이 구분이 왜 중요한지는 마지막에 다시 나옵니다.

## 정하는 건 따로 있습니다

발행 가능 여부는
[public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js)의
`classifyLatestPublicState`가 정합니다.

역할이 둘로 나뉩니다.

- 분류 규칙 자체는 순수 모듈
  [publication-state-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publication-state-schema.js)의
  `classifyPublicState`가 정의합니다.
- reconcile 쪽은 디스크 구조와 retention 해석을 더해서 그것을 호출합니다.

상태는 넷 중 하나입니다.

- `PUBLISH_READY`
- `REVIEW_ONLY_PUBLIC_CREATED`
- `DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC`
- `DIAGNOSTICS_ONLY`

## 무엇이 발행을 막나

diagnostics-only(발행 차단)는 `latestDiagnosticsOnly`가 잡아냅니다. 다음 중 하나면 해당합니다.

- `diagnostics_only`가 true다.
- 또는 publish/review-ready 플래그가 **모두 false**이면서, 생성 status가 다음 중 하나다:
  `NEEDS_FIX`, `QUALITY_NEEDS_FIX`, `UNDERFILLED_NEEDS_FIX`, `FAILED_REPAIR_REVIEWABLE`,
  `FAILED_RAW_ARTIFACT_VALIDATION`.

즉 **품질 관문 미통과, repair 실패, raw artifact 검증 실패**가 대표적인 발행 차단 원인입니다.

## 주간 출력이 실패하면 발행을 막습니다

[발행 판정 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)는
`weekly_output_status`로 이번 실행의 쓰기 결과를 구분합니다.

- `not_attempted`이면 편집 검토 경로여서 공개 파일을 쓰지 않았습니다.
- `failed`이면 주간 파일 쓰기를 시도했으나 결과 파일 목록을 얻지 못했습니다.
  `weekly_output_failure_reason`을 확인하세요. 검증과 발행 준비가 모두 실패하고 편집자 검토가 필요합니다.
- `written`은 결과 파일이 있다는 뜻입니다. 부가 보고서 작성은 실패할 수 있고, 남은 검증도 통과해야 합니다.

후보 이월 상태가 `missing_expected`, `invalid`, `overflow`라면 편집자 검토를 요청합니다.
이 신호 자체로 발행을 차단하지는 않습니다.

## 이전 발행본이 보이는 이유

주간 실행에서는 공개 파일을 쓰기 직전에 [복구용 사본](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/weekly-publication-transaction.js)을 남깁니다.
실패 시 먼저 실행 소유권과 저장소 버전을 대조합니다. 다른 실행의 작업이나 이미 완료한 발행을 되돌리지 않습니다.
복구 가능한 실행이면 해당 주의 파일과 인덱스 항목을 쓰기 전 상태로 돌립니다.

[공개 상태 재조정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js)은 이번 실행이 주간 파일을 쓰지 않았으면
진단 전용으로 분류합니다. 같은 날짜의 `public-retention.json`으로 주간 발행을 허가할 수 없습니다.

과거 일간호에서는 유효한 보존 승인과 정상 공개 구조를 함께 확인해 이전 발행본을 유지할 수 있습니다.
일자별 인덱스 제거와 보관 기록 동기화도 이 경로의 동작입니다. 이 규칙을 주간호에 그대로 적용하면
이미 발행된 주간 페이지의 노출 상태를 잘못 해석하게 됩니다.

개별 기사의 강등 사유는 [[shared-common]]의 `article-groups.js`, 주장 검증 사유는
[claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)에서 확인합니다.

## 진단 순서

먼저 이번 실행의 출력 상태를 보고, 다음으로 실패 단계와 분류를 읽습니다.
마지막으로 해당 시도의 원고와 근거, 검증 결과를 대조합니다. 같은 실패 코드라도
기사에 근거가 빠졌을 때와 검사기가 올바른 근거를 인식하지 못했을 때의 대응이 다릅니다.

관련: [[generator-publish]], [[publish-safety-contract]], [[review-pr-publish-flow]], [[generator-quality]], [[state-stores]].

---
**출처(repo 원본):** [src/generator/publish/generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js) · [src/generator/publish/publication-state-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publication-state-schema.js) · [src/generator/publish/public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js) · [src/generator/publish/weekly-publication-transaction.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/weekly-publication-transaction.js) · [src/generator/quality/claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)  
*마지막 갱신: 2026-12-15*
