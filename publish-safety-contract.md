# 발행 안전 계약

이 저장소의 발행 안전(publish-safety) 계약은 약화할 수 없는 비협상 규칙이며, 정본은 계층화된 `AGENTS.md` 파일들이다. 핵심 규칙은 다음과 같다.

- quality gate / threshold를 통과시키려고 낮추지 않는다. 발행 안전성이 최우선이고 검증을 약화하지 않는다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙"). [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 publish gate가 numeric threshold가 아니라 `(안전 검사 통과) AND (모든 기사 publishable)`의 boolean이며 safety hard blocker·source integrity·fact-checker usefulness verdict gate를 약화하지 말라고 명시한다.
- 출처 없는 main article, dated evidence(날짜 근거) 없이 승격된 watch/reference page, source gap이 남은 article을 발행하지 않는다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙"; [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) Source Policy의 watch/reference 승격 금지).
- article image를 임의 URL로 대체하지 않는다. 기존 image resolver와 `assets/images/fallback/` 계약을 따르며 `selectedImage`를 최종 발행 가능한 경로로 취급한다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙").
- generated newsletter를 `main`에 직접 push하지 않는다. 발행은 PR 기반이고 생성 workflow가 `main`에 직접 발행하거나 자동 merge하지 않는다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md); [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙"). GitHub Pages 표시 여부는 PR label이나 `final_publish_ready` 단독 값이 아니라 merge된 `main`의 public artifact 기준으로 판단한다.
- `GEMINI_API_KEY`와 `INTERNAL_LLM_API_KEY`는 workflow input으로 받지 않고 GitHub Secrets에서만 읽으며, secret을 log/artifact/PR body에 노출하지 않는다([.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙").

코드 정합성: [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 prompt-only logic으로 safety deterministic validation(source binding, fact-check must_fix, claim evidence_id, required fields, composition, stale claim, duplicate URL)을 대체하지 말라고 못박는다. 즉 PR 생성 성공이 발행 준비 완료를 뜻하지 않으며(PR-creation success ≠ publish-ready), 최종 방어선은 deterministic validator다.

관련 페이지: [[agents-root]], [[agents-src]], [[agents-workflows]], [[pipeline]], [[review-pr-publish-flow]], [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[config-driven-policy]].

---
**출처(repo 원본):** [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)  
*마지막 갱신: 2026-06-19*
