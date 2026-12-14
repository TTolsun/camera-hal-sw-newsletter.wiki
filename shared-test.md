# src/shared/test

`src/shared/test`는 shared layer를 검사하는 테스트와, 테스트끼리 함께 쓰는 재료를 모아둔 곳입니다.

검사 대상은 [[shared]] layer와 그 하위 디렉터리입니다.
전체 파이프라인 맥락은 [[pipeline]]을 보세요.

## 테스트가 네 종류로 나뉘는 이유

폴더마다 확인하는 대상이 다릅니다.

- **`unit/` — 모듈별 단위 테스트.** 모듈 하나씩 떼어서 봅니다.
  cli·collect·common·config·evidence·llm·llm-response·validate 등으로 나뉩니다.
  대상 주 계산(`common/coverage-week`), 지난주 후보 이어받기(`collect/carry-forward`),
  대상 주 밖 후보 분리(`collect/not-yet-eligible-partition`), 목록에 날짜가 함께 있는 기사 소스
  수집(`collect/dated-article-*`, `collect/bounded-fetch-client`)도 이 갈래입니다.
- **`contract/` — 계약 테스트.** 산출물([[glossary]])이 약속한 모양을 지키는지 봅니다.
  selection·quality·editor·validator가 대상입니다.
- **`workflow/` — 워크플로 테스트.** 운영에서 도는 흐름을 봅니다.
  stage1~3(source-collect/discovery/newsroom)·orchestrator·pr-body·archive가 대상입니다.
- **`hygiene/` — 저장소 위생 게이트.** 저장소 자체가 지켜야 할 규칙을 봅니다.
  circular-dependency·layer-direction·text-encoding·policy-docs 같은 것들입니다.

## 공용 자원

- `helpers/` — 테스트 헬퍼입니다. fixture-loader와 `*-builders` 등이 있습니다.
- `fixtures/` — 검수된 통과 사례와 실패 사례, 원문 파싱 표본, 워크플로 입력 예시를 구분해 둡니다.
  [신뢰 규칙](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)에 따라 `good/`에는 사람이 검수한 비생성 PASS 사례만 둡니다.
  생성물에서 가져온 회귀 사례는 최소 입력으로 줄여 실패 또는 회귀 검증에 한정합니다.
  `fixture-ledger.json`이 함께 있습니다.

## 구성 파일

- [newsletters-04-translation-pr-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/newsletters-04-translation-pr-workflow.test.js)

