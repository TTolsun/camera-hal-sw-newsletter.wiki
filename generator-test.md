# src/generator/test

`src/generator/test`는 generator layer를 검사하는 테스트를 모아둔 곳입니다.

generator layer는 기사감을 고르고(선택), 글을 쓰고(작성·편집), 쓸 만한지 보고(품질),
지적받은 곳을 고치고(복구), 페이지로 만들어(렌더), 내보내는(발행) 일을 합니다.
전체 파이프라인 맥락은 [[pipeline]]을 보세요.

## 테스트가 다섯 종류로 나뉘는 이유

폴더마다 확인하는 대상이 다릅니다.

- **`contract/` — 산출물 계약 테스트.** 만들어진 산출물([[glossary]])이 약속한 모양을 지키는지 봅니다.
  article-section·editor-claim-binding·public-newsletter-validator·selection-bucket·quality-claim-binding
  등이 있습니다. 주간호에 이미 실린 대상 주와 이번 실행이 계산한 대상 주가 다르면 페이지 파일을
  쓰기 전에 막는 coverage-upsert 계약, 수집 단계가 읽어낸 날짜 근거 URL이 선정·캡슐·reporter
  정규화까지 살아남는지 보는 date-evidence-url-provenance도 여기 있습니다.
- **`newsroom/` — 뉴스룸 orchestrator 단계 테스트.** orchestrator는 여러 단계를 순서대로 실행하는
  코드인데, 그 단계 하나하나를 봅니다.
  orchestrator-*·editorial-plan-stage·publish-decision·public-state-reconciliation 등이 있습니다.
- **`unit/` — 모듈별 단위 테스트.** 모듈 하나씩 떼어서 봅니다.
  `generate/`, `publish/`, `render/` 같은 하위 폴더와 `unit/` 바로 아래의 시험 파일을 함께 확인합니다.
  `publish/`에는 대상 주와 carry-forward 판정이 PR 본문 상태 절과 artifact manifest 요약까지
  사람이 읽는 값으로 도달하는지 보는 검사가 있습니다.
- **`workflow/` — 운영 워크플로 테스트.** 실제 운영에서 도는 흐름을 봅니다.
  targeted-retry·source-effectiveness·newsletter-image-audit 등이 있습니다.
- **`hygiene/` — 위생 테스트.** pr-template 위생을 봅니다.

## 검사 대상 코드

- 발행 orchestrator — [[generator-publish]]
- 결정론적 선택(LLM이 끼지 않고 코드가 정하는 부분) — [[generator-select]]
- 작성·편집 — [[generator-reporter]], [[generator-editor]]
- 품질·복구·렌더·검증 — [[generator-quality]], [[generator-repair]], [[generator-render]], [[generator-validate]]

## 구성 파일

- [translation-facts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/translation-facts.test.js) — 번역 중 원문의 사실과 적용 범위가 유지되는지 확인합니다.
- [editorial-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/editorial-evidence.test.js) — 기사별 검토 자료와 출처별 수집 내역을 확인합니다.
- [event-research.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/event-research.test.js) — 원문을 우선 읽고 적절한 범위에서만 후속 근거를 수집하는지 확인합니다.
- [issue-events.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/issue-events.test.js) — 관련 사건을 묶고 편성 순서를 정하는 규칙을 확인합니다.
- [reader-guides.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/reader-guides.test.js) — 한영 비교 표와 체크리스트의 행과 항목이 유지되는지 확인합니다.
- [reader-review.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/reader-review.test.js) — 관심 항목이 근거 규칙을 우회하지 못하는지, 버전 표기가 유지되는지 확인합니다.
- [device-workarounds.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/device-workarounds.test.js) — 주간 기기 우회 표의 공개 조건을 확인합니다.
- [weekly-replay.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/weekly-replay.test.js) — 과거 후보의 재선정 결과를 확인합니다.
- [weekly-shadow.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/weekly-shadow.test.js) — 두 편성의 비교와 생성·독자 검토의 경계를 확인합니다.

