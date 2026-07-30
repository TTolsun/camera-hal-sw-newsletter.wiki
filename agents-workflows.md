# .github/workflows/AGENTS.md

[.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)는 `.github/workflows/` 폴더의
안전 계약을 정의합니다. 이 폴더에는 newsroom PR workflow와 validation workflow가 들어 있습니다.
자동으로 도는 작업이 모여 있는 곳이라, 여기를 잘못 건드리면 secret이 새거나 검토 없이 발행될 수
있습니다. workflow가 실제로 어떻게 구성돼 있는지는 [[github-workflows]]에 있습니다.

## Secret 처리

- `GEMINI_API_KEY`와 `INTERNAL_LLM_API_KEY`는 workflow input으로 받지 않습니다.
  GitHub Secrets에서만 읽습니다.
- 이 값들을 log, artifact, PR body에 노출하지 않습니다.
- `NEWSROOM_PR_TOKEN`도 GitHub Secrets에서만 읽고 log, artifact, PR body에 노출하지 않습니다.
  이 토큰이 있는 경우에 해당합니다.
- `NEWSROOM_PR_TOKEN`은 newsletter PR을 만드는 데 씁니다. 기본 `GITHUB_TOKEN`으로 만든 PR은
  검증 workflow가 자동으로 실행되지 않아서, 그 점을 보완하려고 둔 토큰입니다.
- `NEWSROOM_PR_TOKEN`은 auto-merge나 `main` 직접 push에는 쓰지 않습니다.
- 이 secret이 없으면 `GITHUB_TOKEN`으로 폴백합니다.
- scheduled run은 `LLM_PROVIDER`/`LLM_MODEL`/`LLM_FALLBACK_MODELS` repo variable을 읽지 않고
  code default를 따릅니다. 이 값들은 `workflow_dispatch` 수동 실행에서만 runtime env로
  전달됩니다.

자세한 model routing은 [[llm-provider-operation]]을 보세요.

## PR 기반 발행

- PR 기반 발행 모델을 유지합니다.
- generated newsletter를 `main`에 직접 push하지 않습니다.
- workflow gate에서 `npm run test`와 `npm run validate`를 제거하지 않습니다.
- scheduled run은 정책이 명시적으로 허용하지 않는 한 Pro 모델을 자동으로 쓰지 않습니다.
- failed/reviewable run의 artifact upload는 보존합니다.
- workflow가 쓰는 경로를 바꾸면 script·docs·test를 함께 갱신합니다.

발행 흐름은 [[review-pr-publish-flow]]와 [[publish-safety-contract]]를 보세요.

## Publication-state label

PR에 붙이는 상태 label 규칙입니다.

- `publish-ready` — AI 자동 발행 기준을 통과한 PR에만 붙입니다.
- `review-only` — 기준에 못 미쳐 editor review가 필요하다는 넓은 신호입니다.
- `review-only-publication` — public newsletter files가 준비된 경우입니다.
- `diagnostics-only` — public files가 없는 경우입니다.
- `review-only-publication`과 `diagnostics-only`는 동시에 붙일 수 없습니다.

**GitHub Pages 표시 여부는 PR label로 판단하지 않습니다.** `final_publish_ready` 값으로도
판단하지 않습니다. merge된 `main`에
`articles/newsletters/YYYY-MM-DD/{index.html,newsletter.md}`와
`articles/data/newsletters.json` entry가 있는지가 기준입니다.

label 상세는 [[reason-codes-and-failure-modes]]를 보세요.

---
**출처(repo 원본):** [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)  
*마지막 갱신: 2026-07-31*