- [candidate-decision-model.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/candidate-decision-model.test.js)
- [editor-article-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/editor-article-policy.test.js)
- [editor-prompt-guardrails.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/editor-prompt-guardrails.test.js)
- [quality-article-bucket-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/quality-article-bucket-policy.test.js)
- [quality-fixture-regression.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/quality-fixture-regression.test.js)
- [quality-hard-fail-conditions.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/quality-hard-fail-conditions.test.js)
- [quality-report-shape.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/quality-report-shape.test.js)
- [quality-source-and-overclaim.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/quality-source-and-overclaim.test.js)
- [section-scope-fallback-priority.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/section-scope-fallback-priority.test.js)
- [selection-eligible-candidate-urls.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-eligible-candidate-urls.test.js)
- [selection-evidence-unchecked-main-gate.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-evidence-unchecked-main-gate.test.js)
- [selection-fixture-regression.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-fixture-regression.test.js)
- [selection-linked-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-linked-evidence.test.js)
- [selection-prefilter-and-dedup.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-prefilter-and-dedup.test.js)
- [selection-publish-ready-composition.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-publish-ready-composition.test.js)
- [selection-republication-cooldown.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-republication-cooldown.test.js)
- [selection-source-policy-main-slots.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-source-policy-main-slots.test.js)
- [selection-window-and-fallback.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-window-and-fallback.test.js)
- [validation-targets.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/validation-targets.test.js)
- [validator-strictness.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/validator-strictness.test.js)
- [css-blocks.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/css-blocks.js)
- [editor-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/editor-builders.js)
- [fixture-loader.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/fixture-loader.js)
- [fs.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/fs.js)
- [newsroom-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/newsroom-builders.js)
- [quality-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/quality-builders.js)
- [quality-fixtures.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/quality-fixtures.js)
- [selection-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/selection-builders.js)
- [site-nav.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/site-nav.js)
- [workflow-fixtures.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/workflow-fixtures.js)
- [workflow-process.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/workflow-process.js)
- [workflow-yaml.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/workflow-yaml.js)
- [circular-dependency.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/hygiene/circular-dependency.test.js)
- [cleanup-regressions.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/hygiene/cleanup-regressions.test.js)
- [layer-direction.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/hygiene/layer-direction.test.js)
- [policy-docs.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/hygiene/policy-docs.test.js)
- [repo-hygiene.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/hygiene/repo-hygiene.test.js)
- [text-encoding.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/hygiene/text-encoding.test.js)
- [collect-date-authority.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/cli/collect-date-authority.test.js)
- [collect-dated-article-wiring.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/cli/collect-dated-article-wiring.test.js)
- [collection-stage-counts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/cli/collection-stage-counts.test.js)
- [editor-schema-acceptance.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/cli/editor-schema-acceptance.test.js)
- [report-cleanup-candidates-unparseable.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/cli/report-cleanup-candidates-unparseable.test.js)
- [write-newsroom-workflow-summary.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/cli/write-newsroom-workflow-summary.test.js)
- [ai-coding-releases.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/ai-coding-releases.test.js)
- [aosp-camera-scope.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/aosp-camera-scope.test.js)
- [aosp-release-camera-changes.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/aosp-release-camera-changes.test.js)
- [aosp-site-update-dates.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/aosp-site-update-dates.test.js)
- [article-image-collection.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/article-image-collection.test.js)
- [bounded-fetch-client.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/bounded-fetch-client.test.js)
- [camera-its-release-note-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/camera-its-release-note-evidence.test.js)
- [candidate-cap.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/candidate-cap.test.js)
- [candidate-triage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/candidate-triage.test.js)
- [carry-forward.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/carry-forward.test.js)
- [collection-intent.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/collection-intent.test.js)
- [collector-relevance.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/collector-relevance.test.js)
- [dated-article-cards.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/dated-article-cards.test.js)
- [dated-article-index-resolver.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/dated-article-index-resolver.test.js)
- [dated-article-page.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/dated-article-page.test.js)
- [devsite-feature-page-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/devsite-feature-page-evidence.test.js)
- [evidence-revert-behavior-change.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/evidence-revert-behavior-change.test.js)
- [evidence-source-key.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/evidence-source-key.test.js)
- [evidence-vendor-isp-component.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/evidence-vendor-isp-component.test.js)
- [followed-source-item-resolvers.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/followed-source-item-resolvers.test.js)
- [gemini-source-discovery.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/gemini-source-discovery.test.js)
- [gerrit-camera-changes.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/gerrit-camera-changes.test.js)
- [libcamera-release-announcements.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/libcamera-release-announcements.test.js)
- [lore-bot-report.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/lore-bot-report.test.js)
- [lore-collection-window.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/lore-collection-window.test.js)
- [lore-series-collapse.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/lore-series-collapse.test.js)
- [lore-thread-inreplyto.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/lore-thread-inreplyto.test.js)
- [mediatek-security-bulletin.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/mediatek-security-bulletin.test.js)
- [not-yet-eligible-partition.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/not-yet-eligible-partition.test.js)
- [outgoing-link-preservation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/outgoing-link-preservation.test.js)
- [patchwork-libcamera-patches.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/patchwork-libcamera-patches.test.js)
- [patchwork-seriesid-normalization.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/patchwork-seriesid-normalization.test.js)
- [qualcomm-security-bulletin.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/qualcomm-security-bulletin.test.js)
- [raspberrypi-libcamera-releases.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/raspberrypi-libcamera-releases.test.js)
- [release-row-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/release-row-evidence.test.js)
- [release-row-heading-scope.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/release-row-heading-scope.test.js)
- [roundup-child-topic-extractor.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/roundup-child-topic-extractor.test.js)
- [security-bulletin-cve.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/security-bulletin-cve.test.js)
- [series-reroll-collapse.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/series-reroll-collapse.test.js)
- [source-item-parsers.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/source-item-parsers.test.js)
- [source-monitor.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/source-monitor.test.js)
- [source-quality-classifier.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/source-quality-classifier.test.js)
- [summary-truncation-flag.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/summary-truncation-flag.test.js)
- [candidate-markup-and-entity-normalization.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/candidate-markup-and-entity-normalization.test.js)
- [article-groups.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/article-groups.test.js)
- [coverage-authority-accounting.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/coverage-authority-accounting.test.js)
- [coverage-week.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/coverage-week.test.js)
- [candidate-artifacts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/candidate-artifacts.test.js)
- [date-signals.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/date-signals.test.js)
- [editorial-plan-routing.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/editorial-plan-routing.test.js)
- [gemini-client.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/gemini-client.test.js)
- [llm-client.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/llm-client.test.js)
- [lore-series-grouping.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/lore-series-grouping.test.js)
- [newsletter-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/newsletter-policy.test.js)
- [publish-mode-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/publish-mode-policy.test.js)
- [runtime-config.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/runtime-config.test.js)
- [source-identity.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/source-identity.test.js)
- [text.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/text.test.js)
- [value-coercion.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/value-coercion.test.js)
- [catch-up-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/config/catch-up-policy.test.js)
- [selection-scoring-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/config/selection-scoring-policy.test.js)
- [source-monitor-registry.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/config/source-monitor-registry.test.js)
- [validate-config.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/config/validate-config.test.js)
- [event-bundle-builder.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/evidence/event-bundle-builder.test.js)
- [linked-evidence-diagnostics.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/evidence/linked-evidence-diagnostics.test.js)
- [domain-boundary-guard.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/llm-response/domain-boundary-guard.test.js)
- [newsletter-response-adapters.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/llm-response/newsletter-response-adapters.test.js)
- [diagnostics-canonical-keys.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/llm/diagnostics-canonical-keys.test.js)
- [gemini-38-pricing.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/llm/gemini-38-pricing.test.js) — Gemini 3.8 Standard 요금이 공식 UTC 경계에서 바뀌는지, thinking·캐시 입력이 이중 과금 없이 들어가는지, 목록에 없는 3.8 변형은 요금을 상속하지 않고 미산정으로 남는지를 검증합니다.
- [llm-errors.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/llm/llm-errors.test.js)
- [stage-catalog.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/llm/stage-catalog.test.js)
- [seed-url-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/seed-url-evidence.test.js)
- [migrate-bucket-names.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/tooling/migrate-bucket-names.test.js)
- [newsroom-budget-config-validator.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/validate/newsroom-budget-config-validator.test.js)
- [source-quality-rollout-exit.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/validate/source-quality-rollout-exit.test.js)
- [archive-page.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/archive-page.test.js)
- [ensure-public-artifacts-cli.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/ensure-public-artifacts-cli.test.js)
- [generation-status.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/generation-status.test.js)
- [homepage-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-archive.test.js)
- [homepage-reader-brief.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-reader-brief.test.js) — 홈 카드가 같은 기사의 제목·이미지·분류만 쓰고, 잘못된 projection은 예전 표시로 돌아가는지 확인합니다.
- [homepage-reader-brief-integration.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/homepage-reader-brief-integration.test.js) — 실제 reader brief 생산 경로와 홈 소비 경로를 이어서 확인합니다.
- [learning-page.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/learning-page.test.js)
- [newsletter-policy-and-generation-status.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/newsletter-policy-and-generation-status.test.js)
- [node-runtime-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/node-runtime-workflow.test.js)
- [orchestrator-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/orchestrator-workflow.test.js)
- [pr-body-rendering.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/pr-body-rendering.test.js)
- [pr-body-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/pr-body-validation.test.js)
- [publish-status-resolver.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/publish-status-resolver.test.js)
- [reviewable-artifact-resolver.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/reviewable-artifact-resolver.test.js)
- [selection-report-artifact.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/selection-report-artifact.test.js)
- [site-02-deploy-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/site-02-deploy-workflow.test.js)
- [stage1-source-collect-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/stage1-source-collect-workflow.test.js)
- [stage2-source-discovery-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/stage2-source-discovery-workflow.test.js)
- [stage3-final-newsroom-workflow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/stage3-final-newsroom-workflow.test.js)
- [workflow-run-summary-step.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/workflow/workflow-run-summary-step.test.js)

