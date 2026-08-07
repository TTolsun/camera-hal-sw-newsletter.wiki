# LLM Wiki 로그

시간순 append-only 기록. 항목 접두사는 `## [YYYY-MM-DD] ingest|query|lint | 대상`.

## [2026-06-19] ingest | 초기 시드: repo 전체 구조

- 골격 생성: `AGENTS.md`(스키마), `overview.md`, `index.md`, `log.md`.
- entities/ 14개, concepts/ 8개, sources/ 9개 작성(총 페이지 32개, 0 실패).
- 각 페이지는 실제 코드/문서를 읽어 작성하고 frontmatter `derived_from`에 출처 경로를 명시.
- 출처: `CLAUDE.md`, 6× `AGENTS.md`(root/src/workflows/state/docs/articles-content),
  `docs/NEWSROOM_WORKFLOW.md`, `src/` 전체 layer(shared/collector/discovery/generator),
  `state/`, `.github/workflows/`, `src/shared/config/newsletter-policy.json`.
- 위치: `llm-wiki/`(`.git/info/exclude`로 로컬 무시, 커밋하지 않음).

## [2026-06-20] lint | 전체 wiki(35페이지) drift/모순/교차참조 점검

- 기계 검사 통과: frontmatter·`derived_from` 경로 존재·BOM 없음, 끊긴 위키링크 0·orphan 0·index 누락 0·repo 상대링크 0(`.tmp/llm-wiki-verify.js`, `.tmp/llm-wiki-lint.js`).
- 의미 검사(페이지별 코드 대조, 32 content 페이지): 24 clean / 9 drift. 지배적 원인은 **#574 weekly 전환**(2026-06-20 merge, wiki 작성 2026-06-19 직후) 한 건이 5개 페이지에 같은 stale을 누출.
- 수정한 drift:
  - 정책 수치: `referenceContextDays` 90→35, `dailyNewArticleLimit` 3→5 ([[config-driven-policy]], [[newsletter-policy-json]]).
  - cadence: cron `0 0 * * *`(daily)→`0 0 * * 1`(weekly Mon), 스케줄 entrypoint를 00 orchestrator(collect→discover→generate 자동)로 정정 ([[github-workflows]], [[review-pr-publish-flow]], [[newsroom-workflow]]).
  - secret: `NEWSROOM_PR_TOKEN` 규칙 추가 ([[github-workflows]], [[agents-workflows]]).
  - discovery: `index.js` re-export 8개(누락된 link-classifier 추가), canonicalRank 순서 manual-seed·reliability, dated-evidence 없는 URL도 watchlist/reference_only로 승격됨 명시 ([[discovery]]).
  - 저위험 정정: [[generator-editor]] 검증 순서(public_article→article_sections), [[generator-select]] 게이트 출력 키 위치, [[generator-validate]] CLAUDE.md 오귀속, [[quality-gate-llm-handoff]] image-fallback은 비차단 soft, [[overview]] fallback 실제 경로(`articles/` 접두).
- repo-level follow-up(wiki는 원본 미수정): `docs/NEWSROOM_WORKFLOW.md` 본문이 thinking budget(reporter 512/repair 1024/factcheck 2048/judge 1024)·editor temperature 0.4·cost 0.2/0.35·weekly cadence에서 코드(runtime-config.js)와 어긋남 → [[newsroom-workflow]] note에 코드 정본 명시. CLAUDE.md/AGENTS.md의 fallback 경로 약식 표기도 동일.
- 다음 ingest 제안: ① `runtime-config.js` DEFAULT_RUNTIME_CONFIG 재인용(budget/temperature/cost), ② #574 weekly 운영 결과(비용 ~$1.25/run 등) 반영, ③ `docs/NEWSROOM_WORKFLOW.md` 본문 갱신 추적.

## [2026-06-21] lint | 전체 wiki(35페이지) — 2026-06-20 lint 이후 변경분 점검

