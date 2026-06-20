# 시스템 개요

이 저장소는 AOSP Camera Framework / Camera HAL / Camera Driver / V4L2·libcamera / ISP·image sensor / SoC platform 뉴스를 다루는 **정적 뉴스레터 사이트**와, 그 사이트를 만들어 내는 **Node.js 기반 newsroom 자동화**가 한곳에 들어 있는 저장소입니다. 공개 출력물은 모두 `articles/` 아래에 있고, 실제 구현과 tooling은 모두 `src/` 아래에 있습니다.

## 발행 파이프라인 한눈에

```
src/shared/data/news-sources.json (source registry, source of truth)
  -> candidate collector            -> articles/content/collected-news/YYYY-MM-DD/
  -> deterministic shortlist + final article selection (NOT the LLM)
  -> LLM reporter / editor / fact-checker (default: Gemini)
  -> quality gate                   -> articles/content/newsroom/YYYY-MM-DD/ (review artifacts)
  -> static artifact writer         -> articles/newsletters/YYYY-MM-DD/{newsletter.md,index.html} + articles/data/newsletters.json
  -> validate:post-generation       -> review PR -> (human merge) -> GitHub Pages
```

각 단계는 사람이 검토할 수 있는 artifact를 남깁니다. 자세한 단계별 흐름은 [[pipeline]]을 보세요.

## 핵심 아이디어

- **어떤 candidate가 main article이 될지는 LLM이 아니라 결정론적(deterministic) 코드가 정합니다.** `src/generator/select/`가 후보를 점수화·shortlist한 뒤, 압축된 `article-capsules.json`만 LLM에 넘깁니다. ([[deterministic-selection-vs-llm]])
- **LLM은 보강 역할입니다.** reporter/editor/fact-checker는 요약·tag·evidence를 채우고 한국어 초안을 쓰지만, local이 정한 `selected=true` final article 결정은 그대로 유지해야 합니다.
- **결정론적 validator가 최종 방어선입니다.** source binding과 hard blocker(출처 없음, source gap, fact-check `must_fix`, duplicate, broken URL 등)는 deterministic validator가 막습니다. 품질 판정 자체는 fact-checker(LLM)에게 맡깁니다. ([[quality-gate-llm-handoff]])
- **PR 생성 성공 ≠ 발행 준비 완료.** review artifact와 PR body가 만들어졌다는 사실은, 발행 가능한 품질을 통과했다는 사실과 별개입니다(PR-creation success ≠ publish-ready).

## 안전 원칙 요약

- **어떤 단계도 `main`에 자동 발행하지 않습니다.** 실제 발행은 사람이 승인한 PR을 `main`에 merge할 때만 일어납니다. ([[publish-safety-contract]], [[review-pr-publish-flow]])
- 출처 없는 main article, 날짜 근거 없이 main으로 승격된 watch/reference page는 발행하지 않습니다.
- article image를 임의 URL로 대체하지 않고 resolver와 `assets/images/fallback/`(실제 디스크 경로는 `articles/assets/images/fallback/`. CLAUDE.md/AGENTS.md가 약식 표기를 쓴다) 계약을 따릅니다.
- quality gate나 threshold를 통과시키려고 낮추지 않습니다.
- `GEMINI_API_KEY`/`INTERNAL_LLM_API_KEY`는 GitHub Secrets 이외의 경로에서 읽지 않습니다.

## Layer 구성

코드 확인 결과 `src/` 하위 디렉터리는 `collector`, `discovery`, `generator`, `shared`이며(과거 `core`는 `shared`로 리네임됨), CLAUDE.md 서술과 일치합니다.

- `src/shared/**` — cross-cutting 런타임과 tooling. 실제 하위: `adapters/`, `cli/`, `collect/`, `common/`, `config/`, `data/`, `domain/`, `evidence/`, `llm/`, `render/`, `sources/`, `test/`, `tooling/`, `validate/`. ([[shared]])
- `src/collector/**` — candidate 수집. ([[collector]])
- `src/discovery/**` — Gemini source discovery. ([[discovery]])
- `src/generator/**` — 실제 하위 디렉터리는 `select/`, `reporter/`, `editor/`, `quality/`, `repair/`, `diagnostics/`, `render/`, `validate/`, `publish/`, `test/`. ([[generator-select]], [[generator-reporter]], [[generator-editor]], [[generator-quality]], [[generator-repair]], [[generator-render]], [[generator-validate]], [[generator-publish]])

정책은 config 기반이며 `src/shared/config/newsletter-policy.json`이 article count·bucket·selection window·hard-fail condition의 source of truth입니다. ([[config-driven-policy]], [[newsletter-policy-json]])

자세한 내용은 [[claude-md]], [[agents-root]], [[newsroom-workflow]]를 참고하고, 전체 페이지 목록은 [[Home]]에서 확인하세요.

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/) · [src/generator/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/)  
*마지막 갱신: 2026-06-20*
