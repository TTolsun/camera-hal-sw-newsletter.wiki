# src/shared/tooling

`src/shared/tooling`은 **저장소를 검사하는 도구**를 모아둔 곳입니다. `check-*`/`validate`/`test`로 시작하는
명령의 진입점과, 코드 구조를 지키는 검사기가 여기 있습니다.

기사를 만드는 코드가 아니라, 기사를 만드는 코드가 망가지지 않았는지 보는 코드입니다.

## 구조 가드

코드가 정해진 모양을 벗어나면 막습니다.

- [check-circular-dependencies.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-circular-dependencies.js) — require 그래프를
  따라가 순환 의존을 찾아냅니다. 순환 의존이란 A가 B를 부르고 B가 다시 A를 부르는 상태입니다.
- `check-layer-direction.js`·`check-domain-model-boundary.js` — layer 의존 방향과 도메인 경계를 강제합니다.
- [check-text-encoding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-text-encoding.js) — 모든 텍스트 파일이 UTF-8 no BOM인지
  강제합니다.
- `check-repo-hygiene.js` — 저장소 위생 검사입니다.

## 테스트·검증 진입점

- [cli/run-node-tests.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/run-node-tests.js) — 단위 테스트 러너입니다.
- `cli/validate-config.js`·`cli/sync-policy-docs.js` 등이 `cli/` 하위에 있습니다.
- config validator는 `validate/` 하위에 있습니다.

## 공유 유틸

`require-graph.js`·`tracked-files.js`가 여러 check를 뒷받침합니다.

상위 layer 개요는 [[shared]], 안전 게이트 흐름은 [[publish-safety-contract]]를 보세요.

## 구성 파일

- [check-circular-dependencies.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-circular-dependencies.js)
- [check-domain-model-boundary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-domain-model-boundary.js)
- [check-layer-direction.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-layer-direction.js)
- [check-repo-hygiene.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-repo-hygiene.js)
- [check-text-encoding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-text-encoding.js)
- [build-hal-signal-quality-scorecard.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/build-hal-signal-quality-scorecard.js)
- [check-artifact-path-convention.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/check-artifact-path-convention.js)
- [check-artifact-retention.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/check-artifact-retention.js)
- [check-editor-schema-acceptance.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/check-editor-schema-acceptance.js)
- [doctor-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/doctor-config.js)
- [migrate-bucket-names.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/migrate-bucket-names.js)
- [report-cleanup-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/report-cleanup-candidates.js)
- [run-node-tests.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/run-node-tests.js)
- [sync-policy-docs.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/sync-policy-docs.js)
- [test-artifact-manifest.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/test-artifact-manifest.js)
- [test-selection-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/test-selection-diagnostics.js)
- [validate-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/validate-config.js)
- [validate-newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/validate-newsletter-policy.js)
- [validate-newsroom-budget.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/validate-newsroom-budget.js)
- [write-newsroom-workflow-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/write-newsroom-workflow-summary.js)
- [require-graph.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/require-graph.js)
- [tracked-files.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/tracked-files.js)
- [artifact-path-convention-check.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/artifact-path-convention-check.js)
- [artifact-retention-tracked-check.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/artifact-retention-tracked-check.js)
- [news-sources-config-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/news-sources-config-validator.js)
- [newsroom-budget-config-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/newsroom-budget-config-validator.js)
- [validate-source-quality-rollout-exit.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/validate-source-quality-rollout-exit.js)

---
**출처(repo 원본):** [src/shared/tooling/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/tooling/)  
*마지막 갱신: 2026-08-29*
