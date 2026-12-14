# 시스템 개요

뉴스레터 초안이 멀쩡하고 PR도 열렸는데, 이번 호를 공개할 수 없는 경우가 있습니다.
예를 들어 주간 페이지를 쓰다가 실패하면 예전 페이지가 남아 있어도 이번 실행은 실패입니다.
그래서 운영자는 초안과 함께 **이번 실행의 판정과 실제 출력 파일**을 봅니다.

## 무엇을 만드는 곳인가

카메라 소프트웨어 엔지니어를 위한 **주간 뉴스레터 사이트**와,
그 뉴스레터를 **자동으로 만들어 내는 프로그램**이 한곳에 있습니다.

다루는 주제는 안드로이드 카메라 쪽 기술입니다.
AOSP Camera Framework, Camera HAL, Camera Driver, V4L2·libcamera, ISP·image sensor,
SoC platform 뉴스를 모읍니다.

용어가 낯설면 [[glossary]]를 먼저 보세요.

파일은 크게 둘로 나뉩니다.

- `articles/` — 사람들이 보는 결과물(뉴스레터 페이지, 이미지, 사이트 데이터).
- `src/` — 그 결과물을 만들어 내는 코드와 검사 도구 전부.

## 한 줄로 요약하면

> **뉴스를 모아서 → 코드가 기사감을 고르고 → LLM이 글을 쓰고 → 코드가 안전한지 검사한 뒤 →
> 사람이 승인해야 발행됩니다.**

실제 단계는 이렇습니다.

```
src/shared/data/news-sources.json (source registry, source of truth)
  -> candidate collector            -> articles/content/collected-news/YYYY-MM-DD/
  -> optional source discovery
  -> shortlist -> reporter -> editorial plan -> coverage reconciliation
  -> editor / fact-checker -> quality gate -> articles/content/newsroom/YYYY-MM-DD/
  -> weekly output -> articles/newsletters/YYYY-Wnn/{newsletter.md,index.html,issue.json}
                   -> articles/data/newsletters-weekly.json
  -> validate:post-generation       -> review PR -> (human merge) -> GitHub Pages
```

날짜는 수집·검토 기록을 찾을 때, 주차는 공개 페이지를 찾을 때 씁니다.
[주간 출력 계약](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)은 기존 일자별 주소도 보존합니다.
한국어 호가 병합되면 [[generator-translate]]가 별도 영문 PR을 준비합니다.
실행 순서와 각 단계의 파일은 [[pipeline]]에서 확인할 수 있습니다.

## 이해의 열쇠 넷

### 1. 후보는 어디서 좁혀지는가

수집 단계의 LLM은 다음 단계로 보낼 후보를 추립니다. 이때 선택돼도 본문 기사 자격이 생기지는 않습니다.
[[generator-select]]가 날짜와 출처, 주제, 점수로 후보를 추리고 reporter가 기사 재료를 채웁니다.

### 2. 편집 계획은 무엇을 바꾸는가

편집 계획은 어떤 후보를 본문에 실을지 제안합니다. 이 제안으로 예비 후보가 올라갈 수도 있습니다.
[재조정 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)가 승급 자격과 기사 수 제한을 적용합니다.
확정된 기사를 쓰는 editor에게는 이 결정을 다시 내릴 권한이 없습니다.
[[coverage-authority]]에서 후보 한 건을 따라가 보세요.

### 3. 마지막 방어선은 다시 코드다

출처 연결이 끊겼거나, 출처가 없거나, source gap이 남았거나,
fact-check가 `must_fix`를 냈거나, 중복이거나, 링크가 깨졌으면 코드가 발행을 막습니다.

**다만 글이 쓸 만한지에 대한 판정만은 fact-checker(LLM)에게 맡깁니다.**
그건 코드가 셀 수 있는 게 아니거든요. ([[quality-gate-llm-handoff]])

### 4. PR이 만들어졌다고 발행 준비가 끝난 게 아니다