- [selection-camera-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/selection-camera-evidence.test.js) — ITS source event의 관련성 점수 전달과 libcamera 제어 패치의 원문 근거 기반 승급을 검증한다.

- [translation-pipeline.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/translation-pipeline.test.js)

- [english-locale.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/english-locale.test.js) — 번역 입력 제한, 영문 렌더 구조, 출처·이미지 보존과 언어 경로를 검증합니다.

- [article-image-fallback-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/article-image-fallback-contract.test.js)
- [article-lock-safety.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/article-lock-safety.test.js) — 의미 판정이 거부한 기사는 숫자 결과가 통과해도 잠그지 않고, 결정론 출처 차단이 있는 의미 PASS 기사는 수선 대상으로 남는지를 검증합니다.
- [published-article-urls.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/reporter/published-article-urls.test.js)
- [issue-title-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/issue-title-contract.test.js)
- [article-quality-confidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/article-quality-confidence.test.js)
- [article-section-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/article-section-contract.test.js)
- [article-structure-summary.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/article-structure-summary.test.js)
- [background-context-resync-wiring.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/background-context-resync-wiring.test.js)
- [coverage-reconciliation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/coverage-reconciliation.test.js)
- [coverage-reporter-sync.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/coverage-reporter-sync.test.js)
- [coverage-upsert-hard-fail.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/coverage-upsert-hard-fail.test.js)
- [date-evidence-url-provenance.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/date-evidence-url-provenance.test.js)
- [date-tokens-regression.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/date-tokens-regression.test.js)
- [domain-renderer-equivalence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/domain-renderer-equivalence.test.js)
- [editor-claim-binding.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/editor-claim-binding.test.js)
- [editor-group-declaration-scope.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/editor-group-declaration-scope.test.js)
- [editor-public-article-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/editor-public-article-contract.test.js)
- [editor-semantic-repair.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/editor-semantic-repair.test.js)
- [editor-story-v1-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/editor-story-v1-contract.test.js)
- [editorial-plan-classification.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/editorial-plan-classification.test.js)
- [fixture-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/fixture-policy.test.js)
- [headline-render-reconciliation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/headline-render-reconciliation.test.js)
- [historical-archive.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/historical-archive.test.js)
- [image-audit-publish-gate.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/image-audit-publish-gate.test.js)
- [llm-stage-routing-characterization.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/llm-stage-routing-characterization.test.js)
- [main-article-blocks.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/main-article-blocks.test.js)
- [newsletter-renderer.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/newsletter-renderer.test.js)
- [prompt-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/prompt-contract.test.js)
- [public-newsletter-validator.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/public-newsletter-validator.test.js)
- [publish-mode-group-coverage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/publish-mode-group-coverage.test.js)
- [publish-mode-selection.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/publish-mode-selection.test.js)
- [quality-claim-binding.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/quality-claim-binding.test.js)
- [quality-shared-url-binding.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/quality-shared-url-binding.test.js)
- [quality-thin-week-salvage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/quality-thin-week-salvage.test.js)
- [reference-articles-wiring.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/reference-articles-wiring.test.js)
- [rendered-issue-structure.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/rendered-issue-structure.test.js)
- [scoring-vendor-isp-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/scoring-vendor-isp-evidence.test.js)
- [selection-ai-supporting-cap.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/selection-ai-supporting-cap.test.js)
- [selection-bucket-classification.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/selection-bucket-classification.test.js)
- [selection-lore-patch-series.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/selection-lore-patch-series.test.js)
- [selection-playlist-main-exclusion.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/selection-playlist-main-exclusion.test.js)
- [stale-claims.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/stale-claims.test.js)
- [story-contract-v2-body-lint-repair-lane.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-body-lint-repair-lane.test.js)
- [story-contract-v2-demote-over-fabricate.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-demote-over-fabricate.test.js)
- [story-contract-v2-editor-acceptance.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-editor-acceptance.test.js)
- [story-contract-v2-index-version.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-index-version.test.js)
- [story-contract-v2-producer-flip.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-producer-flip.test.js) — T9 flip 불변식: 생산자 버전(STORY_CONTRACT_VERSION=2)과 마커 없는 입력의 기본 해석(DEFAULT_STORY_CONTRACT_VERSION=1)이 분리되어 과거 body_paragraphs 기사가 무음 drop되지 않음
- [story-contract-v2-public-article.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-public-article.test.js)
- [story-contract-v2-scanner-coverage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-scanner-coverage.test.js)
- [story-contract-v2-version-carry.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-v2-version-carry.test.js)
- [story-contract-version-family.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/story-contract-version-family.test.js)
- [article-interpretation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/article-interpretation.test.js) — 기사 유형별 작성 지침(적용 대상·변경 상태·미검증 범위 구분, 도구·제안 기사에 HAL 점검 강요 금지)이 생성·검수 프롬프트에 들어 있는지 확인합니다.
- [weekly-index-topic-tags.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/weekly-index-topic-tags.test.js)
- [weekly-page-structure.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/weekly-page-structure.test.js)
- [pr-template.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/hygiene/pr-template.test.js)
- [editorial-plan-stage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/editorial-plan-stage.test.js)
- [orchestrator-artifact-writers.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-artifact-writers.test.js)
- [orchestrator-editor-stage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-editor-stage.test.js)
- [orchestrator-editor-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-editor-validation.test.js)
- [orchestrator-finalize.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-finalize.test.js)
- [orchestrator-generation-status.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-generation-status.test.js)
- [orchestrator-image-warnings.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-image-warnings.test.js)
- [orchestrator-judge-helpers.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-judge-helpers.test.js)
- [orchestrator-llm-instrumentation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-llm-instrumentation.test.js)
- [orchestrator-public-article-judge.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-public-article-judge.test.js)
- [orchestrator-publish-decision.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-publish-decision.test.js)
- [orchestrator-quality-gate-runner.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-quality-gate-runner.test.js)
- [orchestrator-recovery-writers.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-recovery-writers.test.js)
- [orchestrator-repair-completion.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-repair-completion.test.js)
- [orchestrator-repair-failure-artifacts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-repair-failure-artifacts.test.js)
- [orchestrator-run-state.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-run-state.test.js)
- [orchestrator-selection-preflight.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-selection-preflight.test.js)
- [orchestrator-stage-prompts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-stage-prompts.test.js)
- [orchestrator-status-builders.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-status-builders.test.js)
- [orchestrator-terminal-contracts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-terminal-contracts.test.js)
- [orchestrator-terminal-failure.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-terminal-failure.test.js)
- [orchestrator-validate-runner.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-validate-runner.test.js)
- [post-generation-judge-cost-report.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/post-generation-judge-cost-report.test.js)
- [public-state-reconciliation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/public-state-reconciliation.test.js)
- [publication-state-schema.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/publication-state-schema.test.js)
- [reconciliation-status-coverage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/reconciliation-status-coverage.test.js)
- [candidate-diagnostics-backfill.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/candidate-diagnostics-backfill.test.js)
- [selection-candidate-projection.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/selection-candidate-projection.test.js)
- [source-followup-issues.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/source-followup-issues.test.js)
- [fact-check-postprocess.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/cli/fact-check-postprocess.test.js)
- [generation-failure-classification.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/cli/generation-failure-classification.test.js)
- [prune-catch-up-framing.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/cli/prune-catch-up-framing.test.js)
- [repair-patch-pipeline.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/cli/repair-patch-pipeline.test.js)
- [stamp-coverage-type.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/cli/stamp-coverage-type.test.js)
- [archive-commit-allowlist.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/archive-commit-allowlist.test.js)
- [article-exposure-history.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/article-exposure-history.test.js)
- [article-identity.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/article-identity.test.js)
- [editorial-decision-summary.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/editorial-decision-summary.test.js)
- [hal-impact-classifier.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/hal-impact-classifier.test.js)
- [hal-signal-quality.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/hal-signal-quality.test.js)
- [homepage-headline-image-url.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/homepage-headline-image-url.test.js)
- [homepage-headline.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/homepage-headline.test.js)
- [json.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/json.test.js)
- [markdown.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/markdown.test.js)
- [news-summary-cache.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/news-summary-cache.test.js)
- [public-article-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/public-article-contract.test.js)
- [public-body-markdown.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/public-body-markdown.test.js)
- [section-identity.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/section-identity.test.js)
- [status-format.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/status-format.test.js)
- [weekly-article-limits.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/weekly-article-limits.test.js)
- [weekly-commit-allowlist.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/weekly-commit-allowlist.test.js)
- [weekly-newsletter.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/common/weekly-newsletter.test.js)
- [newsletter-domain-model.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/domain/newsletter-domain-model.test.js)
- [article-capsules.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/article-capsules.test.js)
- [article-field-builder.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/article-field-builder.test.js)
- [catch-up-activation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/catch-up-activation.test.js)
- [catch-up-pool.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/catch-up-pool.test.js)
- [catch-up-strong-fill.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/catch-up-strong-fill.test.js)
- [deduction-repair-policy.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/deduction-repair-policy.test.js)
- [fact-check-repair.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/fact-check-repair.test.js)
- [mailing-list-patch-eligibility.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/mailing-list-patch-eligibility.test.js)
- [publish-mode.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/publish-mode.test.js)
- [reconciliation-demotion-diagnostics.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/reconciliation-demotion-diagnostics.test.js)
- [release-class-catch-up-after-reconciliation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/release-class-catch-up-after-reconciliation.test.js)
- [release-class-catch-up.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/release-class-catch-up.test.js)
- [release-page-dedup.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/release-page-dedup.test.js)
- [stage-status-tracker.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/stage-status-tracker.test.js)
- [weekly-duplicate-merge.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/weekly-duplicate-merge.test.js)
- [build-request-thinking.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/llm-response/build-request-thinking.test.js)
- [temperature-for-stage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/llm-response/temperature-for-stage.test.js)
- [intro-letter.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/llm/intro-letter.test.js)
- [weekly-merge.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/llm/weekly-merge.test.js)
- [assemble-site-url-parity.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/assemble-site-url-parity.test.js)
- [pr-body-catch-up-summary.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/pr-body-catch-up-summary.test.js)
- [pr-body-source-followup-issues.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/pr-body-source-followup-issues.test.js)
- [pr-body-status-section.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/pr-body-status-section.test.js)
- [report-cli-date.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/report-cli-date.test.js)
- [weekly-merge-source-preservation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/weekly-merge-source-preservation.test.js)
- [write-artifact-manifest-status-summary.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/publish/write-artifact-manifest-status-summary.test.js)
- [background-context-selection.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/reporter/background-context-selection.test.js)
- [source-fact-bundle.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/reporter/source-fact-bundle.test.js)
- [article-display.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/article-display.test.js) — 기사 표시 helper의 순서·중복 제목 anchor·태그·이미지가 기존 렌더와 같은지 확인합니다.
- [article-image-recovery.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/article-image-recovery.test.js)
- [article-image-resolver.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/article-image-resolver.test.js)
- [article-seo-metadata.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/article-seo-metadata.test.js)
- [catch-up-render.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/catch-up-render.test.js)
- [newsletter-navigation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/newsletter-navigation.test.js) — 주간호 읽기 순서(리드→의미→이미지→상세), "이번 주 핵심" 상자와 목차·기사 이동, 단일 기사 호의 상자 생략을 확인합니다.
- [publish-mode-render.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/publish-mode-render.test.js)
- [reader-brief.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/reader-brief.test.js) — reader brief projection의 형식과 locale·주소 검사를 확인합니다.
- [reference-articles-render.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/reference-articles-render.test.js)
- [reference-articles.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/reference-articles.test.js)
- [section-image-provenance.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/section-image-provenance.test.js)
- [seo-metadata.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/seo-metadata.test.js)
- [weekly-newsletter-output.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/weekly-newsletter-output.test.js)
- [weekly-newsletter-page.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/weekly-newsletter-page.test.js)
- [weekly-topic-tags.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/weekly-topic-tags.test.js)
- [body-markdown-block-patch.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/body-markdown-block-patch.test.js)
- [claim-source-binding.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/claim-source-binding.test.js)
- [drop-non-fact-verified-facts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/drop-non-fact-verified-facts.test.js)
- [editorial-story-quality.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/editorial-story-quality.test.js)
- [evidence-id-collision.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/evidence-id-collision.test.js)
- [reconcile-fact-claim-evidence.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/reconcile-fact-claim-evidence.test.js)
- [repair-patch-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/repair-patch-contract.test.js)
- [revert-uncovered-patched-verified-facts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/revert-uncovered-patched-verified-facts.test.js)
- [resolve-local-image.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/validate/resolve-local-image.test.js)
- [artifact-path-convention-check.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/artifact-path-convention-check.test.js)
- [artifact-retention-tracked-check.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/artifact-retention-tracked-check.test.js)
- [build-hal-signal-quality-report-cli.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/build-hal-signal-quality-report-cli.test.js)
- [build-source-followup-issues-cli.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/build-source-followup-issues-cli.test.js)
- [check-already-published-issue-cli.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/check-already-published-issue-cli.test.js) — `published-guard` CLI가 외부 패키지 없이 로드되고(npm ci 없이 도는 job), 발행된 호에서 exit 1, 미발행·`allow_republish`에서 exit 0인지 본다(PR #1170).
- [evidence-pack-summary.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/evidence-pack-summary.test.js)
- [hal-signal-quality-report.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/hal-signal-quality-report.test.js)
- [newsletter-image-audit.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/newsletter-image-audit.test.js)
- [source-effectiveness-report.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/source-effectiveness-report.test.js)
- [source-quality-diagnosis.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/source-quality-diagnosis.test.js)
- [targeted-retry.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/targeted-retry.test.js)
- [validate-public-newsletter-weekly-lane.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/validate-public-newsletter-weekly-lane.test.js)

- [article-source-reader.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/article-source-reader.test.js) — 원문 본문·diff 보존, 출처 연결, 수집 제한과 실패 처리를 검증합니다.

- [article-source-review.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/article-source-review.test.js) — 입력 격리와 판정 완전성·단조성을 검증합니다.
- [editorial-retry-feedback.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/editorial-retry-feedback.test.js) — 전체 편집 재시도가 거부된 공개 문장과 출처에 묶인 누락 항목을 받는지, 재작성 대상 밖의 잠긴 기사도 출처 근거를 유지하는지를 검증합니다.
- [gerrit-source-reader.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/gerrit-source-reader.test.js) — Gerrit patch가 revision에 묶여 근거로 전달되는지, 다른 patch를 후보에 붙이지 못하는지, 실패 시 HTML·요약으로 대체하지 않고 `unavailable`로 남는지를 검증합니다.
- [primary-reading-provenance.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/primary-reading-provenance.test.js) — 끝까지 읽은 같은 원문에 결속될 때만 표준 출처 표기를 붙이고, 읽지 못했거나 잘렸거나 맞지 않는 근거에는 붙이지 않는지를 검증합니다.
- [identifier-notation-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/generate/identifier-notation-validation.test.js) — 기사별 식별자 표기 손실 탐지와 원문 변형·일반 표현의 오탐 방지를 검증합니다.

- [newsletter-layout.browser.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/browser/newsletter-layout.browser.js) — 공개된 주간·과거 날짜 페이지에서 이미지가 원래 크기로 보이고 언어 메뉴에 닿을 수 있는지 브라우저로 확인합니다.
- [weekly-only-producer.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/weekly-only-producer.test.js) — 새 주 producer가 날짜 공개 폴더 없이 주간 파일과 인덱스만 만들고, 실패 rollback이 기존 날짜·영문 산출물을 보존하는지 검증합니다.
- [weekly-publication-quality-targets.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/weekly-publication-quality-targets.test.js) — 주간 전용 품질 annotation이 대상 주 시작일이 아니라 실제 실행일을 가리키고, 결함 입력에서 실패로 닫히는지 검증합니다.
- [weekly-readiness-contract.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/weekly-readiness-contract.test.js) — 생성 상태가 항상 weekly lane을 선언하고, 주간 전용 발행 준비 판정이 오래된 ready 표시나 이전 주간호에 가려지지 않는지 검증합니다.
- [archive-article-tags.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/archive-article-tags.test.js) — 과거 페이지 태그 정리가 category 범위만 고치고, 근거 없는 옛 분류에 AOSP 분류를 지어내지 않는지 검증합니다.
- [archive-publication.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/archive-publication.test.js) — 아카이브 보존 검사가 문장·출처·이미지·앵커 손실을 막고, 날짜 페이지 복원이 원본 해시를 지키는지 검증합니다.
- [reader-brief-refresh.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/reader-brief-refresh.test.js) — reader brief 갱신이 기본 읽기 전용·멱등이고, 영문 번역이 오래됐거나 기사 앵커가 없으면 쓰지 않는지 검증합니다.
- [weekly-global-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-global-validation.test.js) — 날짜 인덱스가 비어 있어도 주간 인덱스와 한국어 문장 검사가 생략되지 않는지 검증합니다.
- [weekly-image-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-image-validation.test.js) — 날짜 인덱스 항목 없이도 주간호 이미지 파일·lineage 보고서·외부 이미지 live 검사가 적용되는지 검증합니다.
- [weekly-publication-transaction.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-publication-transaction.test.js) — 주간 발행 transaction의 실패 복구가 이전 공개 바이트·인덱스 항목·노출 상태를 되돌리고, 다른 주의 변경은 보존하는지 검증합니다.
- [weekly-publication-transition.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-publication-transition.test.js) — 주간 콘텐츠 검사가 날짜 인덱스 없이 동작하고, 실행일 파일이 엄격한 발행 주를 고르는지 검증합니다(#1315 준비).
- [weekly-quality-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-quality-validation.test.js) — 실행일 품질 보고서가 날짜 공개 인덱스 없이 검사되고, 보고서가 없으면 hard failure가 되는지 검증합니다.
- [weekly-site-validation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-site-validation.test.js) — 날짜 산출물 없는 주간호가 사이트 검사를 통과하되, 이미지 binding과 출처 URL 계약은 그대로 집행되는지 검증합니다.
- [prose-style.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/prose-style.test.js) — 문체 참고 지표의 계산 규칙과, 문체만 다른 기사의 품질 판정이 달라지지 않는다는 계약을 검증합니다.
- [quirk-ledger.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/quirk-ledger.test.js) — 장부의 쿼크 파일 판정, 제외 사유, 기기 식별자 추출(오탐 방지 포함), Exynos 표시, 실패 시 failed 보고서를 검증합니다.
- [quirk-ledger-state.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/quirk-ledger-state.test.js) — 장부 누적 상태의 창 단위 교체, 재실행 멱등성, 12주 보존 경계, 상태 검증기 통과를 검증합니다.
- [build-quirk-ledger-report-cli.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/build-quirk-ledger-report-cli.test.js) — 장부 CLI가 산출물과 상태를 쓰고, 조회가 실패해도 종료 코드 0으로 기존 상태를 지키며, 공개 산출물에는 쓰지 않는지 검증합니다.
- [quirk-ledger-wiring.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/quirk-ledger-wiring.test.js) — 기기 우회 장부를 생성 전에 만들고, 실패해도 발행을 막지 않으며 보고서와 누적 상태를 검토 자료로 보존하는지 검사합니다.

---
**출처(repo 원본):** [src/generator/test/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/test/)  
*마지막 갱신: 2026-12-15*
