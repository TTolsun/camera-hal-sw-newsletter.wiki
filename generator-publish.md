# src/generator/publish

발행 CLI orchestrator layer. 뉴스룸 파이프라인의 실행 진입점과, 그 결과를 사람이 리뷰하는 PR로 넘기는 산출물을 만든다.

- 진입점은 `gemini-newsroom-newsletter.js`(`npm run generate`)이며, reporter/editor/quality/repair 단계를 묶어 실행하는 가장 큰 파일이다(약 3,900줄). 순수 helper 클러스터는 같은 디렉터리의 `orchestrator-*.js`(reporter-match·judge·repair-plan·reporter-normalize·shared)로 분리되어 있다. [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]] 흐름의 종착 orchestrator다.
- PR body 작성은 `build-newsroom-pr-body.js`가 총괄하고, `pr-body-*.js`(status/editorial-decision/readiness/diagnostic/candidate-trace 등) 모듈로 섹션을 나눠 렌더링한다. [[review-pr-publish-flow]]로 이어진다.
- publish/generation status는 `publish-status.js`(`resolvePublishStatus`)와 `write-publish-status-output.js`/`write-generation-status-output.js`가 만든다. quality threshold 같은 정책 값은 `qualityGatePolicy`에서 읽어 온다([[config-driven-policy]], [[newsletter-policy-json]]).
- artifact manifest는 `write-artifact-manifest.js`가 기록한다(critical file 목록 + retention 위치).
- public-state reconciliation은 `public-state-reconciliation.js`가 담당한다. `PUBLIC_STATES`(PUBLISH_READY / REVIEW_ONLY_PUBLIC_CREATED / DIAGNOSTICS_ONLY / DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC)와 run mode·reconciliation action을 정의해 발행 상태와 archive/index를 맞춘다([[state-stores]], [[publish-safety-contract]]).
- generation-failure-classification은 `generation-failure-classification.js`의 순수 변환 두 개(`failureStageFromError`, `failureClassFromError`)로, 던져진 에러를 `failure_stage`/`failure_class`(provider_failure / adapter_failure / domain_validation_failure)로 매핑한다. [[reason-codes-and-failure-modes]] 참고.

참고: CLAUDE.md는 이 layer를 "CLI entrypoint: generation, PR body, status, manifest, validator"로 서술하지만, 실제 디렉터리에는 source-effectiveness/source-quality-diagnosis/evidence-pack/hal-signal-quality 등 진단 리포트 CLI와 newsletter 이미지 audit/repair, historical-newsletter audit 같은 추가 운영 CLI도 함께 들어 있다([package.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/package.json) 참고).

---
*마지막 갱신: 2026-06-21*
