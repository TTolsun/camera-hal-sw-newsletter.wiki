# .github/workflows/AGENTS.md

[.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)는 newsroom PR workflow와 validation workflow가 들어 있는 `.github/workflows/` 폴더의 안전 계약을 정의한다. 자세한 workflow 구성은 [[github-workflows]] 참고.

**Secret 처리.** `GEMINI_API_KEY`와 `INTERNAL_LLM_API_KEY`는 workflow input으로 받지 않고 GitHub Secrets에서만 읽으며, log·artifact·PR body에 노출하지 않는다. `NEWSROOM_PR_TOKEN`(있을 경우)도 GitHub Secrets에서만 읽고 log·artifact·PR body에 노출하지 않는다 — 이 토큰은 newsletter PR 생성용이며(기본 `GITHUB_TOKEN`으로 만든 PR은 검증 workflow가 자동 실행되지 않아 이를 보완), auto-merge나 `main` 직접 push에는 쓰지 않고, secret이 없으면 `GITHUB_TOKEN`으로 폴백한다. scheduled run은 `LLM_PROVIDER`/`LLM_MODEL`/`LLM_FALLBACK_MODELS` repo variable을 읽지 않고 code default를 따른다(이 값들은 `workflow_dispatch` 수동 실행에서만 runtime env로 전달). 자세한 model routing은 [[llm-provider-operation]] 참고.

**PR 기반 발행.** PR 기반 발행 모델을 유지하고, generated newsletter를 `main`에 직접 push하지 않는다. workflow gate에서 `npm run test`와 `npm run validate`를 제거하지 않으며, scheduled run은 정책이 명시 허용하지 않는 한 Pro 모델을 자동 사용하지 않는다. failed/reviewable run의 artifact upload는 보존한다. 발행 흐름은 [[review-pr-publish-flow]]와 [[publish-safety-contract]] 참고.

**Publication-state label.** `publish-ready`는 AI 자동 발행 기준 통과 PR에만, `review-only`는 기준 미달로 editor review가 필요한 넓은 신호로 쓴다. `review-only-publication`(public newsletter files 준비됨)과 `diagnostics-only`(public files 없음)는 동시에 붙일 수 없다. GitHub Pages 표시 여부는 PR label이나 `final_publish_ready` 값이 아니라, merge된 `main`의 `articles/newsletters/YYYY-MM-DD/{index.html,newsletter.md}`와 `articles/data/newsletters.json` entry 기준으로 판단한다. label 상세는 [[reason-codes-and-failure-modes]] 참고.

---
**출처(repo 원본):** [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)  
*마지막 갱신: 2026-06-20*
