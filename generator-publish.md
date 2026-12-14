# src/generator/publish

## 이 layer는 무엇인가

뉴스레터를 실제로 만들어 내는 **실행 진입점**이 있는 곳입니다. `npm run generate`를 치면 여기서
시작합니다. 그리고 만들어진 결과를 사람이 검토할 수 있게 **PR 산출물**로 정리하는 일도 합니다.

여기가 [[deterministic-selection-vs-llm]]과 [[quality-gate-llm-handoff]] 흐름이 마지막에 모이는
orchestrator(여러 단계를 순서대로 실행하는 진입점 코드)입니다. 용어가 낯설면 [[glossary]]를 보세요.

## 진입점과 orchestrator 모듈들

진입점 파일은 `gemini-newsroom-newsletter.js`입니다(`npm run generate`).
후보 선정과 편집 계획, 원고 작성, 검증·수선, 주간 출력까지 연결합니다.

이 흐름을 나눠 맡는 `orchestrator-*.js` 모듈은 다음과 같습니다.

reporter-match · reporter-normalize · judge-helpers · repair-plan · report-builders ·
selection-preflight · section-locking · editor-retry-contract · completion · generation-status ·
targeted-repair · artifact-writers · status-builders · recovery-writers · review-package-writer ·
llm-instrumentation · validate-runner · editor-validation · repair-failure-artifacts ·
terminal-contracts · image-warnings · terminal-failure · finalize · publish-decision · editor-stage ·
editorial-plan-stage · repair-completion · shared-helpers

### 실행 상태 싱글톤

`orchestrator-run-state.js`에는 `generationRunState`가 들어 있습니다. reporter·editor·fact-check·quality
시도 전반에서 함께 쓰는 **가변 실행 상태** 싱글톤입니다.

