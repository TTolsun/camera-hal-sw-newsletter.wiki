# 발행 안전 계약

막히면 누구나 같은 생각을 합니다.

"기준을 조금만 낮추면 되지 않나."

이 저장소에서 그 길은 두 번 막혀 있습니다.
한 번은 관문의 생김새로, 한 번은 코드로.

## 첫 번째 벽: 관문 대부분이 점수가 아닙니다

[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 발행 관문이 다음의 참/거짓 판정이라고 못박습니다.

> (안전 검사 통과) AND (모든 기사가 publishable)

점수가 아니라 AND입니다. 출처가 없으면 없는 것이고, 조금 있는 건 없습니다.
여기엔 낮출 눈금이 아예 없습니다.

## 두 번째 벽: 눈금이 있는 곳은 낮추면 걸립니다

눈금이 하나 남아 있긴 합니다. `qualityGatePolicy.threshold`(`60`)입니다.
발행 준비(`final_publish_ready`)는 이 점수도 넘어야 합니다([[quality-gate-llm-handoff]]).

그럼 이 값을 낮추면 될까요. 안 됩니다.

`validate-quality.js`에 **하향 방지 가드**가 있습니다.
리포트가 자기 `threshold`를 정책값보다 낮게 들고 오면 검증이 실패합니다.

즉 "기준을 낮추지 마라"는 당부가 아니라 **코드로 강제된 계약**입니다.

발행 안전성이 최우선이고, 검증을 약화하지 않습니다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙").
safety hard blocker, source integrity, fact-checker의 유용성 판정 관문은 약화하지 않습니다.

## 그럼 "LLM에게 잘 시키면 되지 않나"

이게 두 번째로 나오는 생각입니다.
그리고 이것도 답이 될 수 없습니다.

[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 **prompt만으로 안전 검사를 대체하지 말라**고 못박습니다.
다음 검사들은 코드로 남아야 합니다.

- source binding(출처 연결)
- fact-check `must_fix`
- claim의 `evidence_id`
- 필수 필드
- composition(구성)
- stale claim(낡은 주장)
- 중복 URL

이유는 한 줄입니다.

**최종 방어선은 결정론적 validator**입니다. LLM이 아닙니다.

## 그래서 절대 하지 않기로 한 것들

여기부터는 목록입니다. **절대 약화하면 안 되는 규칙**들이고, 협상 대상이 아닙니다.

규칙의 정본은 폴더별로 나뉜 `AGENTS.md` 파일들입니다. 이 페이지는 그 조항들을 모아 설명합니다.
용어가 낯설면 [[glossary]]를 보세요.

### 근거 없는 기사를 내지 않는다

다음 셋은 발행하지 않습니다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙";
[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)의 Source Policy).

- 출처가 없는 main 기사.
- 날짜 근거(dated evidence) 없이 main으로 올라간 watch/reference page.
- source gap이 남아 있는 기사.

### 기사 이미지를 아무 URL로나 바꾸지 않는다

기존 image resolver와 `assets/images/fallback/` 계약을 따르고, `selectedImage`를 최종 발행
가능한 경로로 취급합니다([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md), "저장소 전체 원칙").

### `main`에 직접 push하지 않는다

발행은 PR 기반입니다. 생성 workflow는 `main`에 직접 발행하지도, 자동으로 merge하지도 않습니다
([AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md); [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙").

### API key는 GitHub Secrets에서만 읽는다

`GEMINI_API_KEY`와 `INTERNAL_LLM_API_KEY`는 workflow input으로 받지 않습니다.
GitHub Secrets에서만 읽고, secret을 log·artifact·PR body에 노출하지 않습니다
([.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙").

## "발행됐다"도 선언이 아닙니다

GitHub Pages에 실제로 보이는지 판단하는 기준도 정해져 있습니다.

PR에 붙은 label이나 `final_publish_ready` 값 하나로 판단하지 않습니다.
merge된 `main`에 공개 산출물이 실제로 있는지를 봅니다.

값이 그렇다고 말하는 것과, 실제로 그런 것은 다르니까요.

## 남는 것

여기서 따라오는 결론이 두 개입니다.

- **PR이 만들어졌다고 발행 준비가 끝난 게 아닙니다**(PR-creation success ≠ publish-ready).
- **최종 방어선은 결정론적 validator**입니다. LLM이 아닙니다.

다섯 조항은 서로 다른 얘기 같지만 한 곳으로 모입니다.

발행해도 된다는 것은 **누가 선언하는 것이 아니라, 확인되는 사실**이라는 것.

그래서 우회로마다 벽이 하나씩 서 있습니다.
점수를 낮추는 길에는 하향 방지 가드가, 프롬프트로 때우는 길에는 결정론적 validator가,
값으로 우기는 길에는 merge된 `main`을 직접 보는 규칙이 있습니다.

관련 페이지: [[agents-root]], [[agents-src]], [[agents-workflows]], [[pipeline]], [[review-pr-publish-flow]], [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[config-driven-policy]].

---
**출처(repo 원본):** [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)  
*마지막 갱신: 2026-07-16*