- [android-developer-articles.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/android-developer-articles.test.js) — Android Developers 기사 수집이 공식 본문으로만 승격하고, 날짜·주소 불일치와 fetch 실패에서 실패로 닫히는지 검증합니다.
- [candidate-keyword-scoring.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/candidate-keyword-scoring.test.js) — 후보 키워드 점수가 단어 일부 일치로 오르지 않고, 기술 약어·복합어·API 이름은 계속 잡히는지 검증합니다(#1258).
- [androidx-gerrit-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/helpers/androidx-gerrit-builders.js) — AndroidX Gerrit REST 응답 모양을 최소 필드로 흉내 내는 테스트 도우미입니다. 생성 산출물을 복사한 fixture가 아니고, 테스트가 네트워크를 부르지 않게 합니다.
- [compatibility-releases.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/compatibility-releases.test.js) — 공식 발표의 원문과 호환성 테스트 태그·모듈을 확인합니다.
- [dated-platform-updates.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/dated-platform-updates.test.js) — 월별 공지 날짜와 정식 빌드의 버전 경계를 검증합니다.
- [reader-review.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/collect/reader-review.test.js) — 버전별 검토, 후보 수 제한, 누락 사유 추적을 검증합니다.

---
**출처(repo 원본):** [src/shared/test/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/test/) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)  
*마지막 갱신: 2026-12-15*