실행 상태를 한곳에서 관리하면서 다음 두 모듈을 분리했습니다(#655).

- `orchestrator-quality-gate-runner.js` — 품질 게이트 실행을 맡습니다(`runQualityGateAndPersist`).
  순서는 게이트 빌드 → generationRunState 반영 → last-known-valid editor 기록 → 시도별 산출물
  영속화 → stageTracker 갱신입니다. attempt·repair·completion 세 경로가 이 함수를 부릅니다.
- `orchestrator-public-article-judge.js` — editor public-article judge와 semantic repair의 비동기
  흐름을 맡습니다(`validatePublicArticleJudgeOrRepair`). 순서는 judge(LLM)로 검사 → 차단되면
  semantic repair(LLM) → 다시 judge → 상태 기록입니다.

두 모듈 모두 run-state에 얽힌 함수(callLlmJson·recordEditorSemanticStatus·validateEditor)를
deps로 주입받습니다.

### 단계별 시스템 프롬프트

reporter·editor·fact-check·repair·completion 단계가 callLlmJson에 넘기던 LLM 시스템 프롬프트 배열은
`orchestrator-stage-prompts.js` 한곳에 모았습니다(#655). 단계별 빌더 8개가 들어 있습니다
(reporterSystemPrompt·editorSystemPrompt·factCheckSystemPrompt·editorialPlanSystemPrompt 등).
prompt/policy 헬퍼는 이 모듈이 직접 import하고, 실행마다 달라지는 값만 인자로 받습니다.

## judge와 desk advisory

judge는 발행을 막는 차단 issue만 보지 않습니다. 편집 데스크 관점의 4개 축도 **참고용(advisory)으로**
함께 점검합니다(#725, PR #737). 참고용이라는 말은 걸려도 발행을 막지 않는다는 뜻입니다.

축 이름은 `desk_target_explanation`·`desk_layer_distinction`·`desk_source_limitations`·
`desk_subject_attribution`입니다. 프롬프트는 [[generator-reporter]]의 newsletter-prompts.js에 있습니다.

**무엇이 차단이 아닌지는 코드 불변식으로 정합니다.** `orchestrator-judge-helpers.js`는 issue의 `field`가
`desk_*`이면 차단 목록에서 뺍니다. severity 라벨에 기대지 않습니다.

- `publicArticleJudgeBlockingIssues` — desk_* 를 뺀 차단 목록을 만듭니다.
- `deskAdvisoryIssues` — 뺀 것들을 모읍니다.

desk advisory만 걸려서 repair에 들어간 경우(desk-only)에는, repair가 실패해도 발행을 막지 않습니다.
원본 editor를 그대로 반환합니다. 편집 품질은 참고용이기 때문입니다. 남은 advisory는
`editor_desk_advisory`로 드러냅니다.

## editorial plan 단계 (필수)

[편집 계획 단계](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)는 압축본을 보고 기사별 방향을 제안합니다.
쓸 수 있는 계획이 하나도 없거나 호출이 실패하면 뒤 단계로 가지 않습니다(#728).
주요 기사로 제안한 항목이 있으면 별도 호출로 원문과 편집 정책을 대조합니다.
각 제안의 ID마다 유지 또는 제외 결정을 한 번씩 받아야 합니다. 사건 단위 편성 실험을 꺼도 이 검토는 적용됩니다.

plan이 editor에 도달했다는 것은 plan이 항상 있다는 뜻입니다. 그래서 voice 프롬프트가 갈립니다.

- editor — plan이 있다고 전제하는 voice를 씁니다(`cameraHalEditorialVoiceWithPlanPrompt()`).
- completion — plan을 받지 않으므로 full voice를 씁니다(`cameraHalEditorialVoicePrompt()`).

coverage_decision·impact_level 같은 coverage 권한 신호는 `editorFacingEditorialPlan`으로 빼냅니다.
editor에는 framing 필드만 전달합니다. editor는 이 신호를 직접 보지 않습니다.

`buildEditorialPlanReport`는 `capsuleInputFromReport(articleCapsuleReport, 'shortlisted')`로 항상
shortlisted view를 받습니다. 최초 선정과 예비 후보 외에도 압축본이 있는 후보를 포함합니다.
그래서 승급 후보까지 등급을 매깁니다. 개념 설명은 [[coverage-authority]]에 있습니다.

단계별 기본 모델은 [[llm-provider-operation]]의 `editorialPlan` 항목에서 확인합니다(#700).

## coverage 재조정 배선

coverage 권한(#724)은 **무조건** 적용됩니다. main()이 editorial-plan 뒤·editor 앞에서
`coverage_decision`을 [[generator-select]]의 `reconcileCoverage`에 넘겨 결정론 재조정을
**항상** 수행합니다. 그때 하는 일은 다음과 같습니다.

- 손대지 않은 `primary_selected_articles`를 baseline으로 삼습니다(retry-idempotent, 재시도해도 결과가 같음).
- `selected_articles`와 capsule을 교체합니다.
- `composition_summary`·`publish_ready`를 단조 하향으로만 재계산합니다.
- 재조정된 main 집합에서 파생되는 요약도 함께 갱신합니다
  (`selected_article_count`·`selected_group_count`·`selected_representative_group_keys`).
  정본만 갈아끼우고 파생 요약을 두면 같은 산출물 안에서 값이 어긋나고, 정상 발행에도
  coverage 등식이 깨진 것처럼 보입니다.
- 강등·승급 사실은 `reconciliation_demoted_group_keys`·`reconciliation_promoted_group_keys`·
  `deterministic_selected_representative_group_keys`에 따로 남깁니다. coverage 등식에는
  넣지 않습니다. 넣으면 좌변을 갱신한 뒤 우변이 다시 어긋납니다.
- reporter 선택을 재조정된 main-set에 다시 맞춥니다(`syncReporterSelectionToMain`).
- `coverage-reconciliation.json`을 기록합니다. 이 파일은 커밋되지 않습니다.
- 재조정 자국은 품질 시도가 시작될 때마다 전부 비웁니다. 이 값들은 "이번 시도에 재조정이 무엇을
  했나"라는 시도 단위 사실인데, 그것을 담는 리포트는 시도 사이에 살아남습니다. 어떤 시도가
  재조정 전에 죽으면 직전 시도의 값이 그대로 커밋되어, 다른 편성의 사유를 이번 실행 것으로 읽게
  됩니다. 필드마다 초기화 한 줄을 더하던 방식은 새 필드를 세 번 연속 빠뜨렸으므로, 이제 필드
  목록을 한 표에 두고 초기화와 대입을 그 표에서 파생시킵니다. 표에 있는 한 초기화를 잊을 수
  없습니다.
- 재조정으로 라인업이 줄어든 뒤 release-class catch-up을 한 번 더 돌립니다. 왜 두 번 도는지는
  [[generator-select]]에 있습니다.

## 편집 검토가 실패했을 때

그룹 누락을 추적하는 순서와 W48 재현 기록은 [[editor-retry-investigation]]에서 확인하세요.

[원문 대조](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js)는 첫 품질 판정 전에 수행하고 수선 뒤에도 확인합니다.
한 실행에서 원문·공개 문단·검토 규칙이 같은 요청만 재사용합니다. 새 원고는 다시 확인합니다.

[편집 재시도](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-stage.js)는 이전 원고의 주 출처 URL과 수정 후보·잠금 기사 구성이
정확히 맞고, 수정할 기사마다 검토한 근거 ID가 있으며 수정 지시가 해당 기사 범위 안에 있으면 한 건씩 요청합니다.
잠근 기사는 그대로 유지합니다. 조건이 맞지 않으면 전체 편집 경로를 사용합니다.
기사별 응답은 원래 출처의 기사 한 건 또는 같은 그룹의 강등·차단 한 건으로 설명돼야 합니다.

출력 계약 검사에서 의미 오류가 발생하면 마지막으로 검증된 초안이 있는지 확인합니다.
있으면 검토용 수선 실패 자료를 남깁니다. 이전 초안 자체로 발행을 허가하지 않습니다.
선정 그룹과 수선 범위가 맞는지는 [[generator-repair]]에서 확인합니다.

## 발행 준비와 사람 검토는 서로 다른 스위치다

`orchestrator-publish-decision.js`는 발행 판정에서 스위치 두 개를 따로 계산합니다.

- `finalPublishReady` — 산출물이 발행 조건을 다 갖췄는가.
- `editor_review_required` — 사람이 한 번 봐야 하는가.

carry-forward status가 `missing_expected`·`invalid`·`overflow`이면 후보 풀이 완전하지
않을 수 있으므로 `editor_review_required`를 켭니다. 이 신호만으로 발행을 차단하지는
않습니다([[collector]]의 carry-forward).

주간 출력 실패는 발행을 차단합니다. `weekly_output_status=failed`이면
`finalPublishReady=false`, `validate_ok=false`로 기록하며 편집자 검토를 요구합니다.
후속 산출물 resolver도 실패를 확인하므로 이전의 정상 주간 페이지가 남아 있어도 이번 실행을
발행 가능으로 승격하지 않습니다. 공개 파일 복구와 과거 일간호 보존의 차이는
[[reason-codes-and-failure-modes]]에 있습니다. 주간 출력이 성공하고 부가 리포트만 실패하면 `written`입니다(#1212).

주의: 여기서 말하는 coverage(대상 주 lineage, [[weekly-newsletter-model]])와
LLM의 coverage 등급 권한([[coverage-authority]])은 이름만 같은 다른 개념입니다.
전자는 "어느 주를 다루는가", 후자는 "얼마나 크게 다루는가"입니다. (#928, #934, #941)

## 생성 상태 분류

`orchestrator-generation-status.js`의 `classifyGenerationStatus`는 run의 생성 등급을 정하는 순수
분류기입니다(#655). 등급은 넷입니다.

PASS / UNDERFILLED_NEEDS_FIX / NEEDS_FIX / QUALITY_NEEDS_FIX

main()은 이 결과로 발행 가능 여부와 편집자 검토 필요 여부를 가릅니다.

## PR body 만들기

`build-newsroom-pr-body.js`가 총괄합니다. 섹션은 `pr-body-*.js` 모듈로 나눠 렌더링합니다
(status/editorial-decision/readiness/diagnostic/candidate-trace 등).
이어지는 흐름은 [[review-pr-publish-flow]]입니다.

소스 후속 이슈 초안([[generator-diagnostics]])은 초안이 1건 이상일 때만 `## 소스 후속 이슈 초안`
섹션으로 실립니다(`pr-body-diagnostic-sections.js`의 `renderSourceFollowupIssues`, 최대 10줄).
실행 단위 초안(`scope: 'run'`, 지금은 `taxonomy_missing` 하나)은 소스 대신 "범위 실행 전체"로 적힙니다.
0건인 주에는 PR 본문 어디에도 이 산출물이 언급되지 않고 파일만 PR diff에 커밋됩니다. 이 섹션은
`## 생성 상태` 밖에 둡니다. PR 본문 검증기가 그 섹션 전체에서 `FAILED`·`NEEDS_FIX` 토큰을 훑으므로,
소스 이름과 권고 코드가 실리는 줄을 그 안에 넣으면 그 주 PR 자체가 만들어지지 않을 수 있기 때문입니다.

## 상태와 manifest 출력

- publish/generation status는 `publish-status.js`(`resolvePublishStatus`)와
  `write-publish-status-output.js`/`write-generation-status-output.js`가 만듭니다.
  quality threshold 같은 정책 값은 `qualityGatePolicy`에서 읽어 옵니다
  ([[config-driven-policy]], [[newsletter-policy-json]]).
- artifact manifest는 `write-artifact-manifest.js`가 기록하고, 내용은
  `review-artifact-inventory.js`의 `buildDateReviewManifest`가 만듭니다(schema version 5).
  배열마다 계약이 다릅니다.
  - `committed_artifacts[]` — Git에 커밋되는 파일. **`path`와 `retention_grade`만** 남깁니다.
    바이트의 정본은 Git tree이기 때문입니다. size·sha256 사본을 두면 두 번째 정본이 생기는데,
    manifest를 쓴 뒤에도 이미지 수리·상태 확정·공개 상태 reconcile이 같은 파일을 계속 고치므로
    그 사본은 커밋되는 순간부터 어긋납니다.
  - `files[]`와 `review_artifacts[]` — 같은 이유로 size·sha256을 담지 않습니다.
  - `retained_heavy_artifacts[]` — Git 밖(GitHub Actions artifact 등)에 보존되는 무거운 파일.
    Git tree가 없으므로 파일 식별용 **`size`·`sha256`을 유지**합니다.

  (#942, #951, #953)
- selection 진단은 `orchestrator-status-builders.js`의 `selectionStatusExtra`가 만듭니다.
  커밋되는 `selection-report.json`에는 `orchestrator-report-builders.js`의 `buildSelectionReport`가
  추린 투영만 실립니다. 전체 shortlist 산출물은 커밋되지 않으므로, 이 두 곳을 통과하지 못한
  진단은 발행 뒤에 볼 수 없습니다. release-class catch-up 레인 기록이 최근 여기에 추가됐습니다.
  자격을 통과한 후보 목록도 최근 이 두 곳을 함께 통과하게 됐습니다.
  후보별 진단을 어떤 모양으로 줄여 싣는지는 [[generator-select]]에 있습니다.
- 지난 날짜의 후보별 진단은
  [dump-candidate-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/dump-candidate-diagnostics.js)가
  다시 만듭니다(`npm run dump:candidate-diagnostics -- --all`). 후보별 진단은 앞으로의 run에만
  생기므로, 지난 주를 분석하려면 주에 하나씩 쌓이기를 기다려야 하기 때문입니다.
  **결과를 그때의 판단으로 읽으면 안 됩니다.** 커밋된 후보 풀에 **지금** 선정 로직을 다시 돌린
  값이라, 그 사이 선정 코드가 바뀌었으면 그 주에 파이프라인이 실제로 남긴 판단과 다릅니다.
  그래서 발행 아티팩트를 고치지 않고 `--out-dir`(기본 `.tmp/candidate-diagnostics`)에만 씁니다 (#1071).

## 발행 상태 분류의 단일 진실원

`publication-state-schema.js`가 정본입니다. 순수 로직이라 fs를 쓰지 않습니다.

여기서 정의하는 것은 `PUBLIC_STATES`(PUBLISH_READY / REVIEW_ONLY_PUBLIC_CREATED / DIAGNOSTICS_ONLY /
DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC)·run mode·reconciliation action·artifact 정책입니다.
`classifyPublicState`/`resolvePublicStateFields`가 상태와 그 출력(홈페이지 노출·index 동작·artifact 정책)을
가립니다.

`public-state-reconciliation.js`는 이 schema를 import해 I/O 쪽 재조정을 수행합니다. 디스크 구조·
retention 해석·index 제거·archive sidecar/ledger 동기화가 여기에 속합니다
([[state-stores]], [[publish-safety-contract]]).

## 실패 분류

`generation-failure-classification.js`에는 순수 변환 두 개가 있습니다: `failureStageFromError`와
`failureClassFromError`입니다. 던져진 에러를 `failure_stage`/`failure_class`로 매핑합니다.
failure_class 값은 provider_failure / adapter_failure / domain_validation_failure입니다.
[[reason-codes-and-failure-modes]]를 참고하세요.

## 그 밖의 운영 명령

- 진단 리포트 CLI — source-effectiveness, source-quality-diagnosis, evidence-pack, hal-signal-quality 등.
  hal-signal-quality 리포트는 generate 도중 `orchestrator-review-package-writer.js`가 리뷰 패키지
  인벤토리를 스캔하기 전에 만들어 둡니다 (#820). workflow의 사후 스텝은 `--skip-if-present`라서
  이미 있으면 다시 만들지 않습니다. 이미 있는 리포트를 다시 만들면 `generated_at`만 바뀐 사본이
  커밋되어, 리뷰 패키지가 기록해 둔 리포트와 달라지기 때문입니다. manifest에는 그 파일의 sha256이
  더는 없습니다(schema 5가 뺐습니다).
- 후속 이슈 초안 CLI — [build-source-followup-issues.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-source-followup-issues.js)
  (`npm run report:source-followup-issues`). 같은 출처에 같은 권고가 연속 10회 실행 붙었거나, 실행
  전체 진단 `taxonomy_missing`이 이번 실행에서 참이면 후속 이슈 초안을 검토용 산출물로 씁니다. GitHub 이슈를 만들지 않고 발행 판정에도 들어가지 않습니다.
  `--dry-run`은 파일을 쓰지 않고 markdown 초안만 stdout으로 냅니다 (#479, #1118, #1120).
- 추가 운영 CLI — newsletter 이미지 audit/repair, historical-newsletter audit.

[package.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/package.json)을 참고하세요.

## 구성 파일

- [annotate-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/annotate-publication-quality.js)
- [assemble-site.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/assemble-site.js)
- [audit-historical-newsletters.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/audit-historical-newsletters.js)
- [audit-newsletter-images.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/audit-newsletter-images.js)
- [build-evidence-pack-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-evidence-pack-summary.js)
- [build-hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-hal-signal-quality-report.js)
- [build-newsroom-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-newsroom-pr-body.js)
- [build-source-effectiveness-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-source-effectiveness-report.js)
- [build-source-followup-issues.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-source-followup-issues.js)
- [build-source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-source-quality-diagnosis.js)
- [dump-candidate-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/dump-candidate-diagnostics.js)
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
- [check-already-published-issue.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/check-already-published-issue.js) — 오케스트레이터 `published-guard` job이 collect 앞에서 부르는 CLI. 대상 호(날짜 또는 주간 키)가 main HEAD에 이미 발행돼 있으면 exit 1로 실행 전체를 멈춘다(#1167, PR #1170). 판정 코드는 #1160의 `isRepublishBlocked`를 그대로 쓴다.
- [cost-report-writer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/cost-report-writer.js) — newsroom cost report 파일(`.tmp/newsroom-cost-report.json`과 newsroom `cost-report.md`)을 쓰는 writer입니다. generate 프로세스와 post-generation judge 프로세스가 같은 경로·형식으로 쓰도록 한곳에 두었습니다(#1203).
- [orchestrator-finalize.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-finalize.js)
- [orchestrator-generation-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-generation-status.js)
- [orchestrator-image-warnings.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-image-warnings.js)
- [orchestrator-judge-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-judge-helpers.js)
- [orchestrator-llm-instrumentation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-llm-instrumentation.js)
- [orchestrator-public-article-judge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-public-article-judge.js)
- [orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)
- [orchestrator-quality-gate-runner.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-quality-gate-runner.js)
- [orchestrator-reconciliation-provenance.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-reconciliation-provenance.js)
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

- [migrate-public-newsletters.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/migrate-public-newsletters.js) — 과거 공개 뉴스레터 페이지(주간·날짜, 한·영)를 `publication-source.json` 기준으로 현재 렌더러 형식에 옮기는 일회성 전환 도구입니다. 공개 문장·앵커·출처 링크 보존을 `archive-publication.js`로 검사합니다(#1317).
- [refresh-reader-briefs.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/refresh-reader-briefs.js) — `newsletters-weekly.json`의 주간호마다 "이번 주 핵심" projection(`reader_brief`)만 다시 계산합니다. 기본은 읽기 전용이고, 원문 문장·번역 해시·인덱스 순서는 건드리지 않습니다(#1317).
- [weekly-publication-transaction.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/weekly-publication-transaction.js) — 주간 발행 직전 공개 파일과 두 인덱스를 snapshot으로 잡아 두고, 실패하면 실행 소유자 기준으로 되돌리는 transaction입니다. 잡은 뒤 저장소 revision이 바뀌었으면 진행하지 않습니다(#1343·#1344).
- [build-quirk-ledger-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-quirk-ledger-report.js) — 워크플로 03의 장부 스텝이 부르는 CLI입니다. 주간 창의 장부 보고서(`quirk-ledger-report.json`·`.md`)를 newsroom 산출물 폴더에 쓰고, 조회가 성공했을 때만 누적 상태를 갱신합니다. 실패해도 종료 코드는 0입니다.
- [report-prose-style-baseline.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/report-prose-style-baseline.js) — 과거 주간호의 문체 참고 지표를 한 번에 계산해 표준 출력으로만 내는 읽기 전용 도구입니다(`npm run report:prose-style`, #1380).

---
**출처(repo 원본):** [src/generator/publish/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/publish/) · [src/generator/quality/article-source-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js)  
*마지막 갱신: 2026-12-15*
