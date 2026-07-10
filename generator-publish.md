# src/generator/publish

발행 CLI orchestrator layer. 뉴스룸 파이프라인의 실행 진입점과, 그 결과를 사람이 리뷰하는 PR로 넘기는 산출물을 만든다.

- 진입점은 `gemini-newsroom-newsletter.js`(`npm run generate`)이며, reporter/editor/quality/repair 단계를 묶어 실행하는 가장 큰 파일이다(약 980줄). 순수 helper 클러스터는 같은 디렉터리의 `orchestrator-*.js`(reporter-match·reporter-normalize·judge-helpers·repair-plan·report-builders·selection-preflight·section-locking·editor-retry-contract·completion·generation-status·targeted-repair·artifact-writers·status-builders·recovery-writers·review-package-writer·llm-instrumentation·validate-runner·editor-validation·repair-failure-artifacts·terminal-contracts·image-warnings·terminal-failure·finalize·publish-decision·editor-stage·editorial-plan-stage·repair-completion·shared-helpers)로 분리되어 있고, `orchestrator-run-state.js`는 reporter/editor/fact-check/quality 시도 전반에서 공유하는 가변 실행 상태(`generationRunState`) 싱글톤을 담는다(god-file에서 분리해 결합 로직을 추가로 추출할 수 있게 하는 enabler, #655). 그 발판으로 `orchestrator-quality-gate-runner.js`가 품질 게이트 실행(`runQualityGateAndPersist`: 게이트 빌드 → generationRunState 반영 → last-known-valid editor 기록 → 시도별 아티팩트 영속화 → stageTracker 갱신, attempt/repair/completion 세 경로가 호출)을, `orchestrator-public-article-judge.js`가 editor public-article judge / semantic repair 비동기 흐름(`validatePublicArticleJudgeOrRepair`: judge(LLM)로 검사 → 차단 시 semantic repair(LLM) → 재judge → 상태 기록)을 main()에서 분리한다(#655). judge는 차단 issue 외에 4개 desk-review 축(`desk_target_explanation`·`desk_layer_distinction`·`desk_source_limitations`·`desk_subject_attribution`, 프롬프트는 [[generator-reporter]]의 newsletter-prompts.js)을 advisory로 함께 점검한다(#725, PR #737). `orchestrator-judge-helpers.js`에서 **비차단은 issue의 `field`가 `desk_*`이면 차단 목록에서 제외하는 코드 불변식**이라 severity 라벨에 의존하지 않는다 — `publicArticleJudgeBlockingIssues`가 desk_* 를 빼고 `deskAdvisoryIssues`가 그것들을 모은다. desk advisory만으로 repair에 들어간 desk-only 경우 repair가 실패해도 발행을 막지 않고 원본 editor를 반환하며(편집 품질은 advisory), 잔여 advisory는 `editor_desk_advisory`로 surface된다. 두 모듈 모두 run-state 결합 함수(callLlmJson·recordEditorSemanticStatus·validateEditor)를 deps로 주입받는다. 그리고 reporter/editor/fact-check/repair/completion 단계가 callLlmJson에 넘기던 LLM 시스템 프롬프트 배열은 `orchestrator-stage-prompts.js`의 단계별 빌더(reporterSystemPrompt·editorSystemPrompt·factCheckSystemPrompt·editorialPlanSystemPrompt 등 8개)로 모았다 — prompt/policy 헬퍼는 직접 import하고 실행마다 달라지는 값만 인자로 받는다(#655). 필수 editorial assessment & planning 단계(`orchestrator-editorial-plan-stage.js`의 `buildEditorialPlanReport`)가 shortlisted capsule마다 내부 editorial plan을 만들어 editor 작성을 안내한다 — toggle 없이 항상 실행되며, LLM 호출 실패나 빈 결과면 throw해서 editor·fact-check·quality 같은 비싼 뒤 단계 전에 파이프라인을 멈춘다(#728, best-effort 폐기·비용 우선). plan이 editor에 도달했다는 것은 항상 존재한다는 뜻이라 editor는 plan 전제 voice(`cameraHalEditorialVoiceWithPlanPrompt()`)를, plan을 받지 않는 completion은 full voice(`cameraHalEditorialVoicePrompt()`)를 쓴다. coverage_decision/impact_level 같은 coverage 권한 신호는 `editorFacingEditorialPlan`으로 빼고 framing 필드만 editor에 전달한다(editor는 이 신호를 직접 보지 않는다). **coverage 권한(#724, 무조건)에서** main()이 editorial-plan 뒤·editor 앞에서 이 `coverage_decision`을 [[generator-select]]의 `reconcileCoverage`에 넘겨 결정론 재조정을 **항상** 수행하고(pristine `primary_selected_articles` baseline에서, retry-idempotent), `selected_articles`·capsule을 교체하고 `composition_summary`/`publish_ready`를 단조 하향 재계산하며 reporter 선택을 재조정 main-set에 재동기화(`syncReporterSelectionToMain`)하고 `coverage-reconciliation.json`을 기록한다. `buildEditorialPlanReport`는 `capsuleInputFromReport(articleCapsuleReport, 'shortlisted')`([[generator-select]]의 article-capsules.js)로 항상 shortlisted(selected+reserve) view를 받아 승급 후보까지 등급을 매긴다(개념은 [[coverage-authority]]). 이 단계는 [[llm-provider-operation]]의 전용 `editorialPlan` 모델 그룹(gemini-2.5-flash)으로 라우팅된다(#700). 또 `orchestrator-generation-status.js`는 run의 생성 등급(PASS/UNDERFILLED_NEEDS_FIX/NEEDS_FIX/QUALITY_NEEDS_FIX)을 결정하는 순수 분류기(`classifyGenerationStatus`)이며, main()은 그 결과로 발행 가능 여부와 편집자 검토 필요 여부를 가른다(#655). [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]] 흐름의 종착 orchestrator다.
- PR body 작성은 `build-newsroom-pr-body.js`가 총괄하고, `pr-body-*.js`(status/editorial-decision/readiness/diagnostic/candidate-trace 등) 모듈로 섹션을 나눠 렌더링한다. [[review-pr-publish-flow]]로 이어진다.
- publish/generation status는 `publish-status.js`(`resolvePublishStatus`)와 `write-publish-status-output.js`/`write-generation-status-output.js`가 만든다. quality threshold 같은 정책 값은 `qualityGatePolicy`에서 읽어 온다([[config-driven-policy]], [[newsletter-policy-json]]).
- artifact manifest는 `write-artifact-manifest.js`가 기록한다(critical file 목록 + retention 위치).
- 발행 상태 분류의 단일 진실원은 `publication-state-schema.js`(순수 로직, fs 없음)다. `PUBLIC_STATES`(PUBLISH_READY / REVIEW_ONLY_PUBLIC_CREATED / DIAGNOSTICS_ONLY / DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC)·run mode·reconciliation action·artifact 정책을 정의하고, `classifyPublicState`/`resolvePublicStateFields`로 상태와 그 출력(홈페이지 노출·index 동작·artifact 정책)을 가린다. `public-state-reconciliation.js`는 이 schema를 import해 디스크 구조·retention 해석·index 제거·archive sidecar/ledger 동기화 같은 I/O reconciliation을 수행한다([[state-stores]], [[publish-safety-contract]]).
- generation-failure-classification은 `generation-failure-classification.js`의 순수 변환 두 개(`failureStageFromError`, `failureClassFromError`)로, 던져진 에러를 `failure_stage`/`failure_class`(provider_failure / adapter_failure / domain_validation_failure)로 매핑한다. [[reason-codes-and-failure-modes]] 참고.

참고: CLAUDE.md는 이 layer를 "CLI entrypoint: generation, PR body, status, manifest, validator"로 서술하지만, 실제 디렉터리에는 source-effectiveness/source-quality-diagnosis/evidence-pack/hal-signal-quality 등 진단 리포트 CLI와 newsletter 이미지 audit/repair, historical-newsletter audit 같은 추가 운영 CLI도 함께 들어 있다([package.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/package.json) 참고).

## 구성 파일

- [annotate-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/annotate-publication-quality.js)
- [assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js)
- [audit-historical-newsletters.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/audit-historical-newsletters.js)
- [audit-newsletter-images.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/audit-newsletter-images.js)
- [build-evidence-pack-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-evidence-pack-summary.js)
- [build-hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-hal-signal-quality-report.js)
- [build-newsroom-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-newsroom-pr-body.js)
- [build-source-effectiveness-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-source-effectiveness-report.js)
- [build-source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-source-quality-diagnosis.js)
- [ensure-public-newsletter-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/ensure-public-newsletter-artifacts.js)
- [fact-check-postprocess.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/fact-check-postprocess.js)
- [gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js)
- [generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js)
- [orchestrator-artifact-writers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-artifact-writers.js)
- [orchestrator-completion.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-completion.js)
- [orchestrator-editor-retry-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-retry-contract.js)
- [orchestrator-editor-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-stage.js)
- [orchestrator-editor-validation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-validation.js)
- [orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)
- [orchestrator-finalize.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-finalize.js)
- [orchestrator-generation-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-generation-status.js)
- [orchestrator-image-warnings.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-image-warnings.js)
- [orchestrator-judge-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-judge-helpers.js)
- [orchestrator-llm-instrumentation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-llm-instrumentation.js)
- [orchestrator-public-article-judge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-public-article-judge.js)
- [orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)
- [orchestrator-quality-gate-runner.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-quality-gate-runner.js)
- [orchestrator-recovery-writers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-recovery-writers.js)
- [orchestrator-repair-completion.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-repair-completion.js)
- [orchestrator-repair-failure-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-repair-failure-artifacts.js)
- [orchestrator-repair-plan.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-repair-plan.js)
- [orchestrator-report-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-report-builders.js)
- [orchestrator-reporter-match.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-reporter-match.js)
- [orchestrator-reporter-normalize.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-reporter-normalize.js)
- [orchestrator-review-package-writer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-review-package-writer.js)
- [orchestrator-run-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-run-state.js)
- [orchestrator-section-locking.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-section-locking.js)
- [orchestrator-selection-preflight.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-selection-preflight.js)
- [orchestrator-shared-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-shared-helpers.js)
- [orchestrator-stage-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-stage-prompts.js)
- [orchestrator-status-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-status-builders.js)
- [orchestrator-targeted-repair.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-targeted-repair.js)
- [orchestrator-terminal-contracts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-terminal-contracts.js)
- [orchestrator-terminal-failure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-terminal-failure.js)
- [orchestrator-validate-runner.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-validate-runner.js)
- [pr-body-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-artifacts.js)
- [pr-body-candidate-shared.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-candidate-shared.js)
- [pr-body-candidate-trace.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-candidate-trace.js)
- [pr-body-diagnostic-sections.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-diagnostic-sections.js)
- [pr-body-editorial-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-editorial-decision.js)
- [pr-body-final-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-final-summary.js)
- [pr-body-format.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-format.js)
- [pr-body-readiness-sections.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-readiness-sections.js)
- [pr-body-static-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-static-text.js)
- [pr-body-status-section.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/pr-body-status-section.js)
- [print-retention-commit-allowlist.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/print-retention-commit-allowlist.js)
- [public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js)
- [public-structure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-structure.js)
- [publication-state-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publication-state-schema.js)
- [publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js)
- [repair-newsletter-images.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/repair-newsletter-images.js)
- [report-cli-date.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/report-cli-date.js)
- [resolve-reviewable-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/resolve-reviewable-artifacts.js)
- [review-artifact-inventory.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/review-artifact-inventory.js)
- [write-artifact-manifest.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/write-artifact-manifest.js)
- [write-generation-status-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/write-generation-status-output.js)
- [write-publish-status-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/write-publish-status-output.js)

---
**출처(repo 원본):** [src/generator/publish/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/)  
*마지막 갱신: 2026-07-11*