- 기계 검사 통과: frontmatter·`derived_from` 경로 존재·BOM 없음(`verify.js`), 끊긴 위키링크·orphan·index 누락·repo 상대링크 0(`lint.js`, 35페이지 0 findings).
- 의미 검사(직전 lint 이후 merge분 대조 — #661 LLM wall-clock timeout · #648 aosp shim 제거 · #662 neural ISP 소스 +3): 1 drift 수정, 나머지 clean.
- 수정한 drift:
  - 소스 수: `news-sources.json` 약 62→65개(#662로 MicroISP/PyNET/MAI Learned ISP seed 3개 추가) ([[config-driven-policy]]).
- 거짓 양성 회피(수정 안 함): #648은 `common/aosp-camera-scope.js` re-export shim만 삭제했고 [[shared]]가 나열하는 `domain/aosp-camera-scope.js` 정본 모듈(26KB)은 그대로 존재 → clean. #661 timeout(`callWithTimeout`/`geminiCallTimeoutMs`)은 [[llm-provider-operation]]·[[shared]]가 retry 루프를 서술하지 않아 stale claim 아님 → 미수록(다음 ingest 대상).
- repo-level follow-up: 없음.
- 다음 ingest 제안: ① #661 LLM 호출 wall-clock timeout(`callWithTimeout`, `geminiCallTimeoutMs` 기본 480000ms=8분, timeout 시 같은 모델 재시도 없이 다음 fallback) → [[llm-provider-operation]]에 retry/timeout 섹션 추가, ② #574 weekly 비용 실측(평소 ~$0.17, 간헐 outlier ~$1.25=runaway 출력토큰) 반영.

## [2026-06-21] lint | 전체 wiki(35페이지) — #652·#651 merge 후 점검 + 경량 coverage refresh

- 기계 검사 통과: frontmatter·`derived_from` 경로 존재·BOM 없음(`verify.js`), 끊긴 위키링크·orphan·index 누락·repo 상대링크 0(`lint.js`, 35페이지 0 findings).
- 의미 검사(2026-06-21 1차 lint 이후 merge분 대조 — #652 schema-drift 감지(PR #664) · #651 claim-level salvage(PR #665)): **stale claim 0건**. 두 변경 모두 기존 위키 문장을 거짓으로 만들지 않음(claim 바인딩은 여전히 fail-closed가 원칙, schema 호환성 이슈 존재 서술도 유효) → '거짓 수정'이 아니라 '신규 동작 미수록'이라, 위키를 코드에 충실히 맞추기 위한 경량 coverage 추가로 처리.
- 추가한 coverage(신규 동작 반영):
  - #652: [[llm-provider-operation]]에 호출 실패 분류 단락 추가(`timeout`=다음 fallback / `schema_incompatible`=`isSchemaComplexityError`로 too-many-states 감지·fail-fast, 영구 vs 일시 오류 구분), `derived_from`에 `src/shared/llm/llm-errors.js` 추가.
  - #651: [[generator-quality]]에 claim-level salvage 한 문장 추가(resolved·allowed 지원 evidence가 있고 유일 blocker가 redundant `unknown_evidence_id`일 때만 advisory 강등, 그 외 fail-closed 유지), `derived_from`에 `claim-source-binding.js` 명시.
- 거짓 양성 회피(수정 안 함): [[reason-codes-and-failure-modes]]의 failure_class(provider/adapter/domain) 분류는 `schema_incompatible`(lastStatus 라벨)과 층위가 달라 불변. [[generator-editor]]의 "editor schema 특정 모델만 수용" 서술도 여전히 유효(존재 사실 서술).
- repo-level follow-up: 없음.
- 다음 ingest 제안(잔여): #661 timeout은 이번에 [[llm-provider-operation]]에 함께 반영됨(해소). 남은 후보 — #574 weekly 비용 실측 수치 반영, #658 장기 observability(`report:publish-reliability`).

## [2026-06-21] lint | 코드스멜 리팩터링 후 점검 (discovery 배럴 제거 · god-file Module 1 추출 · 중복 제거)

- 기계 검사: `verify.js` FAIL→OK, `lint.js` 1 finding→0. 삭제한 `src/discovery/index.js`로 끊긴 `derived_from`·repo 링크 1건이 유일한 발견.
- 의미 검사: 35페이지 중 2 drift 수정, 나머지 clean. 지배적 원인: `src/discovery/index.js` re-export 배럴 제거 + god-file 축소.
- 수정한 drift:
  - [[discovery]]: `src/discovery/index.js`(linked-evidence 8개 모듈을 `../shared/evidence/`에서 re-export하던 배럴)가 삭제됨. `derived_from`에서 제거하고, 본문 "index.js가 8개를 re-export" 주장을 "linked-evidence 본체는 [[shared]]의 `src/shared/evidence/`에 있고 discovery 코드(예: seed-evidence.js가 link-classifier를 직접 import)가 직접 소비, 배럴은 제거됨"으로 수정.
  - [[generator-publish]]: god-file `gemini-newsroom-newsletter.js` 약 4330→약 3,900줄(순수 helper 클러스터 24함수를 `orchestrator-reporter-normalize.js`로 분리). `orchestrator-*.js` 분리 서술 한 문장 추가.
- 거짓 양성 회피(수정 안 함): [[generator-publish]] line 26의 source-effectiveness/source-quality-diagnosis 진단 CLI 언급은 여전히 사실(파일 존재) → clean. 두 진단 파일의 byte-identical 10 helper를 `diagnostics-helpers.js`로 추출했으나 내부 helper라 위키 주장과 무관. discovery 술어/image-audit 중복 제거도 모두 내부 구현이라 stale claim 아님.
- repo-level follow-up: 없음.
- 다음 ingest 제안: ① `src/generator/publish/orchestrator-reporter-normalize.js`(reporter 출력 정규화·image provenance 복원·editor section 정규화 24함수)와 `src/generator/diagnostics/diagnostics-helpers.js`(진단 공용 10 helper) 신규 모듈 → [[generator-publish]] derived_from/커버 반영 검토, ② #574 weekly 비용 실측 수치(잔여).

## [2026-06-21] lint | #650 발행 상태 schema 단일화 5개 PR(#672~#676) merge 후 점검

- 기계 검사 통과: `verify.js`(frontmatter·derived_from 경로 존재·BOM 없음), `lint.js`(35페이지 0 findings).
- 의미 검사: 35페이지 중 **2 drift 수정**, 나머지 clean. 지배적 원인: PR1(#672)이 발행 상태 분류 로직을 신규 순수 모듈 `src/generator/publish/publication-state-schema.js`로 추출하고 `public-state-reconciliation.js`는 그것을 import해 I/O만 수행하도록 이전(`PUBLIC_STATES`/`RUN_MODES`/`RECONCILIATION_ACTIONS`/`classifyPublicState`/`resolvePublicStateFields`/`latestDiagnosticsOnly` 정의가 schema로 이동).
- 수정한 drift:
  - [[generator-publish]]: "`public-state-reconciliation.js`가 `PUBLIC_STATES`…를 **정의해**" → 이제 거짓(정의는 schema로 이동). "발행 상태 분류의 단일 진실원은 `publication-state-schema.js`(순수 로직), reconcile은 import해 디스크 구조·retention·index·archive I/O 수행"으로 수정 + `derived_from`에 `publication-state-schema.js` 추가.
  - [[reason-codes-and-failure-modes]]: `classifyLatestPublicState`는 reconcile에 wrapper로 여전히 존재(동작 불변)하나 분류 규칙 정의가 schema로 이동 → "분류 규칙 자체는 `publication-state-schema.js`의 `classifyPublicState`가 정의, reconcile이 I/O를 더해 호출" 한 절 추가 + `derived_from`에 schema 추가, `updated` 2026-06-21.
- 거짓 양성 회피(수정 안 함): PR2~#676의 publication_mode/homepage_visibility 어휘 단일화(소비자들이 `publication-mode.js` 정본 상수를 import)는 위키가 "어느 파일이 mode를 정의한다"고 주장하지 않아 stale claim 없음 → clean. [[reason-codes-and-failure-modes]]의 4개 상태·diagnostics-only 조건·`reconcilePublicState` 복구 동작 서술은 behavior-preserving이라 모두 유효.
- repo-level follow-up: 없음.
- 다음 ingest 제안: ① 신규 `publication-state-schema.js`(발행 상태 단일 진실원: 4 PUBLIC_STATES + run mode + artifact 정책 + 순수 `classifyPublicState`/`resolvePublicStateFields`, `requiresEditorReview`/`archiveSync` 1급 필드)를 [[state-stores]] 또는 신규 concept 페이지로 별도 ingest 검토, ② 잔여 — #574 weekly 비용 실측 수치, #658 장기 observability.

## [2026-06-21] lint | 재검증 + GitHub Wiki 발행 (repo-health-review 위임)

- 기계 검사 통과: `verify.js`(frontmatter·derived_from 경로 존재·BOM 없음), `lint.js`(35페이지 0 findings).
- 의미 검사: 35페이지 clean, **신규 drift 0**. 같은 날 #650 PR(#672~#676) merge 후 lint에서 [[generator-publish]]·[[reason-codes-and-failure-modes]] 2페이지를 이미 수정·반영했고, main 코드와 재대조 결과 두 페이지가 현재 schema 모듈(`publication-state-schema.js`의 `classifyPublicState`/`resolvePublicStateFields` 단일 진실원, reconcile은 I/O만)을 정확히 서술 → 잔여 drift 없음.
- 수정한 drift: 없음(이미 당일 반영 완료).
- 거짓 양성 회피: #650 후속 PR #678(`STATE_OUTPUT_CONTRACT`/`assertPublicStateOutput` 추가)은 아직 main 미merge라 위키가 언급하지 않는 것이 정상 — merge 후 후속 lint 대상.
- repo-level follow-up: 없음.
- 발행: 앞선 #672~#676 lint의 수정분이 GitHub Wiki 발행 대기 상태였음(auto-mode 분류기 차단). 사용자 승인으로 `node llm-wiki/sync-to-github-wiki.js` 실행해 발행.

## [2026-06-22] lint | #684(generationStatus 추출) merge 후 + GitHub Wiki 발행 (repo-health-review 위임)

- 기계 검사: `verify.js`·`lint.js` 통과(frontmatter·derived_from 경로·BOM·끊긴 링크·orphan·index, 35페이지 0 findings).
- 의미 검사: 32 콘텐츠 페이지 중 **1 drift 수정**, 나머지 clean. 지배적 원인: #655 god-file 분할 후속(#681/#682/#683 leaf 추출 + #684 generationStatus 추출)으로 orchestrator 줄수·모듈 목록이 stale.
- 수정한 drift:
  - [[generator-publish]] line20: god-file `gemini-newsroom-newsletter.js` "약 3,900줄"→"약 3,560줄"(실측 3,555). `orchestrator-*.js` 모듈 목록을 현재 9개(reporter-match·reporter-normalize·judge-helpers·repair-plan·section-locking·editor-retry-contract·completion·generation-status·shared-helpers)로 갱신 + 신규 `orchestrator-generation-status.js`(생성 등급 PASS/UNDERFILLED_NEEDS_FIX/NEEDS_FIX/QUALITY_NEEDS_FIX 결정 순수 분류기 `classifyGenerationStatus`, #655) 한 문장 추가. `updated` 2026-06-22.
- 거짓 양성 회피(수정 안 함): line22 "publish/generation status는 `publish-status.js`/`write-generation-status-output.js`가 만든다"는 status artifact 빌더 서술로 여전히 유효(generationStatus 등급 분류기 추출과 별개 개념). [[reason-codes-and-failure-modes]]·[[review-pr-publish-flow]]는 generationStatus 분류 추출과 무관(failure classification / PR 발행 흐름 서술)이라 clean. log.md의 과거 줄수 항목(line55)은 append-only 이력이라 미수정.
- repo-level follow-up: 없음.
- 다음 ingest 제안: 신규 `orchestrator-generation-status.js`는 [[generator-publish]] 커버로 충분(별도 페이지 불요). 잔여 — #574 weekly 비용 실측 수치.

## [2026-06-23] lint | #685~#691 + #694(run-state 분리) merge 후 + GitHub Wiki 발행 (repo-health-review 위임)

- 기계 검사: `verify.js`·`lint.js` 통과(frontmatter·derived_from 경로·BOM·끊긴 링크·orphan·index, 35페이지 0 findings).
- 의미 검사: 34 콘텐츠 페이지 중 **1 drift 수정**, 나머지 clean. 지배적 원인: #655 god-file 분할 후속(#685~#691 leaf 클러스터 6종 추출 + #694 generationRunState 싱글톤 분리)으로 orchestrator 줄수·모듈 목록이 stale.
- 수정한 drift:
  - [[generator-publish]] line20: god-file `gemini-newsroom-newsletter.js` "약 3,560줄"→"약 2,855줄"(실측 2,855). `orchestrator-*.js` 모듈 목록을 현재 14개로 갱신(신규 report-builders·selection-preflight·targeted-repair·artifact-writers 4개 추가) + 신규 `orchestrator-run-state.js`(reporter/editor/fact-check/quality 시도 전반 공유 가변 실행 상태 `generationRunState` 싱글톤, god-file 분리로 결합 로직 추가 추출을 여는 enabler, #655) 한 문장 추가. `updated` 2026-06-23.
- 거짓 양성 회피(수정 안 함): orchestrator 구조를 언급하는 wiki 페이지는 [[generator-publish]] 하나뿐(grep 확인). log.md 과거 줄수 항목은 append-only 이력이라 미수정. 나머지 33페이지는 이번 델타(publish orchestrator 영역)와 무관해 clean.
- repo-level follow-up: 없음.
- 다음 ingest 제안: 신규 `orchestrator-run-state.js`는 [[generator-publish]] 커버로 충분(별도 페이지 불요). #655 다음 슬라이스(`runQualityGateAndPersist` quality-gate runner 추출)가 진행되면 [[generator-publish]] 재대조 필요.

## [2026-06-23] lint | #695(quality-gate runner 추출) merge 후 + GitHub Wiki 발행 (repo-health-review 위임)

- 기계 검사: `verify.js`·`lint.js` 통과(frontmatter·derived_from·BOM·끊긴 링크·orphan·index, 35페이지 0 findings).
- 의미 검사: **1 drift 수정**(같은 세션 직전 lint가 예고한 재대조 대상), 나머지 clean. 원인: #695로 `runQualityGateAndPersist`가 main()에서 `orchestrator-quality-gate-runner.js`로 추출되어 god-file 줄수·모듈 목록 stale.
- 수정한 drift:
  - [[generator-publish]] line20: god-file "약 2,855줄"→"약 2,845줄"(실측 2,845). 신규 `orchestrator-quality-gate-runner.js`(품질 게이트 실행 `runQualityGateAndPersist`를 main()에서 분리, run-state enabler를 발판으로, attempt/repair/completion 세 경로 호출) 한 문장 추가 → orchestrator-* 모듈 15개. `updated` 2026-06-23.
- 거짓 양성 회피: orchestrator 구조 언급 wiki는 [[generator-publish]] 하나뿐(grep 확인). [[quality-gate-llm-handoff]]는 품질 판정 주체(LLM fact-checker) 서술이라 runner 추출과 무관·clean.
- repo-level follow-up: 없음.
- 다음 ingest 제안: #655 남은 슬라이스(EditorRetryOrchestrator / PublicationStateClassifier / writeJson 중앙화)가 진행되면 [[generator-publish]] 재대조.

## [2026-06-23] lint | #699(public-article judge 흐름 추출) merge 후 + GitHub Wiki 발행 (repo-health-review 위임)

- 기계 검사: `verify.js`·`lint.js` 통과(frontmatter·derived_from·BOM·끊긴 링크·orphan·index, 35페이지 0 findings).
- 의미 검사: **1 drift 수정**(직전 lint가 예고한 재대조 대상), 나머지 clean. 원인: #699로 editor public-article judge / semantic repair 비동기 흐름이 main()에서 `orchestrator-public-article-judge.js`로 추출되어 god-file 줄수·모듈 목록 stale.
- 수정한 drift:
  - [[generator-publish]] line20: god-file "약 2,845줄"→"약 2,676줄"(실측 2,676). 신규 `orchestrator-public-article-judge.js`(`validatePublicArticleJudgeOrRepair`: judge→차단 시 repair→재judge→상태 기록, run-state 결합 함수 callLlmJson·recordEditorSemanticStatus·validateEditor를 deps 주입) 한 문장 추가 → orchestrator-* 모듈 16개. `updated` 2026-06-23.
- 거짓 양성 회피: orchestrator 구조 언급 wiki는 [[generator-publish]] 하나뿐(grep 확인). [[quality-gate-llm-handoff]]는 품질 판정 주체(LLM fact-checker) 서술이라 judge 흐름 추출과 무관·clean. 같은 PR에서 정정한 orchestrator-judge-helpers 헤더 주석은 repo 추적 코드라 wiki 미반영(정본).
- repo-level follow-up: 없음.
- 다음 ingest 제안: #655 남은 슬라이스(main() editor 재시도 루프 / PublicationStateClassifier / writeJson 33곳 중앙화)가 진행되면 [[generator-publish]] 재대조.

## [2026-06-23] lint | #701(stage 시스템 프롬프트 추출) merge 후 + GitHub Wiki 발행 (issue-655 슬라이스 1, PR마다 lint)

- 기계 검사: `verify.js`·`lint.js` 통과(35페이지 0 findings).
- 의미 검사: **1 drift 수정**([[generator-publish]] 한정), 나머지 clean. 원인: #701로 reporter/editor/fact-check/repair/completion 7개 인라인 LLM 시스템 프롬프트가 main()에서 `orchestrator-stage-prompts.js` 빌더로 분리되어 god-file 줄수 stale.
- 수정한 drift: [[generator-publish]] line20 god-file "약 2,676줄"→"약 2,490줄"(실측 2,490) + 신규 `orchestrator-stage-prompts.js`(단계별 시스템 프롬프트 빌더 7개, prompt/policy 헬퍼 직접 import·실행값만 인자, byte-동등) 한 문장 추가. `updated` 2026-06-23.
- 거짓 양성 회피: 프롬프트 자체 내용은 불변(byte-동등)이라 [[quality-gate-llm-handoff]] 등 품질판정 서술 무관·clean.
- repo-level follow-up: 없음.
- 다음 ingest 제안: #655 남은 슬라이스(fact-check 후처리 dedupe / validate-runner+callLlmJson / status 빌더 / writer 클러스터 / editor-validation / repair-failure / terminal-failure / finalize-tail / publish-decision / runEditorStage)가 ≤1000까지 진행되면 [[generator-publish]] 재대조.

## [2026-06-23] lint | #702(status 빌더 추출) merge 후 + 발행 (issue-655 슬라이스, PR마다 lint)

- 기계 검사: verify·lint 통과(35페이지 0 findings).
- 의미 검사: 1 drift 수정([[generator-publish]] 한정). #702로 buildGenerationStatus·recordEditorSemanticStatus·editorSemanticStatusExtra·selectionStatusExtra 4개가 orchestrator-status-builders.js로 분리(byte-동등, deps 전부 import라 주입0, god-file re-export 유지).
- 수정: god-file "약 2,490줄"→"약 2,269줄"(실측 2,269) + 모듈목록에 status-builders 추가.
- 다음: #655 남은 슬라이스 진행 시 재대조.

## [2026-06-23] lint | #703(recovery/review-package writer 추출) merge 후 + 발행 (issue-655 슬라이스)

- 기계 검사 통과(35페이지 0 findings).
- 1 drift 수정([[generator-publish]]): #703로 writeRecoveryPrompt·writeSelectionDiagnosticsArtifact→orchestrator-recovery-writers.js, writeDateReviewPackage→orchestrator-review-package-writer.js 분리(byte-동등, 주입0, re-export/io-injection 유지). god-file "약 2,269줄"→"약 2,017줄" + 모듈목록 갱신.

## [2026-06-23] lint | #704(callLlmJson 계측+validate runner 추출) merge 후 + 발행 (issue-655 슬라이스)

- 기계 검사 통과(35페이지 0 findings). 1 drift([[generator-publish]]): callLlmJson→orchestrator-llm-instrumentation.js(이후 슬라이스가 import하는 seam), runNpmScript/runValidate/readSeedEvidencePackForDate/containsTodo→orchestrator-validate-runner.js. god-file "약 2,017줄"→"약 1,969줄".

## [2026-06-23] lint | #705(editor-validation 클러스터 추출) merge 후 + 발행 (issue-655 슬라이스)

- 기계 검사 통과. 1 drift([[generator-publish]]): validateEditor·validateOrRepairEditor·recordLastKnownValidEditor·buildBackgroundContextReport 등 7함수+publicArticleJudgeDeps→orchestrator-editor-validation.js(byte-동등, publicArticleJudgeDeps 신규모듈서 빌드·export, re-export 유지). god-file "약 1,969줄"→"약 1,837줄".

## [2026-06-23] lint | #706(repair-failure artifacts 추출) merge 후 + 발행 (issue-655 슬라이스)

- 기계 검사 통과. 1 drift([[generator-publish]]): writeReviewableRepairFailureArtifacts(207줄)→orchestrator-repair-failure-artifacts.js(byte-identical, clean importer, re-export 유지). god-file "약 1,837줄"→"약 1,635줄".

## [2026-06-23] lint | #707(terminal/image/failure 헬퍼 추출) merge 후 + 발행 (issue-655 슬라이스)

- 기계 검사 통과. 1 drift([[generator-publish]]): 7개 head/tail 헬퍼→3개 역할 모듈(terminal-contracts·image-warnings·terminal-failure, byte-identical, clean importer). god-file "약 1,635줄"→"약 1,446줄".

## [2026-06-23] lint | #708·#709(in-main finalize + publish-decision 블록 추출) merge 후 + 발행 (issue-655 슬라이스)

- 기계 검사 통과. 1 drift([[generator-publish]]): main() 내부 post-loop 결정론 블록 2개(finalizeDraftAfterAttempts→orchestrator-finalize.js, decidePublishReadinessAndWriteStatus→orchestrator-publish-decision.js, byte-identical, local 스레딩). god-file "약 1,446줄"→"약 1,275줄"(main() 890). top-level 함수는 전부 추출 완료, 잔여는 main() attempt-loop spine.

## [2026-06-23] lint | #710(in-loop editor stage 추출, sentinel) merge 후 + 발행

- 1 drift([[generator-publish]]): attempt 루프 editor stage→orchestrator-editor-stage.js(early-return을 reviewableReturn sentinel로, byte-identical). god-file "약 1,275줄"→"약 1,255줄".

## [2026-06-23] lint | #711(in-loop repair+completion passes 추출, #655 ≤1000 달성) merge 후 + 발행

- 기계 검사 통과. 1 drift([[generator-publish]]): attempt 루프 repair+completion 패스를 runRepairAndCompletionPasses로 추출(2 sentinel·20-local 스레딩, byte-identical). **god-file "약 1,255줄"→"약 944줄" — #655 thin-dispatcher 목표(≤1000) 달성, main() 564줄.** 세션 누적 2676→944, orchestrator-* 모듈 31개로 역할별 분리 완료.
- 다음 ingest 제안: #655 종료. main()은 이제 얇은 orchestration spine(setup→attempt loop[runEditorStage/fact-check/runRepairAndCompletionPasses]→finalizeDraftAfterAttempts→decidePublishReadinessAndWriteStatus→terminal routing).

## [2026-06-23] lint | routine(repo-health-review 위임): #697 allowlist·#650 schema·신규 #712 확인

- 기계 검사: verify.js·lint.js 통과(35페이지, 0 findings; frontmatter·derived_from·BOM·끊긴 위키링크·orphan·index 무결).
- 의미 검사: 35 clean / 0 drift. vault는 HEAD(#711)까지 이미 lint·발행됨 — 신규 코드 델타 없음.
- 점검 대상: [[reason-codes-and-failure-modes]]·[[generator-publish]]의 `publication-state-schema.js` 주장은 정확 — "단일 진실원" 정의 + reconcile만 importer로 명시하고, `validate-quality.js`·`publication-mode.js`가 아직 schema로 수렴 안 된 점을 over-claim하지 않음(#650 부분 구현 상태와 일치). #697 audit-path allowlist 추가는 [[generator-render]]의 "publish PR commit allowlist" 서술과 모순 없음(exactCatalog 내용을 열거하지 않으므로 stale 주장 미발생).
- 수정한 drift: 없음.
- repo-level follow-up: 없음.
- 다음 ingest 제안: #650 잔여 consolidation(`validate-quality.js`·`publication-mode.js`→schema) 진행 시 [[generator-publish]]의 "단일 진실원" 서술을 실제 consumer 목록으로 보강. 신규 #712(CI validate-site에 archive/public/url-parity 추가) merge 시 workflow 페이지 갱신.

## [2026-06-23] lint | #650(헬퍼 단일화)·#712(CI 검증기) merge 후 + 발행

- 기계 검사: verify.js·lint.js 통과(35페이지, 0 findings).
- 의미 검사: 34 clean / 1 drift. 지배적 원인: #712 CI 검증기 추가.
- 수정한 drift: [[github-workflows]] line 19 — validate-site.yml 구조 검증 목록이 8개로 열거돼 있어 #712로 추가된 `validate:archive`·`validate:public`·`validate:url-parity` 3개 누락. 세 검증기(committed state만 보는 blocking)와 `validate:quality` 제외 사유 한 문장 보강. updated 2026-06-20→2026-06-23. (직전 routine 항목이 예고한 "#712 merge 시 workflow 페이지 갱신" 이행.)
- clean 확인: #650 `isTrue`/`isFalse`→`value-coercion.js` 단일화는 wiki 드리프트 0 — 어느 페이지도 헬퍼 위치를 문서화하지 않음. [[generator-publish]] "단일 진실원" 서술은 schema 동작 미변경이라 정확(consumer-list 보강 제안은 #650이 over-build로 판정해 미수행 → 서술 갱신 불요).
- repo-level follow-up: 없음.
- 다음 ingest 제안: 없음(델타 narrow, 헬퍼/워크플로 국한).

## [2026-06-24] lint | #693/#700 editorial-plan 기능(PR #718·#720·#721) merge 후 + 발행

- 기계 검사: verify.js·lint.js 통과(35페이지, 0 findings; frontmatter·derived_from·BOM·끊긴 위키링크·orphan·index 무결).
- 의미 검사: 33 clean / 2 drift. 지배적 원인: #700 editorial-plan 신규 LLM 단계 + 전용 모델 그룹.
- 수정한 drift:
  - [[generator-publish]]: god-file "약 944줄"→"약 959줄"(editorial-plan main() 와이어링); orchestrator-* 모듈 목록에 `editorial-plan-stage` 추가; 단계별 시스템 프롬프트 빌더 "7개"→"8개"(editorialPlanSystemPrompt); best-effort editorial assessment & planning 단계 한 문단 추가(`buildEditorialPlanReport`, flag `NEWSROOM_EDITORIAL_PLAN_STAGE` 기본 OFF, coverage 권한 신호는 `editorFacingEditorialPlan`으로 strip하고 framing만 editor에 전달, 전용 `editorialPlan` 모델 그룹 라우팅). derived_from에 orchestrator-editorial-plan-stage.js·orchestrator-editor-stage.js 추가. updated 06-23→06-24.
  - [[llm-provider-operation]]: stage default model 목록에 `editorialPlan gemini-2.5-flash` 추가; 단계명 "editorial-plan"이 `/editor/` substring에 오매칭돼 editor의 비싼 gemini-3.5-flash를 물려받던 것을 #700이 전용 그룹으로 분리(model-policy·temperature·thinking 세 함수 모두 /editor/보다 먼저 가로챔, temp 0.20·thinking 1024 judge 재사용)한 서술 추가. updated 06-21→06-24.
- clean 확인: [[pipeline]] "LLM reporter → editor → fact-checker"는 editorial-plan이 기본 OFF·best-effort라 default 흐름 서술로 정확(false 아님). [[generator-reporter]] "prompt 가드레일 문자열(linked-evidence, source-extraction, section 계약)" 서술은 generic 예시라 신규 cameraHalEditorialVoicePrompt/editorialPlanPrompt 미열거가 stale 주장 아님.
- repo-level follow-up: 없음.
- 다음 ingest 제안: editorial-plan flag가 production ON으로 전환되면 [[pipeline]] 흐름에 editorial assessment 단계 추가, [[generator-reporter]]에 editorial voice/plan prompt 명시. #700 후속 슬라이스(coverage 권한 wiring: plan의 coverage_decision이 렌더 set 결정) 진행 시 [[deterministic-selection-vs-llm]]·[[generator-publish]]의 "어떤 기사를 main으로 낼지는 selection의 몫" 서술 갱신.

## [2026-06-26] lint | editorial-plan flag 제거 + 필수 fail-fast 전환 (#728)

- 기계 검사: verify.js·lint.js 통과(35페이지, 0 findings; frontmatter·derived_from·BOM·끊긴 위키링크·orphan·index 무결).
- 의미 검사: 33 clean / 2 drift. 지배적 원인: #728이 editorial-plan stage flag(`NEWSROOM_EDITORIAL_PLAN_STAGE`)를 제거하고 항상 실행되는 필수 fail-fast 단계로 바꿈(직전 #700 lint가 예고한 "production ON 전환" 후속이 도래).
- 수정한 drift:
  - [[generator-publish]]: editorial-plan stage 서술을 "best-effort·flag `NEWSROOM_EDITORIAL_PLAN_STAGE` 기본 OFF"에서 "toggle 없는 필수 단계, LLM 호출 실패/빈 결과 시 throw해서 editor·fact-check·quality 등 비싼 뒤 단계 전에 파이프라인 중단(#728, 비용 우선)"으로 갱신. editor=plan 전제 `cameraHalEditorialVoiceWithPlanPrompt()` / completion=full `cameraHalEditorialVoicePrompt()` voice 분리 추가. coverage strip(`editorFacingEditorialPlan`)·전용 `editorialPlan` 모델 그룹 라우팅은 #728로 안 바뀌어 그대로 유지. updated 06-24→06-26.
  - [[pipeline]]: 5번 단계 흐름을 "LLM reporter → editor → fact-checker"에서 "LLM reporter → editorial-plan → editor → fact-checker"로 갱신(editorial-plan을 실패 시 파이프라인을 멈추는 필수 안내 단계로 명시). derived_from에 `src/generator/publish/orchestrator-editorial-plan-stage.js` 추가. updated 06-19→06-26.
- clean 확인: [[llm-provider-operation]]의 editorialPlan 모델 그룹(`gemini-2.5-flash`, `NEWSROOM_EDITORIALPLAN_MODEL` 노브) 라우팅 서술은 stage flag와 무관(stage 토글만 제거, 모델 노브는 별개)이라 #728로 안 바뀜 — 정확. 나머지 페이지는 publish/select 흐름과 무관해 clean.
- repo-level follow-up: 없음(docs ACTION_VARIABLES.md·NEWSROOM_LLM_PROMPTS.md는 #728 PR에서 코드와 함께 갱신됨).
- 다음 ingest 제안: 없음(델타 한정 — #728 flag 제거 단일 변경).

## [2026-06-28] lint | 6/27~6/28 변경(#669 워크플로 rename·#654 fact-check confidence·#732·#734·#731·#733) merge 후 + 발행

- 기계 검사: 최초 verify.js·lint.js에서 #669 워크플로 rename으로 derived_from broken-ref 5건 발견 → 수정 후 재실행 둘 다 통과(35페이지, 0 findings; frontmatter·derived_from·BOM·끊긴 위키링크·orphan·index 무결).
- 의미 검사: 페이지당 1 에이전트 fan-out(33페이지) + synthesis. 26 clean / 6 drift. 지배적 원인: #669 domain-first 워크플로 rename(파일명만 stale, cron·weekly·collect→discover→generate 행위 서술은 정확).
- 수정한 drift:
  - 워크플로 rename(#669) — [[github-workflows]]·[[review-pr-publish-flow]]·[[newsroom-workflow]]·[[agents-articles-content]]: derived_from·본문 링크·인라인 파일명을 새 이름으로 일괄 교체(`00-newsletters-auto-daily-pr.yml`→`newsletters-00-orchestrator.yml`, `01/02/03-newsletters-*`→`newsletters-01/02/03-*`, `validate-site.yml`→`site-01-validate.yml`, `pages-deploy.yml`→`site-02-deploy.yml`). [[github-workflows]]의 "`auto-daily` 파일명을 호환 위해 유지" 문장은 #669로 obsolete이라 제거. 새 파일명은 `ls .github/workflows/`와 각 파일 `name:` 필드로 직접 재확인.
  - [[quality-gate-llm-handoff]]: #654 fact-check `confidence` self-assessment 누락 보강(`unpublishable_articles` 각 항목에 high/medium/low, 그 외 `unspecified`; `newsletter-quality.js`의 `VERDICT_CONFIDENCE_LEVELS`/`normalizeVerdictConfidence`:569-576, set at :864). advisory라 boolean 게이트 불변임을 명시. updated 06-20→06-28.
  - [[newsletter-policy-json]]: `selectionScoringPolicy`(`mainArticleScoreThreshold: 42`, newsletter-policy.json:47-49) 키 누락 보강(2026-06-21 추가분, 페이지가 06-20이라 predate). updated 06-20→06-28.
  - [[newsroom-workflow]]: stage default 목록에 editorial-plan `gemini-2.5-flash`(env `NEWSROOM_EDITORIALPLAN_MODEL`, #700) 누락 보강. updated 06-20→06-28.
  - [[state-stores]]: reference-style `[agents-state]`(정의 없어 literal 렌더)를 위키링크 `[[agents-state]]`로 교정(기계 lint가 이중 대괄호 위키링크 형식만 봐 single-bracket reference-style을 미검출했던 끊긴 교차참조; verdict는 clean이었으나 finding 동반). updated 06-19→06-28.
- clean 확인: [[collector]]·[[discovery]]는 #734(ASB 카메라 CVE 추출)가 현재 derived_from 밖이라 clean — 신규 코드라 드리프트가 아니라 미커버. [[llm-provider-operation]]의 editorialPlan 모델 그룹 서술은 정확(이미 06-24 반영).
- repo-level follow-up: `docs/NEWSROOM_WORKFLOW.md` 본문이 editorial-plan stage default를 누락(원본 doc stale, [[newsroom-workflow]] 기존 note 유지). wiki는 코드 정본 따라 보강만 함.
- 다음 ingest 제안:
  - #734 Android Security Bulletin 카메라 RAW/image-codec CVE 추출(collect/discovery, AOSP source-path 게이트) — 전용 wiki 커버리지 없음. gap-audit 메모리가 지적한 카메라-CVE 갭의 실제 구현이라 독자가 찾을 영역.
  - #731/#733 historical newsletter 이미지 처리(`validate-external-images.js`의 strictTargetDates live-validation 분기, dead isocpp.org→local fallback provenance) — [[generator-validate]]에 live-vs-historical 구분 명시.
  - editorial-plan stage(#700/#728, 필수 fail-fast, 전용 모델 그룹)는 pipeline·generator-publish·llm-provider-operation에 산재 — 단일 entity/concept 페이지로 consolidate.
  - #725 desk-review coverage(PR #737, 진행 중·미머지) merge 시 [[generator-publish]]·[[generator-reporter]]에 judge desk 4축(desk_target_explanation/layer_distinction/source_limitations/subject_attribution)·repair 교정 반영.

## [2026-07-02] lint | #725 desk-review merge 반영 (repo-health-review review #10 연계)

- 기계 검사: verify OK, lint 44 pages findings 0(소스 커버리지 Check 5 포함 통과).
- 의미 검사: delta=2026-06-28 이후(#725 PR #737 merge 4da2c93, #654 PR #740, 소스 커버리지 스펙 문서). 1 drift 수정(06-28 log가 예고한 #725 merge 후속 해소).
- 수정한 drift:
  - [[generator-reporter]]: `newsletter-prompts.js` public-article judge 프롬프트의 desk-review 4축(desk_target_explanation/layer_distinction/source_limitations/subject_attribution, advisory·severity P3·비차단, 근거 부족 시 보수적 통과) 반영. updated 06-28→07-02.
  - [[generator-publish]]: `orchestrator-public-article-judge.js`의 desk advisory 배선 반영 — **비차단은 `orchestrator-judge-helpers.js`에서 issue field가 `desk_*`이면 차단 목록에서 제외하는 코드 불변식**(severity 라벨 비의존), desk-only repair 실패는 발행 안 막고 원본 editor 반환, 잔여는 `editor_desk_advisory`로 surface. updated 06-28→07-02.
- repo-level follow-up: 없음(코드 정본 따라 wiki 보강만).
- 다음 ingest 제안:
  - #744(신규, 2026-07-02 gap-audit 파생): candidate classifier가 ISP 드라이버명(atomisp/rkisp1)을 카메라로 미인식해 generic_tech_watchlist로 강등 — `aosp-camera-scope.js` DRIVER_PATTERNS. [[shared-domain]] 커버 대상.
  - #738 재범위화(release 수집→patchwork.libcamera.org patch-review 커버리지, gap-audit 실증) merge 시 [[shared-collect]]에 libcamera 소스 채널(릴리스 vs patch-review) 구분 반영.

## [2026-07-04] lint | #738 병합(PR #745, 8af2597) 반영 (repo-health-review review #11 연계)

- 기계 검사: verify OK, lint 44 pages findings 0(소스 커버리지 Check 5 포함 통과 — 신규 `raspberrypi-libcamera-releases.js`가 [[shared-collect]] derived_from `src/shared/collect/` prefix로 이미 커버).
- 의미 검사: delta=2026-07-02 lint 이후(#738 구현·병합 465f5f0/8af2597만; 그 외 커밋 없음). 1 drift 수정.
- **직전(07-02) log의 "다음 ingest 제안" #738 항목이 오도됨을 정정**: 그 항목은 #738을 patchwork.libcamera.org patch-review 커버리지로 예고했으나, 실제 병합은 **Raspberry Pi 다운스트림 릴리스 소스 + curated-source 폴백 억제**로 확정됨(라이브 확인이 patch-review 방향을 교정 — upstream git.libcamera.org 403·libcamera-devel 릴리스 0건, 놓친 `v0.7.1+rpt20260609`는 RPi GitHub Releases였음). patchwork patch-review는 범위 밖 follow-up(고노이즈·#744 ISP 필터 선행)으로 남음.
- 수정한 drift:
  - [[shared-collect]]: #738 신규 코드 반영 — ①followed-source 리졸버 레지스트리([followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js), `source.id` 기준 OCP 디스패치, 등록 `android-security-bulletin`·`libcamera-release-announcements`·신규 `raspberrypi-libcamera-releases`) 프로세 서술 추가, ②신규 파서 [raspberrypi-libcamera-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/raspberrypi-libcamera-releases.js)(`releases.atom` 파싱, `pios/`·`upstream/` packaging 태그 제외)를 구성 파일 목록+프로세에 추가, ③**폴백 억제 계약** `shouldSuppressGenericFallback`(followed-resolver 소스는 큐레이션 추출이 비면 "신호 없음"이므로 제너릭 `parseRss`/`parseHtmlPage` 폴백 차단, `collect-news-candidates.js:1382` — pipermail/bulletin 나비링크를 후보로 만들던 origin 제거) 명시. updated 06-28→07-04.
- repo-level follow-up: 없음(코드 정본 따라 wiki 보강만).
- 다음 ingest 제안:
  - #744(2026-07-02 gap-audit 파생, 여전히 OPEN·미머지): candidate classifier가 ISP 드라이버명(atomisp/rkisp1)을 카메라로 미인식해 강등 — `aosp-camera-scope.js` DRIVER_PATTERNS/CAMERA_IMPACT_PATTERNS의 `\bISP\b` 단어경계가 복합 드라이버명 미매칭. merge 시 [[shared-domain]] 반영(현재는 미머지라 드리프트 아닌 미커버).

## [2026-07-04] ingest | 공개 사이트 프레젠테이션 층 신규 entity ([[public-site-surface]])

- 갭 확인: 기존 wiki는 newsroom **생성** 파이프라인을 촘촘히 커버하나, GitHub Pages가 **서빙하는 정적 표면**(손수 관리 `index.html`·`articles/archive.html`, 공유 `articles/css/styles.css`, 클라이언트 JS, `assemble-site.js` 조립)과 그 **프레젠테이션 계약**을 서술한 페이지가 없었음. `styles.css`·`homepage-archive.test.js`·`assemble-site.js`는 기존 페이지의 파일 목록에만 나열될 뿐 산문 커버 0(grep 확인). log의 과거 "다음 ingest 제안"에도 이 영역은 한 번도 등장하지 않음.
- 신규 [[public-site-surface]](entity) 작성: 서빙 3종 페이지(정적 홈/아카이브 + 생성 이슈)가 공유 CSS 하나를 링크해 CSS 변경이 전 페이지에 일관 반영되는 구조, 공유 토큰 스타일시트, 미사용 `hero-override.css`(서빙 HTML 미링크·README만), 클라이언트 JS(archive 필터/정렬/URL canonical·헤더 mount), `_site/` 평탄화 조립(URL parity)을 서술.
- **핵심 비자명 사실**: 프레젠테이션이 결정론 테스트로 잠긴 계약임 — `homepage-archive.test.js`가 `styles.css`의 셀렉터 포맷·특정 선언·기하값·초록 액센트(홈 hero 그라디언트, 페이지 초록 radial, issue hero glow, 마스코트 drop-shadow)를 리터럴 assert하고 `index.html` 마크업도 고정; `validate-site.js`가 HTML 계약(fetch 경로·`data-*` hook·nav 라벨·이슈 페이지 필수 클래스·anchor 균형) 강제. 디자인 변경은 테스트 동반 수정 필요(게이트 약화 아님).
- 계기: DESIGN.md 기준 UI 정렬 작업(PR #747, 공유 CSS 웜 크림 캔버스 증분)에서 이 계약 구조를 실측·확인. 후속은 이슈 #748~#751.
- index.md Entities에 등재, `updated` 06-28→07-04. 기계 검사(verify/lint)로 derived_from 경로·BOM·orphan·index 커버·끊긴 위키링크 확인.
- 다음 ingest 제안: `assemble-site.js`의 정확한 copy 매핑·commit allowlist를 [[generator-publish]]와 교차 보강 검토; 미사용 `hero-override.css` 제거(이슈 #750) 반영 시 이 페이지 갱신.

## [2026-07-04] lint | #744(ISP 드라이버명 분류) merge 후 vault 점검 + GitHub Wiki 발행

- 기계 검사: verify.js·lint.js 통과(45페이지, 0 findings; frontmatter·derived_from 경로·BOM·끊긴 위키링크·orphan·index 커버·소스 커버리지 Check 5 무결). 같은 날 신규 [[public-site-surface]] ingest 포함.
- 의미 검사: delta = 직전 lint(#738, `8af2597`) 이후 main 병합분 = **#744 하나뿐**(5cfcaee/741aac4, `aosp-camera-scope.js` +8줄 + 테스트). 44 clean / 1 coverage-add(거짓 수정 아님, 직전 #738 log가 예고한 "merge 시 [[shared-domain]] 반영" 이행).
- 반영한 신규 동작 coverage:
  - [[shared-domain]]: `DRIVER_PATTERNS`에 vendor 카메라/ISP 드라이버 모듈명(`atomisp`·`rkisp\d*`·`camss`·`mtk-isp`·`mtk-cam`) 추가(#744) 반영. `\bISP\b`가 `atomisp`/`rkisp1` 토큰 내부 ISP를 놓쳐 짧은 lore 패치 제목이 `generic_tech_watchlist`로 강등되던 것을, driver 이름 자체를 카메라 근거로 인정해 `camera_driver_image_pipeline`로 분류하도록 교정(선정 점수·게이트 불변). updated 06-28→07-04.
- 거짓 양성 회피(수정 안 함): grep으로 classifier/camera-core 언급 9페이지 확인했으나 [[shared-domain]] 외에는 `DRIVER_PATTERNS`나 ISP 제외를 주장하는 페이지 없음 → stale claim 아님. 신규 [[public-site-surface]]는 이번 세션 작성분이라 코드와 일치(`homepage-archive.test.js`/`validate-site.js` 실측).
- repo-level follow-up: 없음(#744가 코드·테스트 함께 병합).
- 다음 ingest 제안: #748~#751(DESIGN.md UI 후속 증분·렌더러 시맨틱·hero-override 제거·모바일 hero) merge 시 [[public-site-surface]]·[[generator-render]] 재대조.

## [2026-07-06] lint | #755(patchwork 소스) merge 후 + #750/#754 드리프트 반영 + GitHub Wiki 발행

- 기계 검사: verify.js·lint.js가 [[public-site-surface]]의 삭제된 `articles/css/hero-override.css` 참조를 FAIL/broken-repo-link 2건으로 검출(#750 제거분 미반영) → 수정 후 재실행 둘 다 통과.
- 의미 검사: delta = 직전 lint(2026-07-04, #744) 이후 main 병합분(#750 CSS 위생·#752 배포 분할·#739 recall PR #754·#755 patchwork PR #757). 3 drift 수정 / 나머지 clean. 지배적 원인 = 최근 merge 반영 지연.
- 수정한 drift:
  - [[public-site-surface]]: `hero-override.css`가 #750(PR #753)에서 제거됐으므로 derived_from·본문·구성파일에서 삭제하고 "서빙 CSS는 `styles.css` 하나뿐"으로 갱신(직전 07-04 ingest log가 예고한 후속). updated 07-04→07-06.
  - [[shared-domain]]: `DRIVER_PATTERNS`에 `uvcvideo`(USB Video Class webcam)·`vidioc_[a-z]`(V4L2 `VIDIOC_*` userspace ioctl) recall 패턴 추가(#739 recall, PR #754) 반영. 분류만 확장·선정 점수/게이트 불변. updated 07-04→07-06.
  - [[shared-collect]]: followed-source 리졸버 레지스트리에 `patchwork-libcamera-patches`(patchwork.libcamera.org REST API JSON→patch별 실제 date로 dated 후보, `project_mailing_list_source` cross-check 경로, summary에 카메라 키워드 미주입으로 `technicalDepth`가 patch 제목-주도→실질 카메라 패치만 main 승급·dev churn은 watch) 추가로 3→4개. 구성파일 목록도 갱신(#755, PR #757). updated 07-04→07-06.
- repo-level follow-up: 없음(세 변경 모두 코드·테스트와 함께 병합됨, wiki 반영 지연이 유일 원인).
- 다음 ingest 제안: #741(위클리 incremental run이 미커밋 `editor-draft.json`을 최종 상태로 미갱신) 처리 시 [[generator-publish]] 재대조; #748~#751(UI 후속 증분) 여전히 대기.

## [2026-07-07] ingest+lint | #724 coverage 권한 wiring merge(PR #766) + GitHub Wiki 발행

- 기계 검사: verify.js·lint.js 둘 다 통과(46페이지, 0 findings; frontmatter·derived_from 경로·BOM·끊긴 위키링크·orphan·index 커버·소스 커버리지 Check 5 무결). 신규 페이지 [[coverage-authority]] 1개 추가로 45→46페이지. 신규 `src/generator/select/coverage-reconciliation.js`는 [[generator-select]] derived_from 디렉터리 prefix로 커버.
- 의미 검사: delta = #724 merge(PR #766, main `8d0c923`, 2026-07-07). editorial-plan `coverage_decision`을 결정론 재조정 스테이지 경유로 main-set에 반영, `NEWSROOM_LLM_COVERAGE_AUTHORITY`(default OFF) 뒤. 2 drift 수정 + 1 신규 페이지. 지배적 원인 = 발행안전 경계 재정의(24-06/24 log가 예고한 "#700 후속 coverage 권한 wiring" 도래).
- 신규 페이지: [[coverage-authority]](concept) — 경계 재정의(자격은 결정론·등급 재배치만 LLM)·재조정 3불변식(승급 자격 가드/cap clamp[emit은 editorial_priority 순서 보존]/발행 floor backfill)·배선(pristine `primary_selected_articles` baseline·ON-only 변형·publish_ready 단조 하향·`coverage-reconciliation.json` 기록)·플래그·**재개 가능한 롤아웃 상태**(현재 OFF; 잔여=워크플로에 플래그 배선→프로덕션 A/B ≥2주기→승인 후 flip default ON; Phase 2=참고섹션 위임). 정본 스펙/계획 링크 포함.
- 수정한 drift:
  - [[deterministic-selection-vs-llm]]: 절대 원칙 "main 선정은 전부 결정론"을 "기본(default OFF) 동작에서 결정론"으로 좁히고 #724 게이트 경계 재정의 문단 + [[coverage-authority]] 링크 추가. derived_from에 `coverage-reconciliation.js` 추가, updated 06-19→07-07.
  - [[generator-publish]]: coverage_decision이 `editorFacingEditorialPlan`으로 stripped된다는 서술에, 게이트 ON에서 main()이 editorial-plan 뒤·editor 앞에 `reconcileCoverage`를 호출(pristine baseline·ON-only selected/capsule 교체·publish_ready 단조 하향 재계산·`coverage-reconciliation.json` 기록)하고 `editorialPlanCapsuleView`로 shortlisted view를 받는다는 사실 반영. updated 07-02→07-07.
  - [[generator-select]]: 신규 `reconcileCoverage` bullet + 구성 파일에 `coverage-reconciliation.js` 추가, "기본 동작에서 결정론" qualifier. updated 06-28→07-07.
  - [[Home]]: Concepts에 [[coverage-authority]] 한 줄 추가, deterministic 항목에 "(기본)" 표기.
- repo-level follow-up: 없음(코드·테스트·문서[src/AGENTS.md]가 PR #766에 함께 병합). #724 자체는 OPEN 유지 = A/B+flip 잔여(코드 아닌 운영).
- 다음 ingest 제안: #724 A/B로 default ON 승격 시 [[coverage-authority]]·[[deterministic-selection-vs-llm]]의 "현재 OFF" 서술 갱신; 워크플로에 `NEWSROOM_LLM_COVERAGE_AUTHORITY` 배선되면 [[github-workflows]] 재대조. #741·#748~#751 여전히 대기.

## [2026-07-08] lint | verify-only(delta 0, wiki 무변경) + superpowers 문서 정리

- 기계 검사: verify.js·lint.js 둘 다 통과(46페이지, 0 findings; frontmatter·derived_from·BOM·끊긴 링크·orphan·index·소스 커버리지 무결).
- 의미 검사: 직전 lint(2026-07-07 #724 ingest) 이후 main 병합 코드 0(HEAD `8d0c923` 동일) → 새 드리프트 없음. 구현 완료 superpowers 문서 5기능이 전부 이미 in-wiki임을 재확인 — #724=[[coverage-authority]], #725 desk-review 4축=[[generator-publish]]/[[generator-reporter]], #738 libcamera 릴리스 리졸버=[[shared-collect]], mailing-list patch eligibility=[[generator-select]]/[[shared-collect]], source-coverage=wiki 자체 lint 도구(Check 5, repo src 아님).
- wiki 수정: 없음(이미 최신, 동기화 불필요).
- repo 정리(참고, wiki 밖): CLOSED 이슈 5개 superpowers design/plan 문서를 repo에서 삭제(구현·wiki 반영 완료, 어떤 wiki 페이지도 미참조 확인 후). **⚠️ #724 문서 3종(design/plan/rollout)은 유지** — [[coverage-authority]]가 `docs/superpowers/specs/2026-07-07-issue-724-llm-coverage-authority-design.md`를 derived_from + repo-link로 참조하므로 #724 close 전 삭제 시 verify/lint FAIL. #724 close될 때 이 3종·derived_from·repo-link 동반 정리.
- 다음 ingest 제안: #724 A/B로 default ON 승격 시 [[coverage-authority]]·[[deterministic-selection-vs-llm]] "현재 OFF" 서술 갱신; `NEWSROOM_LLM_COVERAGE_AUTHORITY` 워크플로 배선되면 [[github-workflows]] 재대조.

## [2026-07-08] lint | #724 무조건화(플래그 제거) 드리프트 반영 + obsolete 문서 정리 + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings).
- 의미 검사: 직전 항목 예고와 달리 A/B→flip이 아니라 **#724가 무조건화(unconditional)로 shipped** — 사용자가 별도 세션에서 플래그 `NEWSROOM_LLM_COVERAGE_AUTHORITY`를 제거하고 coverage authority를 항상 켜지도록 만들어 main 머지(PR #769=`09329ef`; e3c8306 flag 제거·무조건화 + 50ba151 reporter 선택을 재조정 main-set에 재동기화·retry-idempotent). 5개 콘텐츠 페이지가 "default OFF/게이트/재개 가능 롤아웃"을 서술하던 드리프트를 코드(runtime-config에 플래그 0, reconcile 무조건 호출) 기준으로 수정.
- 수정한 drift:
  - [[coverage-authority]]: 전면 재작성 — 무조건 항상 실행·`syncReporterSelectionToMain` 재동기화 반영, "재개 가능한 롤아웃 상태"·플래그/OFF 섹션 삭제, derived_from에서 `runtime-config.js`(플래그 제거됨)·삭제된 design doc 제거, 정본 스펙/계획 repo-link 푸터 제거. updated 07-07→07-08.
  - [[deterministic-selection-vs-llm]]: "기본(default) 동작에서 결정론"→"main **자격**은 결정론, 봉투 안 등급 재배치는 LLM(무조건)". 플래그 OFF 문구 제거. updated 07-07→07-08.
  - [[generator-publish]]: "게이트 ON/OFF no-op"→reconcileCoverage 항상 호출 + reporter 재동기화(`syncReporterSelectionToMain`)·editorial-plan 항상 shortlisted. updated 07-07→07-08.
  - [[generator-select]]: "게이트된(default OFF)"→"무조건", 플래그 OFF 문구 제거. updated 07-07→07-08.
  - [[Home]]: coverage-authority 항목을 "무조건 shipped(PR #766 슬라이스→#769 무조건화)"로, deterministic "(기본)"→"자격은 결정론·등급 재배치는 LLM". updated 07-04→07-08.
- repo 정리(wiki 밖): 직전 항목이 "유지"했던 #724 문서 3종을 이번엔 삭제 — obsolete flag-gated design/plan(2026-07-07) + A/B rollout plan(2026-07-08)이 무조건화로 superseded되어 main에서 제거(`720f957`; wiki가 더는 미참조 확인 후). 앞선 5 구현문서 삭제(`c9d715b`)와 함께 origin push(`09329ef..720f957`). **docs/superpowers 디렉터리 비워짐.** **#724 CLOSED(completed)** — 무조건화로 목표 달성.
- repo-level follow-up: 없음.
- 다음 ingest 제안: 없음(coverage 권한 무조건화 반영 완료). 참고자료 위임(reference_only vs exclude)은 미착수 별도 범위로 남음.

## [2026-07-09] lint | Camera SW Newsroom 공개 사이트 리디자인 드리프트 반영 + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings).
- 의미 검사: 직전 lint(2026-07-08) 이후 main 병합 = **Camera SW Newsroom 공개 사이트 리디자인 7 PR(#770–776, `b0efd3c`→`de93b3a`)**. 콘텐츠 페이지 대조 결과 드리프트는 [[public-site-surface]] 1곳에 집중 — generator-render/generator-publish/pipeline/overview/weekly-newsletter-model은 clean(데이터 파이프라인·weekly 모델·이미지 리졸버·SEO는 불변, 프레젠테이션 층만 변경). `public-structure.js` 발행 계약 마커 변경(latest-card/archive-list→featured-card/latest-grid)은 wiki 산문에 미기재라 드리프트 아님.
- 수정한 drift([[public-site-surface]], updated 07-06→07-09):
  - 홈페이지 섹션 서술: "hero+featured headline+latest+archive preview"→**featured 히어로 + "최신 소식" 그리드(토픽 chip 필터·정렬, 이미지-포워드 카드)**. 구 latest-card/archive-preview/headline-card 제거 명시.
  - **CSS 계약: "초록 액센트" + 구 예시(hero 초록 그라디언트 `#0c9650/#08783a`·초록 radial `rgba(24,128,56,*)`·마스코트 shadow·mobileHero) → 단일 blue `#0066cc` + 현재 잠긴 값**(blue radial `rgba(0,102,204,0.09)`·issue glow `rgba(0,102,204,0.12)`·archive 3col@1000px·featured-hero·이슈 wrap 760px·단일 컬럼 히어로). ※초록→블루 자체는 #748(2026-07-06 shipped)이나 직전 lint들이 #724만 봐서 누적됐던 드리프트를 이번에 함께 정리.
  - `renderArchiveCard` = 이미지-포워드 카드로 서술, 홈/아카이브 그리드 공유 명시.
  - 신규 "디자인 언어(Camera SW Newsroom)" 섹션 추가: Pretendard·blue·flat·Newsroom 헤더(HALley-logo+워드마크)+3-컬럼 푸터·이슈 760px 마스코트 없는 히어로. 이슈 레이아웃은 **렌더러만 변경**(기존 발행 페이지는 다음 주간 생성 때 재렌더)임을 명시.
- repo-level follow-up: 없음.
- 다음 ingest 제안: 없음. (참고: newsletter-renderer.js의 `homepageHeaderHtml`/`siteFooterHtml` 공유 chrome은 [[generator-render]] 소관이나 산문 미기재 — 필요 시 후속 ingest.)

## [2026-07-10] lint | PR #778 weekly 재렌더 반영(repo-health-review 감지 드리프트 1건) + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings).
- 의미 검사: 직전 lint(2026-07-09) 이후 main 병합 = **PR #778(`64aa4bd`, weekly 10개 재렌더)** 하나뿐 — 생성 artifact 전용, 코드 델타 0. 드리프트는 [[public-site-surface]] 1건(repo-health-review 2026-07-10이 감지, 사용자 승인 후 수정).
- 수정한 drift:
  - [[public-site-surface]]: "이슈 레이아웃은 렌더러만 변경 → 기존 발행 페이지는 다음 주간 생성 때 재렌더"가 stale — PR #778(2026-07-09)이 weekly 10개(`2026-W19`~`2026-W28`) 페이지를 새 레이아웃으로 벌크 재렌더 발행했고, 구 레이아웃 잔존은 커밋 소스(`issue.json`)가 없어 재렌더 불가한 레거시 daily 27개뿐(#777 close로 아카이브 유지 확정)으로 갱신. updated 07-09→07-10.
- repo-level follow-up: 없음(artifact 변경이라 코드·문서 원본 무관).
- 다음 ingest 제안: 없음.

## [2026-07-10] lint | PR #779–784 newsroom handoff 재정렬 반영(repo-health-review 감지 드리프트 3건) + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings).
- 의미 검사: 직전 lint(2026-07-10 오전, PR #778) 이후 main 병합 = **handoff 재정렬 PR #779–784(`64aa4bd`→`ef3915a`)** — 풀블리드 순백 셸(#779)·한글 nav(#780)·홈/아카이브 정렬(#781/#782)·이슈 평문 흐름 렌더러(#783)·weekly 10 재렌더+DESIGN.md sync(#784). 델타 파생 3페이지 병렬 대조 = [[generator-render]] clean · [[generator-validate]] clean · [[public-site-surface]] drift 3건(repo-health-review 2026-07-10 저녁 감지, 사용자 승인 후 수정).
- 수정한 drift:
  - [[public-site-surface]]: ①nav 라벨 Home/Archive/GitHub(3곳) → 홈/아카이브/GitHub(PR #780; `site-header.js:5-6`·`validate-site.js` `siteHeaderExpectedLabels` 실측) ②CSS 계약 예시의 페이지 배경 blue radial `rgba(0,102,204,0.09)` → 순백 `#ffffff` 풀블리드(`styles.css` `.homepage,.newsletter-issue-page`; 0.09 값은 styles.css에 grep 0건) ③issue hero glow `rgba(0,102,204,0.12)` → 장식 glow 없는 평문(`homepage-archive.test.js`가 `.issue-hero::before` 부재를 assert; 0.12 잔존은 죽은 레거시 `.site-hero::before`뿐). 겸하여 디자인 언어 문단에 #779–784 마무리(풀블리드 셸·이슈 평문 흐름: 아웃라인 번호+카테고리 눈썹·하단 내비)·푸터 리소스 노트·weekly 재렌더 최종본=PR #784를 반영. updated 07-10(동일 날짜 유지).
- repo-level follow-up: 없음(코드·테스트가 각 PR에 함께 병합됨, wiki 반영 지연이 유일 원인).
- 다음 ingest 제안: 없음.

## [2026-07-11] lint | 전수(43페이지) fan-out 대조 — 누적 드리프트 7페이지 수정 + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings).
- 의미 검사: 델타 스코프가 아니라 **전 콘텐츠 페이지 43개를 페이지당 1 에이전트로 병렬 대조**(Workflow fan-out + 종합 1). 36 clean / 7 drift. 지배적 원인 = 과거 델타 스코프 lint가 놓친 누적 드리프트(#724 슬라이스 여파·테스트 파일 목록 미갱신·인용 라인 이동). 2026-07-09/10 리디자인 PR(#770–784)의 신규 드리프트는 0(직전 lint가 이미 정리, [[public-site-surface]]·[[generator-render]] clean 재확인).
- 수정한 drift(수정 전 값 전부 직접 grep/read 재검증):
  - [[generator-publish]]: ①존재하지 않는 심볼 `editorialPlanCapsuleView` → 실제 메커니즘 `capsuleInputFromReport(articleCapsuleReport, 'shortlisted')`(orchestrator-editorial-plan-stage.js:47) ②god-file 줄수 약 959→약 980(실측 982줄; 에이전트 보고 1015는 오측정이라 직접 재측정으로 교정) ③orchestrator-* 열거의 `finalize` 중복 제거(실파일 1개) ④"selected capsule마다"→"shortlisted capsule마다".
  - [[pipeline]]: editorial-plan "선택된 기사마다" → shortlisted(selected+reserve) capsule view + coverage 등급([[coverage-authority]] 결정론 재조정의 입력, #724) 반영.
  - [[newsroom-workflow]]: 기본 fallback 단일 `gemini-2.5-flash-lite` → 2단 체인 `gemini-2.5-flash`→`gemini-2.5-flash-lite`(runtime-config.js:18 `DEFAULT_LLM_FALLBACK_MODELS`). 원본 doc 237행 stale 명시(코드 정본).
  - [[shared-common]]: quality-gate-policy.js는 threshold 로더가 아니라 content-quality 정규식·상수(`SCOPE_SCORE_FIELDS`·`TOPIC_TIER_BUCKETS` 등) 제공 — 실제 threshold는 newsletter-policy.js `getQualityGatePolicy`가 로드.
  - [[generator-test]]: contract 목록에 coverage-reconciliation·coverage-reporter-sync 2건 추가(#724 슬라이스, 계 28), unit 하위 열거에 llm-response 추가.
  - [[shared-test]]: 목록에 site-02-deploy-workflow(#752)·patchwork-libcamera-patches(#755)·raspberrypi-libcamera-releases(#738) 3건 추가.
  - [[generator-validate]]: CLAUDE.md 인용 라인 41→52(Karpathy 절 삽입으로 밀림).
- 페이지 간 모순 해소: editorial-plan capsule view 서술을 3페이지([[pipeline]]·[[generator-publish]]·[[coverage-authority]]) 중 검증된 [[coverage-authority]] 서술로 정렬; fallback 체인 서술을 [[llm-provider-operation]]과 정렬.
- repo-level follow-up(wiki는 원본 미수정): ①CLAUDE.md 83행이 제거된 `NEWSROOM_LLM_COVERAGE_AUTHORITY`(default OFF)를 여전히 서술(코드 grep 0건, e3c8306에서 제거됨) ②AGENTS.md 10행 이미지 fallback 경로가 `assets/images/fallback/`로 축약 표기(실경로 `articles/assets/images/fallback/`; 이를 인용한 [[publish-safety-contract]]·[[agents-root]]는 원본과 동일 표기라 wiki 단독 드리프트 아님) ③docs/NEWSROOM_WORKFLOW.md 237행 기본 fallback 단일 표기 stale(종합 에이전트가 thinking budget 등 추가 stale 가능성도 보고 — 미검증, docs 정리 시 재확인).
- 다음 ingest 제안: 없음.

## [2026-07-13] lint | 위클리 델타(PR #787–791, HEAD 64db247) 반영 — 드리프트 1 + 커버리지 1 수정 + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings; BOM·frontmatter·derived_from·끊긴링크·orphan 무결).
- 의미 검사: 델타 스코프(마지막 전수 lint 2026-07-11 이후 PR #787–791 + 초록 HALley 복원). src 코드 델타는 newsletter-renderer.js·weekly-newsletter-output.js뿐 → 이를 인용하는 3페이지 대조. 2 clean / 1 drift / 1 커버리지 보강.
  - [[weekly-newsletter-model]]: clean — tags/topic 유도 출처를 애초에 주장하지 않아 false claim 없음(신규 `weeklyTopicTags`는 [[generator-render]]에 반영).
- 수정한 drift(수정 전 값 직접 diff/read 재검증):
  - [[public-site-surface]]: 디자인 언어 문단의 "handoff 재정렬 PR #779–784 …으로 마무리" stale → PR #787–791(2026-07-12)이 이어짐을 반영(초록 HALley 마스코트 복원=#785 파랑 리컬러 되돌림·파일명·blue 액센트 `#0066cc`는 불변, featured fallback 중앙 브랜드 그래픽 `.featured-img.is-brand`, 아카이브 1페이지 page size 12, 페이지 전환 슬라이드-업). updated 07-10→07-13.
- 커버리지 보강(incomplete-coverage, false claim 아님):
  - [[generator-render]]: 신규 export `weeklyTopicTags`(newsletter-renderer.js) — 주 기사 relevance bucket→아카이브/홈 카드 topic 태그·kicker(`BUCKET_TOPIC_TAGS`, lead=`tags[0]`), weekly-newsletter-output.js가 `editor.tags` 대신 소비. updated 06-28→07-13.
- repo-level follow-up 정리: 직전(2026-07-11) 항목 ①"CLAUDE.md 83행 stale 플래그"는 **repo 드리프트 아님으로 종결** — CLAUDE.md는 gitignored(.gitignore:23 `/CLAUDE.md`) 로컬 전용이고 추적 정본 src/AGENTS.md:45가 이미 "flag 없이 항상 켜짐(unconditional)"으로 정확(git grep으로 플래그 추적파일 0건 재확인). 저장소 조치 불필요.
- repo-health 파생 이슈: #792(벤더 ISP 어휘 드리프트 — aosp-camera-scope.js↔selection-candidate-scoring.js) 생성. wiki 무관(코드 이슈).
- 다음 ingest 제안: [[weekly-newsletter-model]]에 archive/home 카드 topic·kicker 유도(`weeklyTopicTags`) 소비 서술 추가 여부(현재 [[generator-render]]에만 있음) — 선택.

## [2026-07-14] lint | #794/#795/#796/#797 selection dedup + scope 반영 — 4페이지 커버리지 갱신 + 뉴스레터 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings; BOM·frontmatter·derived_from·끊긴링크·orphan 무결).
- 의미 검사: 스코프=방금 머지된 #796(patchwork 시리즈 dedup + 비카메라 scope 분리)·#797(seriesId normalizeCandidate whitelist)·근접방어 #794. 관련 4페이지를 머지된 현재 코드로 직접 대조·갱신(두 축 모두 코드에만 있던 한계=문서 공백을 메움). 나머지 42페이지는 이 델타에 무영향.
- 갱신한 페이지(수정 전 현재 코드로 재검증):
  - [[shared-common]]: `article-groups.js` 산문 부재 해소 — generic `seriesKey`/`seriesPatchNumber`가 lore(message-id base+patch#)와 patchwork(수집기가 실은 REST `seriesId`+제목 `x/N`) 시리즈를 모두 커버, `candidatesAreDuplicate`/`shouldPreferDuplicateCandidate`/`fallbackGroupKey`가 소비해 시리즈를 최저 patch# 대표 1개로 collapse. #795 이전 `loreSeriesKey`는 lore 전용이라 patchwork 조각이 도배됐다. updated 07-11→07-14.
  - [[shared-domain]]: `DRIVER_PATTERNS` precision 위험 문서화 — `STRONG_CAMERA_DRIVER_PATTERNS`(벤더 카메라/ISP 드라이버명·image sensor·CSI-2·libcamera=무조건 근거) vs `SHARED_MEDIA_API_PATTERNS`(V4L2·vidioc_·media controller·DMA-BUF=문맥게이트) 분리, `driverEvidenceTerms`가 "비카메라 미디어 신호 AND 카메라 토큰 부재"면 SHARED 제외 → `media: meson: vdec`는 `generic_tech_watchlist`, rkisp/camss/uvcvideo/image sensor는 유지. STRONG은 #792 재사용 export. updated 07-06→07-14.
  - [[generator-select]]: 시리즈 collapse 그룹 키가 [[shared-common]] generic `seriesKey`에서 오며 lore+patchwork를 모두 커버함을 명시. updated 07-08→07-14.
  - [[shared-collect]]: `patchwork-libcamera-patches.js`가 REST patch의 series id를 `seriesId`로 실어 dedup에 넘김(patchwork는 URL·message-id로 시리즈를 못 묶어 REST series id가 유일 신호), +#797: `normalizeCandidate` field whitelist를 통과해야 candidates.json에 남음. updated 07-06→07-14.
- 프로덕션 실증: 2026-07-13 재생성(run 29267987040)에서 candidates.json에 seriesId 실림(RFC v7 software_isp 4조각 동일 seriesId) → 선정 5→3(조각 4개→대표 1개 collapse, 빈 슬롯에 RPi libcamera release 별개 기사) → publish_ready(quality 94, fact-check PASS). #794·#795(#796)·#797 머지, PR #793 발행(main 2fcb729, Site 02 Pages 배포 success).
- 프로세스 교훈(wiki 무관): #796 dedup 단위테스트는 raw 후보에 seriesId가 있어 통과했으나 collect-time `normalizeCandidate` whitelist가 필드를 떨궈 프로덕션 미작동 → #797로 발견·수정. "단위 통과 ≠ 프로덕션 동작", collector→normalize→소비 end-to-end 테스트 필요.
- repo-level follow-up(wiki는 원본 미수정): 직전 항목 유지(변동 없음).
- 다음 ingest 제안: 없음(델타 스코프 완결).

## [2026-07-14] lint | #798/#799/#800/#801 W29 갭감사 델타 반영 — 3페이지 드리프트 수정 + 발행

- 기계 검사: verify.js·lint.js 통과(46페이지, 0 findings; BOM·frontmatter·derived_from·끊긴링크·orphan 무결).
- 의미 검사: 스코프=마지막 lint(HEAD 2fcb729) 이후 머지된 W29 갭감사 4건(#798 libcamera 업스트림 GitLab tags 소스·#799 collapseSeriesRepresentatives·#800/#801 camera_hal_takeaway de-hedge). 인용 페이지 대조 → 3 drift / 1 clean.
- 수정한 drift(수정 전 현재 코드로 직접 재검증):
  - [[collector]]: 수집 흐름 서술에 `collapseSeriesRepresentatives`(per-source 캡 이전 (source,seriesId)별 대표 1건 collapse, #799) 단계 누락 → 추가. collect-news-candidates.js:1433 `capPerSource(collapseSeriesRepresentatives(rankedCandidates), …)` 호출 순서로 직접 확인. updated 06-28→07-14.
  - [[shared-collect]]: libcamera 릴리스 소스 대조 서술("upstream 메일링 0건, RPi 다운스트림")이 불완전 → #798로 업스트림 GitLab tags atom 소스(`libcamera-upstream-releases`, followed-resolver 아닌 일반 parseRss)가 추가돼 W29 upstream v0.7.2 누락을 메운 사실 반영. followed-source-item-resolvers.js에 해당 id resolver 없음 재확인(일반 parseRss 경로 서술 정확).
  - [[config-driven-policy]]: news-sources.json source 수 "약 65개" → 실측 68개(#798 포함, `s.sources.length`로 확인). updated 06-21→07-14.
- clean(수정 없음): [[generator-reporter]] — #800/#801 camera_hal_takeaway de-hedge는 프롬프트 문자열 변경이고, 페이지가 그 세밀도로 서술하지 않아 false claim 없음(newsletter-prompts.js 서술은 desk-review 4축에 한정).
- repo-health 파생(wiki 무관): #792(벤더 ISP 스코어러 어휘 단일출처)를 브랜치 `fix/792-scorer-vendor-isp-tokens`로 구현(`hasConcreteApiComponent`가 `STRONG_CAMERA_DRIVER_PATTERNS` 재사용). [[shared-domain]]·[[generator-select]]는 07-14 이전 lint에서 이미 STRONG export를 서술해 추가 수정 불필요.
- repo-level follow-up(wiki는 원본 미수정): 직전 항목 유지(변동 없음).
- 다음 ingest 제안: 없음(델타 스코프 완결).

## [2026-07-16] lint | 전 페이지 쉬운 글 재작성 + 글쓰기 규약 신설 + 드리프트 5건 수정

- 계기: 사용자 요청("프로젝트를 모르는 사람이 봐도 이해할 수 있게"). vault 전체가 정확하지만
  용어를 설명 없이 쓰고, 한 문장에 사실 대여섯 개와 이슈 이력을 압축해 사실상 안 읽히는 상태였음.
- 기계 검사: 전(46페이지 0 findings) → 후(47페이지 0 findings) 모두 verify.js·lint.js 통과.
  BOM 0/47, frontmatter·derived_from·끊긴링크·orphan·index 커버리지 무결.
- 범위: content 45페이지 **전부** 재작성 + [[glossary]] 신설 + `AGENTS.md` **글쓰기 규약** 신설.
- 방법: 스타일 가이드 확정 → [[overview]]·[[glossary]]를 기준 문체로 먼저 작성 →
  7개 에이전트 병렬 fan-out(entities 23 + sources 9) → concepts 9 + [[pipeline]] + [[Home]]는 직접.
  보존 계약: `derived_from`·위키링크·`## 구성 파일` 목록 무변경, 사실 추가·삭제 금지, 표현만 변경.
- **사실 재검증 범위(다음 lint를 위한 중요 메모)**: 이번 작업은 **문체 재작성**이며 전 페이지
  코드 대조를 다시 하지 않았다. 사실은 직전 전수 lint(2026-07-14, 0 findings)를 승계했다.
  아래 드리프트는 재작성 중 우연히 드러난 것만이고, 수정 전 전부 코드로 직접 재검증했다.
- 수정한 drift(5건):
  - [[shared-common]]: "newsletter-policy.js가 `getQualityGatePolicy`/`qualityGatePolicy`를 export"
    → **`getQualityGatePolicy`는 export되지 않음**(내부 함수). `require()` 실측으로
    `typeof getQualityGatePolicy === 'undefined'`, `qualityGatePolicy`는 getter object 확인.
    형제 함수 대칭을 가정한 오기로 보임. "이름과 내용이 어긋난다"는 경고 자체는 정확.
  - [[generator-publish]]: `gemini-newsroom-newsletter.js` "약 980줄" → **실측 1,015줄**로 정정.
  - [[generator-validate]]: "validator 정본 목록 = package.json `validate:*`" 주장이 10개 중
    **9개만 커버**. `validate-pr-body.js`는 npm 스크립트가 없고
    `.github/workflows/newsletters-03-editor-pr.yml:330`이 직접 호출 → 실행 경로 두 갈래로 정정.
    도입부 "10개"와 나열 9개가 어긋나 보이던 혼란의 진짜 원인이었음(단순 나열 실수가 아님).
  - [[shared]]: `[agents-src]`·`[newsletter-policy-json]`·`[config-driven-policy]`가 홑대괄호라
    링크 그래프에 안 잡히던 것 → 위키링크 복구.
  - [[llm-provider-operation]]: `[newsroom-workflow](newsroom-workflow)` 비표준 상대링크
    → 위키링크로 정정(GitHub Wiki 발행 시 깨질 형태였음). vault 전수 grep으로 동일 결함 0건 재확인.
- 커버리지 보강(false claim 아님, 누락):
  - [[agents-src]]: 정본 `src/AGENTS.md:45`의 **coverage 권한 경계(#724) 조항이 통째로 누락**
    → 추가(자격은 결정론, 등급 재배치만 LLM 제안, reconciler가 가드·clamp·floor·단조하향 강제,
    flag 없이 항상 켜짐, LLM은 뉴스레터를 발행불가로 만들 수 없음). 안전 계약 페이지의 누락이라
    이번 건 중 가장 중요.
  - [[claude-md]]: generator 하위 목록에 `diagnostics/` 누락(정본 `CLAUDE.md:91`에는 있음) → 추가.
- 신설:
  - [[glossary]] — 45페이지가 설명 없이 쓰던 용어를 한곳에. 파이프라인/선정/근거/LLM 역할/발행 상태
    + 카메라 도메인 약어(HAL·V4L2·ISP·AOSP·CSI-2). 값은 코드 실측으로 확인
    (bucket 4종, `PUBLIC_STATES` 4종, coverage 등급 4종, main 1~5개, window 7/21/35, source 68개).
  - `llm-wiki/AGENTS.md`에 **글쓰기 규약(비협상)** 절 — 독자 기준=프로젝트를 모르는 사람,
    결론 먼저, 한 문장 한 가지, 어려운 말은 처음에 풀기, 이슈번호는 흐름에서 빼기,
    새 용어는 [[glossary]]에 추가, 쉽게 쓴다고 사실 빼지 않기. Lint 흐름에도
    "손댄 페이지는 글쓰기 규약 위반도 함께 고친다"를 추가해 드리프트 수정이 페이지를 다시
    어렵게 만들지 않도록 함. `.claude/skills/llm-wiki-lint/SKILL.md` 가드레일에도 동일 항목 추가.
- repo-level follow-up(wiki는 원본 미수정) — `docs/NEWSROOM_WORKFLOW.md` **신규 발견 3건**
  (기존 항목: 본문이 코드와 어긋남, 유지):
  - **문서가 자기 자신과 모순**: thinking budget이 217행 산문(repair `0`/factcheck `1024`/judge `1024`)과
    "Safe Scheduled Defaults" 블록(304–309행, repair `1024`/factcheck `2048`/judge `512`)에서 갈리고,
    **두 곳 중 어느 쪽도 코드 정본과 일치하지 않음**(코드: reporter `512`/repair `1024`/factcheck `2048`/judge `1024`).
  - **408–409행이 "값은 코드 기본값과 동일합니다"라고 보증하면서 틀린 값을 나열**
    (`GEMINI_THINKING_BUDGET_REPORTER=0` vs 코드 `512`, judge `512` vs 코드 `1024`).
    값이 틀린 것보다 "코드와 같다"는 보증이 붙어 있는 점이 더 위험.
  - **376행이 스케줄 구조를 거꾸로 설명**: "schedule entrypoint는 Stage 1 RAW workflow,
    final generation은 수동만"이라 적었으나 실제 cron은 00 orchestrator에만 있고 00이 generate까지
    자동 호출(365행도 01이 자체 schedule을 가진 것처럼 서술). wiki 기존 경고가 맞음.
- 확인 필요(신규, wiki 임의 판단 보류): `qualityGatePolicy.threshold: 60`이 **사장된 키로 의심**.
  `docs/NEWSROOM_WORKFLOW.md` 473행(생성 블록)은 "수치 기반 품질 임계값 없음"이라 하고 7행은
  "threshold 이상이어야 publish-ready"라 해서 문서 내부가 충돌하며, [[quality-gate-llm-handoff]]가
  서술하듯 `determineQualityStatus`는 게이트에 threshold를 쓰지 않는데 JSON에는 값이 남아 있음.
  `validate-quality.js`가 이 값을 실제로 쓰는지 확인 후 판단 필요(코드 이슈이지 wiki 드리프트 아님).
- 다음 ingest 제안:
  1. [[agents-src]] fixture 정책 요약의 잔여 누락(Seed evidence artifact boundary 절 전체,
     `allowedUse` enum 값, fixture layout 7종 전체, generated regression fixture의
     `metadata.generated: true` 요건) 보강 — 이번엔 #724 조항만 메웠음.
  2. [[agents-root]] 누락 2건: `selectedImage`를 최종 발행 가능 이미지 경로로 취급한다는 규칙,
     일반 feature/fix PR에서 `git add --renormalize .` 금지 규칙.
  3. [[public-site-surface]] 정밀도: `newsletter-archive.js`가 "페이지네이션을 렌더한다"는 서술 —
     실제 페이지 나누기(`ARCHIVE_PAGE_SIZE = 12`, slice)는 `articles/archive.html` 인라인 script에
     있고 JS는 상태 정규화·URL canonicalization·카드 렌더까지. 또 `.issue-hero::before` 부재 assert는
     실제로는 `.newsletter-issue-page .issue-hero::before`로 스코프가 좁음.

## [2026-07-16] lint | 읽는 페이지(overview + concepts 10) 롱블랙 결 서사형 재작성

- 계기: 같은 날 전수 재작성 직후 사용자 제안("llm-wiki를 롱블랙 스타일로"). 검토 결과
  **전면 적용은 거절하고 페이지 종류로 갈랐다.** 근거 둘:
  ① vault의 "추측·과장 금지"가 롱블랙의 핵심 무기인 장면 연출과 충돌한다(없는 사실이라 못 씀).
  ② `entities/**`·`sources/**`는 "그 함수 뭐였지?" 하고 훑는 **조회용**이라 서사를 깔면
  찾는 시간만 늘어난다. 샘플 1편을 먼저 써서 비교한 뒤 사용자가 "읽는 페이지만"을 선택.
- 기계 검사: 재작성 후 verify.js·lint.js 통과(47페이지 0 findings, BOM 0/47,
  updated 45/45 = 2026-07-16).
- 적용(11페이지): [[overview]] + concepts 전체
  ([[publish-safety-contract]]·[[deterministic-selection-vs-llm]]·[[coverage-authority]]·
  [[quality-gate-llm-handoff]]·[[weekly-newsletter-model]]·[[config-driven-policy]]·
  [[llm-provider-operation]]·[[review-pr-publish-flow]]·[[reason-codes-and-failure-modes]]).
- 미적용(33페이지): `entities/**`·`sources/**`는 조회형 문체 유지(같은 날 1차 재작성 상태).
  [[glossary]]는 concepts에 있지만 **조회용**이라 도입부만 결을 맞추고 용어 목록은 유지.
- 각 페이지가 잡은 훅(전부 원문에 이미 있던 사실. 순서만 재배치):
  - [[quality-gate-llm-handoff]](기준 샘플): "한때 이 저장소는 기사에 점수를 매겼습니다 →
    지금 그 점수는 없습니다." 축=코드는 "좋은 글"을 몰랐다.
  - [[publish-safety-contract]]: "기준을 조금 낮춰 통과시키는 길이 없다 — 낮출 눈금이 없으니까."
    축=두 번의 유혹(점수를 낮추면? LLM에게 잘 시키면?)과 두 번의 거절.
  - [[deterministic-selection-vs-llm]]: "LLM이 기사를 쓴다. 그런데 무엇을 쓸지는 못 정한다."
    축=틀렸을 때 되돌릴 수 있는 것과 없는 것.
  - [[coverage-authority]]: "권한을 줬고, 그 권한이 할 수 있는 일을 전부 코드로 잠갔다."
    축=자물쇠 셋 + 조용하지만 중요한 재동기화(게이트는 A를 통과시켰는데 독자는 B를 읽는 문제).
  - [[llm-provider-operation]]: "분류 작업에 글쓰기용 비싼 모델을 쓰고 있었다. 아무도 그렇게 정한
    적이 없다"(#700 `/editor/` 부분 문자열 오매칭). 축=모델 선택이 우연으로 정해지지 않게.
  - [[reason-codes-and-failure-modes]]: "코드가 먼저 하는 일은 이름 붙이기. 그런데 그 이름은
    아무것도 정하지 않는다." 축=분류는 판정이 아니라 기록(수미상관으로 회수).
  - [[weekly-newsletter-model]]: "링크 하나를 안 만들기로 한 결정이 나머지를 다 정했다."
  - [[config-driven-policy]]: "README의 정책 문장은 사람이 쓴 게 아니라 만들어진 문장이다."
  - [[review-pr-publish-flow]]: "거의 전부 자동인데, 딱 한 걸음만 자동이 아니다."
- 보존 계약(1차 재작성과 동일): `derived_from`·위키링크·repo 상대링크·수치·enum·식별자 무변경.
  사실 추가·삭제 없음. **서사는 있는 사실의 순서를 바꾼 것이지 사실을 더한 것이 아님.**
  에이전트 자가보고: 초안에 원문 없는 표현이 섞인 것을 스스로 3곳 되돌림(기간 미상 "한동안",
  타 페이지 사실 차용, 원문에 없는 해석) — 이 되돌림이 이번 작업의 핵심 규율이었다.
- 규약 반영: `llm-wiki/AGENTS.md` 글쓰기 규약에 **"페이지 종류에 따라 문체가 다르다"** 절 추가
  (읽는 페이지=서사형 / 조회용 페이지=조회형, glossary는 concepts지만 조회용 예외).
  서사는 순서 재배치이지 사실 추가가 아니라는 금지선도 명시.
- 드리프트: 없음(문체 작업. 1차 재작성에서 드리프트 5건 + 커버리지 2건은 이미 처리).
- 남은 판단(원문 유지, 후속 검토용):
  - [[publish-safety-contract]]의 조항 번호(`## 1.`~`## 5.`)를 문장형 소제목으로 교체했다.
    다른 문서가 "발행 안전 계약 3번 조항" 식으로 번호를 참조한다면 재검토 필요(현재 미확인).
  - [[llm-provider-operation]]: `editorialPlan` 모델은 `gemini-2.5-flash`인데 temperature·thinking
    budget은 "judge 수준 재사용"이고 judge 모델은 `gemini-2.5-flash-lite`다 →
    **모델은 다르고 파라미터만 같다**는 뜻. 원문 그대로 두되 절을 나눠 혼동을 줄였다.
- 다음 ingest 제안: 직전 항목(2026-07-16 1차) 유지. 변동 없음.

## [2026-07-16] lint | 전수 목록 2곳의 테스트 파일 누락 보완 ([[generator-test]], [[shared-test]])

- 발견 경위: 페이지의 파일 목록과 실제 디렉터리를 기계 대조했더니 2페이지에서 3건이 빠져 있었다.
  나열 비율로 전수 목록과 예시 인용이 갈린다(28/29·16/18 = 전수 목록, 3/13·3/67 = 예시 인용).
- 수정 2건. 둘 다 코드에는 있는데 목록에만 없던 기존 누락이다.
  - [[generator-test]]의 `contract/` — `scoring-vendor-isp-evidence.test.js` 추가(#792, PR #803).
  - [[shared-test]]의 `unit/collect/` — `patchwork-seriesid-normalization.test.js` 추가(#795 후속, PR #797).
- 수정 3건째: `unit/collect/lore-collection-window.test.js`(#806, PR #808 머지 후 `main`에 들어와
  [[shared-test]]에 추가).
- 왜 기존 lint가 못 잡았나. `derived_from`이 디렉터리 단위(`src/shared/test/`)라 검사 5는 그 아래
  파일을 전부 covered로 처리한다. 파일 커버리지는 통과하지만 목록 본문이 코드와 어긋나는 것은
  애초에 검사 대상이 아니었다. "델타가 없으니 문서도 그대로"라는 추론으로도 안 잡힌다 —
  세 건 다 델타가 만든 게 아니라 이전 PR이 남기고 간 누락이다.
- 재발 방지(같은 패스에서 처리):
  - `AGENTS.md`에 **전수 목록 계약** 절 신설. `## 구성 파일`이 전수라는 것은 그동안 관례로만
    있었고 어디에도 안 적혀 있었다. 계약을 먼저 쓰고 검사를 붙였다.
  - frontmatter `exhaustive_over` 신설 + entities 20페이지에 선언 추가. 실측 결과 20페이지 전부
    `<dir>/**/*.js` 기준 100% 전수였다(예외 0).
  - `lint.js`에 **검사 6**(`claimed-exhaustive-but-not-listed`) 추가. 선언한 페이지만 검사하므로
    대표 인용만 하는 [[pipeline]]·[[public-site-surface]]에서 오탐이 구조적으로 안 생긴다.
  - `derived_from`으로 대신하지 않은 이유: 그 필드의 뜻은 "읽은 경로"다. "전부 나열했다"까지
    겹쳐 실으면 한 필드가 두 가지를 뜻하게 된다. 자세한 건 `AGENTS.md`.
  - 검사 6 동작 실증: 목록에서 1줄 빼면 그 파일을 지목해 exit 1, 복원하면 exit 0.
- 드리프트: 위 3건 외 없음. 끊긴 repo 링크 0건(47페이지 전수 확인). 검사 6 도입 후에도 findings 0.
- 다음 ingest 제안: 직전 항목 유지. 변동 없음.

## [2026-07-16] ingest | repo-level follow-up 해소: docs/NEWSROOM_WORKFLOW.md 자기모순 정정 + wiki 정합화

- 계기: 사용자가 **원본 문서 수정을 직접 지시**("자기 자신과 모순되는 3건 수정해줘").
  vault 가드레일("repo 추적 원본 수정 금지")은 **wiki 유지 작업이 원본을 건드리지 않는다**는 뜻이므로,
  사용자가 지시한 repo 수정은 별개 작업으로 수행했다. wiki는 그 결과를 따라 정합화만 했다.
- 수정 전 전량 재검증: 에이전트 보고를 믿지 않고 `DEFAULT_RUNTIME_CONFIG`를 `require`로 직접 읽어
  대조표를 뽑았고, cron은 워크플로 YAML을 직접 확인했다.
- **생성 블록 보호**: `sync:policy-docs`가 이 문서의 `<!-- NEWSLETTER_POLICY:BEGIN -->`~`END`
  (451–477행)를 생성한다. 수정 대상은 전부 그 밖이라 손편집이 안전했고,
  `check:policy-docs`가 사후에도 `in sync`로 통과했다.
- 고친 것(전부 코드 정본에 맞춤. 문서가 **자기 자신과 모순**이던 것이 본체):
  - thinking budget — 산문(217행)과 "Safe Scheduled Defaults" 블록이 서로 다르고 **둘 다 코드와 달랐다**.
    reporter `0`→`512`, repair 산문 `0`→`1024`, factcheck 산문 `1024`→`2048`, judge 블록 `512`→`1024`.
  - editor temperature `0.55`→`0.40`. 비용 `NEWSROOM_WARN_COST_USD` `0.15`→`0.2`,
    `NEWSROOM_MAX_COST_USD` `0.25`→`0.35`(양쪽 블록 모두).
  - 기본 fallback `gemini-2.5-flash-lite` 하나 → `gemini-2.5-flash` → `gemini-2.5-flash-lite`.
  - `NEWSROOM_REPAIR_MODEL` 예시 `gemini-2.5-flash`→`gemini-3.5-flash`. **가장 위험했던 항목** —
    그대로 붙여 쓰면 repair가 깨진다(2.5-flash는 nested section schema를 HTTP 400으로 거부).
    같은 문서의 routing 표·Cost Report 절은 이미 3.5-flash였다.
  - schedule 구조 — "schedule entrypoint는 Stage 1"이라는 **거꾸로 된 설명**을 정정.
    실측: cron(`0 0 * * 1`)은 `newsletters-00-orchestrator.yml`에만 있고 01은 `workflow_dispatch`/
    `workflow_call`만 있다. 00이 collect→discover→generate를 자동 호출하므로 generation도 예약 자동 실행.
    헤딩 "일일 RAW 후보 PR"(daily 잔재)→"주간 RAW 후보 수집"으로. cutover 시절 계획 문장
    ("새 Stage 1 schedule을 활성화한다")은 현재와 모순이라 삭제(`docs/AGENTS.md`가 과거 migration 계획을
    docs에 남기지 말고 현재형으로 쓰라고 규정).
- **범위 규율**: `editorial-plan` stage 모델이 문서 목록에서 빠진 것을 발견해 추가했다가,
  요청받은 모순 3건이 아니라 별개 누락 보강이라 **되돌렸다**(후속 제안으로만 남김).
- **고치지 않은 것(거짓 양성)**: 자체 검증 스크립트가 `GEMINI_THINKING_BUDGET_JUDGE`(`0`/`1024`)와
  `NEWSROOM_EDITOR_MODEL`(`2.5`/`3.5`)이 문서 안에서 갈린다고 잡았으나, 확인 결과 둘 다
  **override 동작 예시**(217행 "비용 넘으면 0으로", 252행 표의 override 행)라 정확하다. 원문 유지.
- 검증: `check:encoding` / `check:policy-docs`(in sync) / `validate:localization` 전부 통과.
  `policy-docs.test.js` 6 pass, `stage1-source-collect-workflow.test.js`+`orchestrator-workflow.test.js` 5 pass.
  최종 diff 19+/21-.
- wiki 정합화: [[newsroom-workflow]] — 원본이 고쳐졌으므로 "원본 문서가 코드와 어긋난 곳" 절이
  이제 **거짓 주장**이 됐다. "코드가 정본이다" 절로 교체하고, 정정 내역은 이력 표로 보존했다.
  도입부 경고도 "어긋나 있습니다"→"2026-07-16에 정정했고 지금은 알려진 어긋남이 없다.
  다만 정책 블록 외에는 자동 생성물이 아니라 다시 어긋날 수 있으니 값이 다르면 코드가 정본"으로 교체.
  vault 전수 grep으로 다른 페이지에 잔여 stale 주장 0건 확인.
- **해소된 repo-level follow-up**: 2026-06-20 lint부터 이어져 온 "`docs/NEWSROOM_WORKFLOW.md` 본문이
  코드와 어긋남" 항목과, 2026-07-16 lint가 추가한 자기모순 3건 → **전부 해소.**
- 남은 확인 필요(코드 이슈, wiki 드리프트 아님): `qualityGatePolicy.threshold: 60` 사장 여부.
  문서 473행(생성 블록)은 "수치 기반 품질 임계값 없음", 7행은 "threshold 이상이어야 publish-ready"로
  충돌하고, [[quality-gate-llm-handoff]]대로 `determineQualityStatus`는 게이트에 threshold를 쓰지 않는다.
  `validate-quality.js`가 이 값을 실제로 쓰는지 확인 후 판단 필요.
- 다음 ingest 제안: 문서 stage 모델 목록에 `editorial-plan`(`gemini-2.5-flash`,
  `NEWSROOM_EDITORIALPLAN_MODEL`) 추가 여부 — 이번엔 범위 밖이라 되돌렸음.

## [2026-07-16] lint | qualityGatePolicy.threshold 조사 — "사장 의심" 기각, wiki 3페이지 드리프트 수정

- 계기: 직전 항목이 남긴 "확인 필요: `qualityGatePolicy.threshold: 60` 사장 의심". 코드로 추적해 결론.
- **결론: 사장 아님. threshold는 살아 있는 게이트다.** 의심 자체가 틀렸다.
  `determineQualityStatus`가 threshold를 안 쓴다는 사실(참)을 "threshold는 안 쓰인다"로
  **과일반화**한 것이 드리프트의 원인이었다.
- 코드 실측 사용처 4곳:
  - `publish-status.js`의 `quality_score_meets_threshold`(`score >= threshold`) — `computeArtifactFinalPublishReady`의
    `conditions`에 들어가고 `Object.values(conditions).every(Boolean)`로 AND된다 →
    **`final_publish_ready`의 필요조건**.
  - `validate-quality.js` — `score < threshold || status !== 'PASS'`면 strictPolicy에서 `fail`.
  - `validate-quality.js` **하향 방지 가드** — 리포트의 `threshold`가 정책값보다 낮으면 `fail`.
    "기준 낮추지 마라"가 당부가 아니라 코드 강제임을 보여주는 지점.
  - `gemini-newsroom-newsletter.js` — `status === 'PASS' && score >= threshold`로 재시도 루프 종료.
  - (`annotate-publication-quality.js`도 score<threshold를 issue로 표면화)
- **`determineQualityStatus`는 threshold 미사용이 맞다**(코드 585–590행: sourceGap 0 ∧ must_fix 없음 ∧
  blocking deduction 0 ∧ unpublishable 0). 즉 층이 다르다:
  **품질 관문 PASS = 점수 무관 / 발행 준비 = PASS + `score >= 60`.**
- **`docs/NEWSROOM_WORKFLOW.md`는 모순이 아니었다**(직전 항목의 의심 기각):
  생성 블록 473행 "수치 기반 품질 임계값은 없습니다"는 **품질 관문 PASS**를 말하고,
  7행 "score가 threshold 이상이어야 publish-ready"는 **발행 준비**를 말한다. 둘 다 코드와 일치.
  용어("publish gate" vs "publish-ready")가 겹쳐 모순처럼 읽혔을 뿐. **원본 수정 불필요.**
- 수정한 drift(wiki 3페이지. 이번 재작성이 퍼뜨린 것 포함 — 자기 것도 고침):
  - [[quality-gate-llm-handoff]]: "아무도 그 값을 보고 발행을 정하지 않습니다"는 **거짓**이었다 →
    "그래서 threshold는 죽었나(아니요)" 절 신설, 사용처 4곳 표로 명시하고 층 구분을 못박음.
    "판정에 쓰이지 않을 뿐"이라던 표기 주의도 두 갈래로 정정(사라진 건 *깊이 감점 규칙*이지 점수 체계가 아님;
    `src/AGENTS.md`의 boolean 서술은 PASS 층 얘기).
  - [[publish-safety-contract]]: 훅이 "낮출 눈금이 없습니다"였는데 **눈금은 있다**(60) →
    "두 번 막혀 있다"(관문 대부분이 점수가 아님 + 눈금 있는 곳은 하향 방지 가드가 잡음)로 재구성.
    사실을 고치니 오히려 더 정확하고 강한 서사가 됐다. 마무리도 "우회로마다 벽"으로 교체.
  - [[agents-src]]: 원본 요약 문장("publish gate는 점수로 자르지 않는다")은 정확하나 그것만 읽으면
    오해 → 층 구분 주석 추가(발행 준비는 `score >= threshold`를 AND로 요구, threshold는 사장 아님).
- 교훈(재발 방지): **"X가 이 값을 안 쓴다" ≠ "이 값은 안 쓰인다."** 한 함수의 사실을 시스템 전체로
  일반화하지 말 것. 특히 게이트는 층이 여러 개다(품질 관문 / 발행 준비 / post-generation 검증).
  이 드리프트는 원본 wiki에 있던 것을 2026-07-16 재작성이 서사로 증폭시켰다 — 문체 작업이
  틀린 사실을 더 설득력 있게 만들 수 있다는 위험의 실례.
- 기계 검사: verify.js·lint.js 통과(47페이지 0 findings).
- 남은 확인 필요: 없음(이 항목으로 소진).

## [2026-07-29] lint | #808–#823 위클리 델타 반영(W30·W31 발행 주간) — 7페이지 수정

- 변경 폭: 마지막 lint(07-16) 이후 커밋 21개. 실질 델타는 W31 갭 감사 후속 3건(#821 evidence 폴백,
  #822 lore 시리즈 collapse, #823 ITS monitor+날짜 추출 수정)과 HAL signal 리포트 배선(#811·#814·#820),
  그리고 W30(07-20)·W31(07-27) 발행. 문서만 바뀐 #809/#815/#816/#818은 wiki가 그 절을 인용하지 않아 무영향.
- 기계 검사: verify.js 통과. lint.js가 전수 목록 누락 3건 발견(#820~#822가 추가한 테스트 파일) → 수정.
  - [[generator-test]]: workflow 절에 `build-hal-signal-quality-report-cli.test.js` 추가.
  - [[shared-test]]: unit/collect 절에 `evidence-vendor-isp-component.test.js`·`lore-series-collapse.test.js` 추가.
- 의미 검사: 변경 교차 페이지를 diff·현행 코드로 직접 대조. 5페이지 갱신, 나머지 교차 페이지는 clean.
  - [[collector]]: 수집 흐름에 #822 반영 — lore 항목은 파싱 때 `Re:` 답장을 후보로 만들지 않고,
    message-id 규칙으로 `seriesId`를 파생(선정 단계와 같은 article-groups 파서 재사용).
    collapse 대표는 자리=최상위 조각·내용=최저 patch#(커버레터)로 채움. #799가 lore에선 no-op이던
    배경(W31에서 상한 8자리를 시리즈 2~3개 조각이 도배)도 "왜" 문단에 추가.
  - [[shared-common]]: 시리즈 키 소비자에 수집 단계 추가(수집 CLI가 `loreSeriesKey`·`seriesPatchNumber` 재사용, #822).
  - [[shared-domain]]: `STRONG_CAMERA_DRIVER_PATTERNS`에 `libipa` 추가(#821), export 재사용처를
    "#792 점수기" 단독에서 "점수기 + 수집 evidence 파서 `componentFromText` 폴백(토큰 길이 매치만 인정)"으로 정정.
  - [[shared-collect]]: source-monitor가 Camera ITS 문서 페이지도 감시(#823),
    devsite "Last updated"를 연도만 잡아 1월 1일로 둔갑시키던 추출 버그 수정 사실 반영.
  - [[generator-publish]]: hal-signal-quality 리포트는 generate 도중 리뷰 패키지 인벤토리 스캔 전에
    생성(#820), workflow 사후 스텝은 `--skip-if-present` 백필 전용(재생성 시 manifest sha256 어긋남) 반영.
- 드리프트 아님 판정(증거 확인 후 clean): #813(articleStatusFor의 hal-signal 감점 카테고리 제거)은
  wiki가 그 세부를 서술한 적 없음. #811(hal_signal_capsule 스키마 required)은 [[generator-editor]]의
  검증 목록 서술과 층이 달라 기존 문장 모두 참. state-stores·pipeline·newsroom-workflow·overview는
  이번 델타가 건드린 주장 없음(소스 개수·최신 호 같은 수치 인용 부재를 grep으로 확인).
- 실행 방식 메모: per-page fan-out Workflow가 세션 한도로 14그룹 중 1개만 완료(그 1개=generator-test
  전수 대조, 양방향 일치 확인). 나머지는 inline으로 델타 교차 페이지를 직접 대조. **저위험 스윕
  (07-16 이후 소스 무변경 페이지: concepts 6·entities 11·sources 7)은 이번에 미수행** — 07-16 전수
  재작성+검증 이후 소스가 안 바뀌어 위험 낮음. 다음 lint에서 전수 fan-out으로 보완할 것.
- repo-level follow-up: 없음.
- 다음 ingest 제안: HAL signal quality 흐름이 reporter(스코어카드 어휘)·diagnostics(리포트 생성)·
  publish(리뷰 패키지 선행 생성)·workflow(백필)·editor 스키마(required capsule)에 걸쳐 자라남 —
  전용 concept 페이지로 묶을 가치. docs/editorial/HAL_SIGNAL_QUALITY_SCORECARD.md도 아직 어떤
  페이지의 derived_from에도 없음.

## [2026-07-31] lint | #826·#827 델타 반영 + 이월 저위험 스윕 완료 — 12페이지 수정, 1페이지 신설

- 기계 검사: verify.js OK. lint.js가 전수 목록 계약 위반 3건 검출(검사 6이 설계대로 동작) —
  [[generator-test]]에 release-class-catch-up·pr-body-catch-up-summary, [[shared-test]]에
  series-reroll-collapse 누락. 전부 07-30 머지분(#826·#827)이라 07-29 lint 이후 생긴 이월 누락.
  수정 후 재검사 48페이지 0건.
- 의미 검사: 21페이지 대조(델타 교차 5 + 이월 저위험 스윕 16). 16 clean / 5 drift.
  드리프트 지배 원인은 두 가지로 갈렸다. 하나는 07-30 머지 미반영(코드가 앞서감),
  다른 하나는 sources/ 요약이 원본 AGENTS.md의 안전 규칙을 빠뜨린 이월 누락.
- 수정한 drift:
  - [[generator-select]]: catch-up 두 레인 절 신설(#827). fill_open_slots는 reference 창만,
    release_class는 fallback 창까지 보고 목표를 채운 주에도 열린다. 판별자는
    source_collection_mode==='release-note-watch', 상한은 catchUpPolicy.maxReleaseClassArticles(1).
    승급분은 catch_up_lane을 달고 reserve에서 빠진다(자기모순 리뷰 산출물 방지).
  - [[collector]]: 재제출(re-roll) collapse 2차 패스 추가(#826). 브래킷 접두부를 뗀 제목의
    정확 일치만 병합하고 퍼지 매칭은 안 쓴다(오병합이 슬롯 중복보다 나쁘다는 판단).
    대표는 낮은 patch 번호 우선, 동률이면 최신 버전. derived_from에 실제 근거인
    src/shared/cli/collect-news-candidates.js를 추가(이전엔 src/collector/만 적혀 있었다).
  - [[newsletter-policy-json]]: catchUpPolicy.maxReleaseClassArticles 키 기재.
  - [[glossary]]: catch-up과 레인(lane) 항목 신설.
  - [[agents-root]]: 인코딩 규칙이 원본보다 강하게 단정돼 있던 것을 원문대로 되돌림
    (AGENTS.md:16 '명시 예외가 없는 한'). 원본에 있으나 빠져 있던 2건 보완 —
    과거 생성 산출물 대량 수정 금지(AGENTS.md:12), 줄바꿈 일괄 정규화 금지(:20).
  - [[agents-src]]: 빠져 있던 source policy 안전 규칙(보수적 설정, media/community/paywall을
    cross-check 없이 신뢰 출처로 표시 금지, registry 변경 좁은 검토 — src/AGENTS.md:61-64)과
    generated artifact 경로 변경 시 workflow·docs·test 동반 갱신(:46) 보완.
  - [[agents-workflows]]: workflow 경로 변경 시 script·docs·test 동반 갱신(.github/workflows/AGENTS.md:19) 보완.
  - [[public-site-surface]]: 두 건. ① repoLocalPath를 assemble 단계 소속으로 서술했으나 실제로는
    assemble-site.js에 없고(0회) render/article-image-resolver.js:82에 있으며 품질·이미지 검증이
    쓰는 별개 관심사다. ② '레거시 daily 27개'는 수치도 성격도 어긋났다 — 실측 43폴더 중
    issue.json 없는 폴더가 30개이고, 이건 과거 잔재만이 아니라 **현재 weekly 생성이 매주
    날짜 폴더와 주차 폴더를 같이 쓰기 때문**에 발행할 때마다 늘어난다(1d7002c8 실측:
    2026-07-27/에는 index.html·newsletter.md만, 2026-W31/에는 issue.json까지).
  - [[claude-md]]: 통째로 빠져 있던 '작업 원칙' 절 보완. 더불어 **CLAUDE.md가 git 미추적**
    (.gitignore:23)이라 git으로는 변경 감지가 원천 불가라는 경고를 페이지 머리에 명시.
- 추가한 페이지: [[hal-signal-quality]] (concepts). 07-29 lint가 남긴 이월 제안 해소 —
  docs/editorial/HAL_SIGNAL_QUALITY_SCORECARD.md가 어느 페이지의 derived_from에도 없었다.
  핵심은 '재는 층과 막는 층의 분리'다: HAL 신호 검사 자체는 관측 전용이고(품질 상태 판정에
  미사용, newsletter-quality.js grep으로 확인), 실제로 막는 것은 capsule 강제
  (editor-output-contract.js:642 validateHalSignalCapsules)와 품질 상태 PASS 두 층이다.
  index.md 카탈로그와 [[generator-diagnostics]] 링크도 함께 추가(orphan 방지).
- clean 판정(증거 확인): concepts 4([[coverage-authority]]·[[publish-safety-contract]]·
  [[reason-codes-and-failure-modes]]·[[weekly-newsletter-model]]), generator entities 3
  ([[generator-editor]]·[[generator-repair]]·[[generator-validate]]), shared entities 4
  ([[discovery]]·[[shared-evidence]]·[[shared-llm]]·[[shared-tooling]]), [[agents-docs]].
  전수 목록 계약 선언 페이지는 디스크와 기계 대조까지 마쳤다.
- 방법 메모: 이월 스윕 대상은 추정하지 않고 기계로 골랐다 — 각 페이지 derived_from에
  git log --since=2026-07-16을 돌려 '소스 무변경 17페이지'를 추렸다. 이 방법의 한계가 하나
  드러났다. **CLAUDE.md는 git 미추적이라 이 방법으로는 영원히 '무변경'으로 나온다.**
  그래서 [[claude-md]]만 직접 대조했고, 그 사실을 페이지에도 남겼다.
- repo-level follow-up: 없음. 원본 doc이 stale해서 wiki를 못 고친 사례는 이번에 없었다.
- 다음 ingest 제안: 없음. 07-29가 남긴 이월 2건(저위험 스윕, HAL 스코어카드 미인용)은 이번에
  모두 해소했다.

## [2026-08-01] lint | #829·#830 델타 반영 — 1페이지 수정

- 변경 폭: 07-31 lint 이후 커밋 2개. #829(비용 임계값 단일 정본화 — 코드 기본값 warn 0.5/max 0.7,
  워크플로는 빈 문자열을 넘겨 코드 기본값이 이김)와 #830(`CANDIDATE_SCHEMA_VERSION`을
  candidate-artifacts.js 한 곳으로 단일화, seed-evidence canonical import 전환, 재수출 2곳 제거,
  계약 테스트 1개 추가).
- 기계 검사: verify.js·lint.js 통과(48페이지 0 findings). 신규 파일이 없어 전수 목록 계약도 무풍.
- 의미 검사: 델타가 건드린 파일을 derived_from으로 인용하는 13페이지를 인벤토리로 추려 표적 대조.
  12 clean / 1 drift.
  - [[newsroom-workflow]]: "2026-07-16 정정 이력" 표의 비용 두 줄이 그 뒤 다시 바뀐 사실 누락 →
    표 아래 "이후 변경(2026-07-31)" 노트 추가(warn 0.5/max 0.7 재보정 + 하드코딩 폴백 제거로
    코드가 유일한 정본, runtime-config.js:92-93 실측). 비용 리포트 절에도 현재 기본값과
    "워크플로는 이 값을 하드코딩하지 않는다"를 명시.
  - #830은 wiki 주장과 충돌 0을 확인: schema_version·로컬 복사·재수출을 서술한 페이지가 없고,
    [[discovery]]의 seed-evidence 서술(link-classifier 직접 import)은 이번 변경과 무관하게 참.
    [[collector]]·[[shared-common]]의 해당 파일 서술도 위치·역할 수준이라 그대로 참.
- repo-level follow-up: 없음.
- 다음 ingest 제안: candidate artifact의 schema_version 계약(정의와 strict 하한이
  candidate-artifacts.js 한 모듈에 동거, 생산자 3곳이 공유)을 [[shared-common]]에 한 문단으로
  실을 가치 — 이번엔 드리프트가 아니라 신규 서술이라 범위 밖으로 남김.

## [2026-08-07] lint | #833–#836 델타 반영 — 4페이지 수정

- 변경 폭: 08-01 lint 이후 커밋 5개. #833(uncovered verified_facts 패치를 되돌려 repair 전체 실패를
  막음), #834(검증기가 실제로 쓰는 근거를 editor·fact checker에게 그대로 보여주기 + 소스당 캡 정렬에
  최신성 항 추가), #835(one-article policy 문구를 상한이 아닌 최소 조건으로 다시 씀), #832(W32 발행),
  #836(AOSP 릴리스 드롭에서 카메라 변경 수집 — 신규 리졸버).
- 기계 검사: verify.js 통과. lint.js가 전수 목록 계약 위반 3건 적발(신규 파일이 exhaustive_over
  선언 페이지의 목록에 안 실림). 수정 후 48페이지 0 findings 재확인.
- 의미 검사: 델타가 건드린 파일을 인용하는 페이지를 표적 대조. 2 drift.
  - [[shared-collect]]: followed-source 리졸버가 "넷"이라고 단정했으나 실제 레지스트리는 다섯
    (followed-source-item-resolvers.js:16,21,26,31,36). 개수·목록 수정 + AOSP 릴리스 드롭 절 신설
    (릴리스 태그로만 공개되는 구조, 날짜는 커밋 시각이 아닌 보안 패치 레벨, 건수는 하한 표기).
  - [[collector]]: 캡 앞 정렬 순서를 아예 서술하지 않아, #834가 추가한 최신성 항이 빠진 규칙으로
    남아 있었음(candidateRankOrder, collect-news-candidates.js:1217). 정렬 4단계를 명시하고,
    같은 페이지가 이미 길게 설명하던 "캡이 시리즈를 잡아먹는 문제"(#799·#822) 서사에 W32 실측
    (lore 창 안 75건 중 8건만 생존, 3건이 창 앞쪽)을 이어 붙임.
- 전수 목록 보강 3건: [[shared-collect]] aosp-release-camera-changes.js,
  [[shared-test]] aosp-release-camera-changes.test.js,
  [[generator-test]] revert-uncovered-patched-verified-facts.test.js.
- repo-level follow-up: 저장소 건강 리뷰에서 이슈 2건 등록 — #837(coverage 재조정 후 파생 요약
  필드가 stale해 정상 발행에도 group_coverage_ok:false가 찍힘), #838(release-class catch-up 레인이
  아무 진단도 남기지 않아 효과 검증 불가).
- 다음 ingest 제안: #837 수정이 머지되면 [[coverage-authority]]에 "재조정은 정본과 파생 요약을
  함께 갱신한다"를 한 문단으로 실을 가치. 지금 쓰면 코드보다 앞서므로 보류.

## [2026-08-07] lint | #839–#841 델타 반영 — 7페이지 수정

- 델타: 직전 항목 이후 커밋 3건. #839(coverage 재조정이 파생 요약까지 함께 갱신 + 강등·승급
  provenance를 발행 상태에 기록), #840(3차 메타 텍스트를 WCAG AA 대비로 올림),
  #841(release-class catch-up 레인이 아무것도 승급하지 않은 이유를 기록).
- 기계 검사: verify.js 통과. lint.js가 전수 목록 위반 1건 적발
  (#839가 추가한 reconciliation-status-coverage.test.js 누락). 수정 후 0 findings 재확인.
- 의미 검사: 델타가 건드린 파일을 인용하는 9페이지를 표적 대조. 7 drift/needs-attention, 2 clean
  ([[pipeline]], [[reason-codes-and-failure-modes]]는 델타 무관).
- 예고했던 ingest 실행: [[coverage-authority]]에 "정본만 바꾸면 숫자가 어긋납니다" 절 신설.
  재조정 목록에 파생 요약 갱신을 4번으로 넣고 뒤 항목을 재번호했다. diff를 담은
  coverage-reconciliation.json이 커밋되지 않는다는 사실을 함께 적어, 왜 provenance를
  generation-status.json에 남기는지가 근거로 이어지게 했다.
  derived_from에 orchestrator-status-builders.js 추가.
- 수정한 drift:
  - [[generator-select]]: 레인이 아무것도 안 올린 주의 기록(`release_class_catch_up`)이 통째로
    빠져 있었음. 사유 5종과 "승급 수는 레인 이름이 아니라 릴리스 채널로 센다"는 계약을 추가.
    `reconcileCoverage`가 `selection_summary`도 함께 돌려준다는 점도 보강.
  - [[generator-publish]]: 진입점을 "이 layer에서 가장 큰 파일"이라 단정했으나 실제 최대는
    review-artifact-inventory.js(1,155줄 > 1,032줄)라 서열 주장을 뺌. 줄 수도 1,015→1,032 갱신.
    coverage 재조정 배선에 파생 요약·provenance 2항목 추가. selection 진단이 selectionStatusExtra와
    buildSelectionReport 두 곳을 통과해야 커밋된다는 사실을 상태·manifest 절에 추가.
  - [[generator-test]]: 전수 목록에 reconciliation-status-coverage.test.js 추가.
    직전 항목이 넣은 revert-… 줄이 정렬을 어겨 repair-… 와 순서 교정.
  - [[public-site-surface]]: `--muted`와 `--text-tertiary`가 둘 다 #6e6e73이고 더 밝은 회색은
    AA 4.5:1을 못 넘긴다는 사실, 그리고 chevron data URI가 같은 값을 손으로 한 번 더 적어
    테스트가 둘을 함께 잠근다는 사실 추가. 아카이브 렌더 위치를 module에서 archive.html
    인라인 스크립트로 정정(페이지네이션을 고치러 갈 파일이 달랐다). 폴더 수 43/30→46/31.
  - [[glossary]]: source registry 68→69개, 그중 3개는 꺼져 있어 실제 수집은 66곳.
  - [[review-pr-publish-flow]]: "어떤 단계도 main에 자동 발행하지 않는다"는 단정이 과했음.
    자동 실행일 때 수집·소스 발굴 두 단계는 PR 없이 main에 push한다(01/02 workflow의
    auto_mode 분기). 주장을 뉴스레터로 한정하고 두 단계의 직커밋을 명시.
  - [[reason-codes-and-failure-modes]]: `inferReasonCode`를 pr-body 쪽이라고 가리켰으나 실제
    정의는 shared/common/article-groups.js 한 곳뿐. 사유 코드 세 갈래의 주인을 각각 명시.
- repo-level follow-up(wiki는 원본 미수정): coverage 재조정의 cap clamp가 impact 순으로
  정렬한다고 코드에 적혀 있지만, `IMPACT_RANK`는 high/medium/low를 기대하는데 editorial-plan
  프롬프트는 Direct Impact/Design Reference/Trend Watch/Exclude를 내보낸다. 두 어휘를
  정규화하는 곳이 없어 impact 항이 사실상 무력하고 정렬이 deterministic_score 단독으로 접힌다.
  wiki는 코드를 정확히 서술 중이므로 고치지 않았다. 코드 쪽 이슈감(#724/PR #766 이후 계속).
- 다음 ingest 제안: 다음 주 실행에서 selection-report.json의 `release_class_catch_up` 값이
  실제로 찍히는지 확인하고, 값이 쌓이면 [[generator-select]]의 레인 절에 실측 한 줄 추가.