검토용 파일과 PR 본문이 생겼다는 사실과,
발행해도 될 품질이라는 사실은 별개입니다.
[최종 판정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)에서 `final_publish_ready`가 거짓이면
[[reason-codes-and-failure-modes]]에서 검토 가능한 출력과 진단 전용 상태를 구분하세요.

## 절대 하지 않기로 한 것들

약화하면 안 되는 규칙입니다. 근거는 [[publish-safety-contract]]에 있습니다.

- **어떤 단계도 `main`에 자동 발행하지 않습니다.** 실제 발행은 사람이 승인한 PR을 `main`에
  merge할 때만 일어납니다. ([[review-pr-publish-flow]])
- 출처 없는 main 기사를 발행하지 않습니다. 날짜 근거 없이 watch/reference를 main으로
  올리지 않습니다.
- 기사 이미지를 아무 URL로나 바꾸지 않습니다. 정해진 resolver와 `assets/images/fallback/` 계약을
  따릅니다.
- 검사를 통과시키려고 quality gate나 기준값을 낮추지 않습니다.
- `GEMINI_API_KEY`/`INTERNAL_LLM_API_KEY`는 GitHub Secrets에서만 읽습니다.

> **표기 주의.** 이미지 fallback의 실제 디스크 경로는 `articles/assets/images/fallback/`입니다.
> AGENTS.md는 약식으로 적습니다.

## 코드는 어떻게 나뉘어 있나

`src/` 아래는 네 덩어리입니다. 역할 경계는 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)에 있습니다.
(예전 이름 `core`는 `shared`로 바뀌었습니다.)

- **`src/shared/**`** — 여러 곳에서 함께 쓰는 공통 기반입니다. 실제 하위 디렉터리는
  `adapters/`, `cli/`, `collect/`, `common/`, `config/`, `data/`, `domain/`, `evidence/`,
  `llm/`, `render/`, `sources/`, `test/`, `validate/`, `tooling/`입니다. ([[shared]])
- **`src/collector/**`** — 후보 수집. ([[collector]])
- **`src/discovery/**`** — 후보 보강(링크 파생 후보·seed 근거, Gemini 사용). ([[discovery]])
- **`src/generator/**`** — 뉴스레터를 만드는 본체입니다. 실제 하위 디렉터리는
  `select/`, `reporter/`, `editor/`, `quality/`, `repair/`, `diagnostics/`, `render/`,
  `translate/`, `validate/`, `publish/`, `test/`입니다.
  ([[generator-select]], [[generator-reporter]], [[generator-editor]], [[generator-quality]],
  [[generator-repair]], [[generator-render]], [[generator-validate]], [[generator-publish]])

## 정책 값은 코드에 박혀 있지 않다

기사 개수, bucket 분류, 선정 기간, hard-fail 조건 같은 값은 코드에 없습니다.
`src/shared/config/newsletter-policy.json` 하나가 정본입니다.

정책을 바꾸고 싶으면 코드가 아니라 그 JSON을 고칩니다.
([[config-driven-policy]], [[newsletter-policy-json]])

## 어느 결과를 믿을 수 있나

초안은 무엇을 썼는지, 검증 보고서는 무엇을 확인했는지 알려 줍니다.
실제 공개 여부를 판단할 때는 두 기록을 같은 실행의 주간 파일과 대조하세요.

## 다음에 읽을 것

- 처음이라면 → [[glossary]](용어) → [[pipeline]](단계 순서)
- 규칙의 근거가 궁금하면 → [[claude-md]], [[agents-root]], [[newsroom-workflow]]
- 코드를 변경하기 전에는 [[change-impact]]에서 관련 결정과 회귀 테스트를 확인하세요.
- 전체 페이지 목록 → [[Home]]

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js) · [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js) · [.github/workflows/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/.github/workflows/)  
*마지막 갱신: 2026-12-15*
