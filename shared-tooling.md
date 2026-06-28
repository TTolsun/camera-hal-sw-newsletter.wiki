# src/shared/tooling

`src/shared/tooling`은 `check-*`/`validate`/`test` entrypoint와 구조 검사 도구를 담는 하위 디렉터리다.

- 구조 가드: [check-circular-dependencies.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-circular-dependencies.js)(require 그래프로 순환 의존 검출), `check-layer-direction.js`·`check-domain-model-boundary.js`(layer 의존 방향·도메인 경계 강제), [check-text-encoding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-text-encoding.js)(UTF-8 no BOM 강제), `check-repo-hygiene.js`.
- 테스트·검증 entrypoint: [cli/run-node-tests.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/run-node-tests.js)(단위 테스트 러너), `cli/validate-config.js`·`cli/sync-policy-docs.js` 등 `cli/` 하위와 `validate/` 하위의 config validator.
- 공유 그래프 유틸 `require-graph.js`·`tracked-files.js`가 여러 check를 뒷받침한다.
- 상위 layer 개요는 [[shared]], 안전 게이트 흐름은 [[publish-safety-contract]] 참고.

## 구성 파일

- [check-circular-dependencies.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-circular-dependencies.js)
- [check-domain-model-boundary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-domain-model-boundary.js)
- [check-layer-direction.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-layer-direction.js)
- [check-repo-hygiene.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-repo-hygiene.js)
- [check-text-encoding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-text-encoding.js)
- [build-hal-signal-quality-scorecard.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/build-hal-signal-quality-scorecard.js)
- [check-artifact-retention.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/check-artifact-retention.js)
- [doctor-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/doctor-config.js)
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
- [artifact-retention-tracked-check.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/artifact-retention-tracked-check.js)
- [news-sources-config-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/news-sources-config-validator.js)
- [newsroom-budget-config-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/newsroom-budget-config-validator.js)
- [validate-source-quality-rollout-exit.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/validate-source-quality-rollout-exit.js)

---
**출처(repo 원본):** [src/shared/tooling/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/)  
*마지막 갱신: 2026-06-28*
