# 발행 안전 계약

이 저장소에서 **절대 약화하면 안 되는 규칙**들입니다. 협상 대상이 아닙니다.

규칙의 정본은 폴더별로 나뉜 `AGENTS.md` 파일들입니다. 이 페이지는 그 조항들을 모아 설명합니다.
용어가 낯설면 [[glossary]]를 보세요.

## 1. 통과시키려고 기준을 낮추지 않는다

발행 안전성이 최우선이고, 검증을 약화하지 않습니다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙").

여기서 중요한 사실이 하나 있습니다. **발행 관문은 점수로 자르는 것이 아닙니다.**
[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 발행 관문이 다음의 참/거짓 판정이라고 못박습니다.

> (안전 검사 통과) AND (모든 기사가 publishable)

그래서 "점수를 조금 낮추면 통과한다"는 접근 자체가 성립하지 않습니다.
safety hard blocker, source integrity, fact-checker의 유용성 판정 관문은 약화하지 않습니다.

## 2. 근거 없는 기사를 내지 않는다

다음 셋은 발행하지 않습니다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙";
[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)의 Source Policy).

- 출처가 없는 main 기사.
- 날짜 근거(dated evidence) 없이 main으로 올라간 watch/reference page.
- source gap이 남아 있는 기사.

## 3. 기사 이미지를 아무 URL로나 바꾸지 않는다

기존 image resolver와 `assets/images/fallback/` 계약을 따르고, `selectedImage`를 최종 발행
가능한 경로로 취급합니다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙").

## 4. `main`에 직접 push하지 않는다

발행은 PR 기반입니다. 생성 workflow는 `main`에 직접 발행하지도, 자동으로 merge하지도 않습니다
([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md); [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙").

**GitHub Pages에 실제로 보이는지 판단하는 기준도 정해져 있습니다.** PR에 붙은 label이나
`final_publish_ready` 값 하나로 판단하지 않습니다. merge된 `main`에 공개 산출물이 실제로
있는지를 봅니다.

## 5. API key는 GitHub Secrets에서만 읽는다

`GEMINI_API_KEY`와 `INTERNAL_LLM_API_KEY`는 workflow input으로 받지 않습니다.
GitHub Secrets에서만 읽고, secret을 log·artifact·PR body에 노출하지 않습니다
([.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙").

## 이 계약이 코드에서 지켜지는 방식

[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 **prompt만으로 안전 검사를 대체하지 말라**고 못박습니다.
즉 "LLM에게 잘 시키면 되지 않나"는 답이 될 수 없습니다. 다음 검사들은 코드로 남아야 합니다.

- source binding(출처 연결)
- fact-check `must_fix`
- claim의 `evidence_id`
- 필수 필드
- composition(구성)
- stale claim(낡은 주장)
- 중복 URL

여기서 따라오는 결론이 두 개입니다.

- **PR이 만들어졌다고 발행 준비가 끝난 게 아닙니다**(PR-creation success ≠ publish-ready).
- **최종 방어선은 결정론적 validator**입니다. LLM이 아닙니다.

관련 페이지: [[agents-root]], [[agents-src]], [[agents-workflows]], [[pipeline]], [[review-pr-publish-flow]], [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[config-driven-policy]].

---
**출처(repo 원본):** [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)  
*마지막 갱신: 2026-07-16*
