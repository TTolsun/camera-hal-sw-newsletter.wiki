# 발행 안전 계약

근거가 없는 기사는 다른 항목에서 좋은 평가를 받아도 발행할 수 없습니다.
한 가지 필수 조건만 빠져도 발행이 막히기 때문입니다.

## 품질 보고서가 통과해도 남는 조건

[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 안전 검사와 모든 기사의 발행 가능 판정을 함께 요구합니다.
[publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js)는 품질 상태가 `PASS`이고
유효한 수치인 점수가 기준 이상인지 확인합니다. 선정 결과, 사실 확인과 낡은 주장 검사를
함께 통과해야 합니다. 생성 후 검증과 이미지 감사까지 이어지는 순서는 [[review-pr-publish-flow]]에 있습니다.

## 보고서에 더 낮은 기준을 적으면

[validate-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-quality.js)는 보고서의 기준이
[[newsletter-policy-json]]의 `qualityGatePolicy.threshold`보다 낮은지 검사합니다.
이번 생성 등 엄격한 검사 대상에서는 실패합니다. 다른 과거 호는 이 차이를 경고합니다.
`REQUIRE_NEWSLETTER_QUALITY=1`이면 검사 대상 전체에 엄격한 기준을 적용합니다.

이 검사는 보고서와 정책을 대조합니다. 정책 자체를 낮추거나 검증을 약화하는 변경은
[AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md)가 금지합니다.

## 코드로 확인할 조건

[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 프롬프트만으로 안전 검사를 대체하지 않도록 합니다.
다음 검사들은 코드로 남아야 합니다.

- source binding(출처 연결)
- fact-check `must_fix`
- claim의 `evidence_id`
- 필수 필드
- composition(구성)
- stale claim(낡은 주장)
- 중복 URL

LLM의 판단과 코드의 역할은 [[quality-gate-llm-handoff]]에서 설명합니다.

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

### 공개 뉴스레터는 PR을 거친다

수집·발굴 산출물은 자동 실행에서 `main`에 들어갑니다. 공개 뉴스레터는 사람이 PR을 검토해
merge합니다. 생성 워크플로가 직접 발행하거나 자동 merge하지 않습니다. ([[agents-workflows]])

### API key는 GitHub Secrets에서만 읽는다

`GEMINI_API_KEY`와 `INTERNAL_LLM_API_KEY`는 workflow input으로 받지 않습니다.
GitHub Secrets에서만 읽고, secret을 log·artifact·PR body에 노출하지 않습니다
([.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md), "안전 규칙").

## 공개됐는지 어떻게 확인하나

PR이 만들어졌거나 `final_publish_ready`가 참이어도 아직 독자에게 공개됐다고 볼 수 없습니다.
merge된 `main`에서 [[agents-workflows]]의 주간 산출물과 인덱스를 확인한 다음
[[github-workflows]]에서 실제 배포 결과를 확인합니다.

이처럼 생성 중 기사의 근거를 확인하는 일과 배포 후 독자가 읽을 수 있는지 확인하는 일은
서로 다른 증거가 필요합니다.

관련 페이지는 [[agents-root]], [[agents-src]], [[pipeline]], [[deterministic-selection-vs-llm]],
[[config-driven-policy]]입니다.

---
**출처(repo 원본):** [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md) · [src/generator/publish/publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js) · [src/generator/validate/validate-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-quality.js)  
*마지막 갱신: 2026-12-15*
