# 리뷰 PR 기반 발행 흐름

파이프라인은 사람이 리뷰할 수 있는 PR artifact만 만들고, 실제 발행(GitHub Pages 반영)은 사람이 승인한 PR을 `main`에 merge할 때만 일어난다. 어떤 단계도 `main`에 자동 발행하지 않는다.

- weekly 자동 실행(cron `0 0 * * 1`, KST 월요일 09:00, [.github/workflows/newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml))은 collect → discover → generate 순서로 하위 workflow를 호출한다. (#574로 daily→weekly 전환, #669로 파일명을 domain-first numbering으로 변경.) discover는 선택적 보강 단계라 실패해도 generate를 막지 않으며(`always() && needs.collect.result == 'success'`), generate가 발행 PR을 만드는 [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)를 부른다.
- editor PR workflow는 모든 작업 branch와 PR을 `ref: main`을 base로 만들 뿐, `main`에 직접 push하지 않는다. `Generate newsletter with approved candidate artifact` 단계는 `continue-on-error: true`라 LLM 실패도 job을 죽이지 않고 진단용 artifact로 남긴다.
- `review_pr_ready == 'true'`일 때만 `peter-evans/create-pull-request`로 PR을 만든다. 커밋 파일은 `print-retention-commit-allowlist.js`가 정한 allowlist만 stage하며, PR body는 `build-newsroom-pr-body.js`로 생성하고 `validate-pr-body.js`로 검증한다.
- PR 생성 성공은 발행 준비 완료가 아니다(PR-creation success ≠ publish-ready). 발행 준비 여부는 [src/generator/publish/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/)의 `publish-status.js`가 결정론으로 재계산한다: selection publish-ready, 품질 게이트 PASS와 임계값, fact-check PASS·must-fix 0·source-gap 0, stale-claim 등 모든 artifact 조건이 AND로 통과하고(`computeArtifactFinalPublishReady`) 여기에 `validate:post-generation` 성공까지 결합되어야(`computeFinalPublishReady`) `final_publish_ready`가 된다.
- 코드는 CLAUDE.md 서술보다 더 세분화된 결과를 라벨로 표현한다: 통과 시 `publish-ready`, 그렇지 않으면 `review-only`/`review-only-publication`/`diagnostics-only`/`failed-repair-reviewable` 등으로 분류되어 사람이 검토 후 merge 여부를 판단한다. 즉 PR이 만들어졌다고 자동 발행되는 것이 아니라, merge가 유일한 발행 트리거다.

관련 문서: [[github-workflows]], [[generator-publish]], [[publish-safety-contract]], [[reason-codes-and-failure-modes]], [[deterministic-selection-vs-llm]].

---
**출처(repo 원본):** [.github/workflows/newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml) · [src/generator/publish/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/)  
*마지막 갱신: 2026-06-28*
