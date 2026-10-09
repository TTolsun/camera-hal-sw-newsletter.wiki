# 시스템 개요

여기는 **LLM이 기사를 쓰는 뉴스레터**입니다.

그런데 LLM은 무엇을 쓸지 못 정합니다.
발행 여부도 못 정합니다.
발행 버튼은 아예 손도 못 댑니다.

요즘 만드는 방식과는 반대로 갑니다.
이 저장소를 이해하는 건, 왜 이렇게까지 했는지를 이해하는 일에 가깝습니다.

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
  -> deterministic shortlist + final article selection (NOT the LLM)
  -> LLM reporter / editor / fact-checker (default: Gemini)
  -> quality gate                   -> articles/content/newsroom/YYYY-MM-DD/ (review artifacts)
  -> static artifact writer         -> articles/newsletters/YYYY-MM-DD/{newsletter.md,index.html} + articles/data/newsletters.json
  -> validate:post-generation       -> review PR -> (human merge) -> GitHub Pages
```

여기에 눈에 잘 안 띄는 성질이 하나 있습니다.

**각 단계는 사람이 검토할 수 있는 파일(artifact)을 남깁니다.**

결과가 이상하면 어느 단계에서 어긋났는지 되짚을 수 있다는 뜻입니다.
단계별 흐름은 [[pipeline]]에 있습니다.

## 이해의 열쇠 넷

### 1. 무엇을 기사로 낼지는 LLM이 아니라 코드가 정한다

`src/generator/select/`의 코드가 후보에 점수를 매기고 추립니다.
그다음 압축본(`article-capsules.json`)만 LLM에게 넘깁니다.

원본이 아니라 압축본입니다. 그리고 LLM은 이 결정을 되돌릴 수 없습니다.
([[deterministic-selection-vs-llm]])

### 2. LLM은 채우는 역할이다

reporter·editor·fact-checker는 요약과 tag, 근거를 채우고 한국어 초안을 씁니다.

하지만 코드가 정한 `selected=true`(최종 기사) 결정은 그대로 따라야 합니다.

### 3. 마지막 방어선은 다시 코드다

출처 연결이 끊겼거나, 출처가 없거나, source gap이 남았거나,
fact-check가 `must_fix`를 냈거나, 중복이거나, 링크가 깨졌으면 코드가 발행을 막습니다.

**다만 글이 쓸 만한지에 대한 판정만은 fact-checker(LLM)에게 맡깁니다.**
그건 코드가 셀 수 있는 게 아니거든요. ([[quality-gate-llm-handoff]])

### 4. PR이 만들어졌다고 발행 준비가 끝난 게 아니다

검토용 파일과 PR 본문이 생겼다는 사실과,
발행해도 될 품질이라는 사실은 별개입니다(PR-creation success ≠ publish-ready).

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
> CLAUDE.md와 AGENTS.md는 약식으로 적습니다.

## 코드는 어떻게 나뉘어 있나

`src/` 아래는 네 덩어리입니다. 코드로 확인한 결과이며 CLAUDE.md 서술과 일치합니다.
(예전 이름 `core`는 `shared`로 바뀌었습니다.)

- **`src/shared/**`** — 여러 곳에서 함께 쓰는 공통 기반입니다. 실제 하위 디렉터리는
  `adapters/`, `cli/`, `collect/`, `common/`, `config/`, `data/`, `domain/`, `evidence/`,
  `llm/`, `render/`, `sources/`, `test/`, `validate/`, `tooling/`입니다. ([[shared]])
- **`src/collector/**`** — 후보 수집. ([[collector]])
- **`src/discovery/**`** — 후보 보강(링크 파생 후보·seed 근거, Gemini 사용). ([[discovery]])
- **`src/generator/**`** — 뉴스레터를 만드는 본체입니다. 실제 하위 디렉터리는
  `select/`, `reporter/`, `editor/`, `quality/`, `repair/`, `diagnostics/`, `render/`,
  `validate/`, `publish/`, `test/`입니다.
  ([[generator-select]], [[generator-reporter]], [[generator-editor]], [[generator-quality]],
  [[generator-repair]], [[generator-render]], [[generator-validate]], [[generator-publish]])

## 정책 값은 코드에 박혀 있지 않다

기사 개수, bucket 분류, 선정 기간, hard-fail 조건 같은 값은 코드에 없습니다.
`src/shared/config/newsletter-policy.json` 하나가 정본입니다.

정책을 바꾸고 싶으면 코드가 아니라 그 JSON을 고칩니다.
([[config-driven-policy]], [[newsletter-policy-json]])

## 그래서 이 시스템의 결론은

여기서 LLM이 못 하는 일 목록이 긴 건, LLM을 못 믿어서가 아닙니다.

**틀렸을 때 되돌릴 수 있는 것과 없는 것을 갈랐기 때문입니다.**

어색한 문장은 고치면 됩니다.
출처 없는 기사가 나가면 그 뉴스레터의 신뢰는 돌아오지 않습니다.

그래서 되돌릴 수 있는 일은 LLM에게 열어주고,
되돌릴 수 없는 일은 코드와 사람이 붙잡고 있습니다.

## 다음에 읽을 것

- 처음이라면 → [[glossary]](용어) → [[pipeline]](단계 순서)
- 규칙의 근거가 궁금하면 → [[claude-md]], [[agents-root]], [[newsroom-workflow]]
- 전체 페이지 목록 → [[Home]]

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/) · [src/generator/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/)  
*마지막 갱신: 2026-10-09*
