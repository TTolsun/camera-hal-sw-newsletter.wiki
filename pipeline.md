# 발행 파이프라인

발행 파이프라인은 각 단계가 사람이 검토할 수 있는 artifact를 남기는 직렬 흐름이다. 어떤 단계도 `main`에 자동 발행하지 않으며, 실제 발행은 사람이 PR을 merge할 때만 일어난다.

1. `src/shared/data/news-sources.json` — source registry. 기계가 읽는 source of truth. ([[shared]])
2. candidate collector — enabled source의 RSS/HTML에서 후보를 수집한다. ([[collector]]) 그 앞에 Gemini source discovery 단계가 후보 출처를 보강한다. ([[discovery]])
3. `articles/content/collected-news/YYYY-MM-DD/` — `candidates.json` 등 수집 결과.
4. 결정론적 shortlist + 최종 기사 선정 — **LLM이 아니라** `src/generator/select/newsroom-selection.js`가 후보를 dedupe·점수화해 shortlist(기본 8~12개, 상한 12개)를 만들고, `article-capsules.json`의 compact capsule만 LLM에 넘긴다. ([[generator-select]], [[deterministic-selection-vs-llm]])
5. LLM reporter → editorial-plan → editor → fact-checker (default: Gemini). reporter는 capsule을 보강하되 `selected=true` 결정을 유지하고, editorial-plan은 shortlisted(selected+reserve) capsule view를 받아 기사마다 내부 editorial plan과 coverage 등급을 만들어 editor 작성을 안내하는 필수 단계로([[coverage-authority]] 결정론 재조정의 입력, #724) 실패 시 파이프라인을 멈추며(#728), editor는 한국어 초안을, fact-checker는 `must_fix` 판정을 남긴다. ([[generator-reporter]], [[generator-editor]], [[generator-publish]], [[generator-quality]])
6. quality gate — 결정론적 안전 검사(source/binding/hard-fail)는 코드가, 품질 판정은 fact-checker(LLM)가 맡는다. ([[quality-gate-llm-handoff]])
7. `articles/content/newsroom/YYYY-MM-DD/` — quality-report, fact-check-report, editor-draft, manifest 등 검토용 artifact.
8. static artifact writer — public 산출물을 만든다. ([[generator-render]])
9. `articles/newsletters/YYYY-MM-DD/{newsletter.md,index.html}` + `articles/data/newsletters.json` 갱신. (weekly 자체포함 모델은 [[weekly-newsletter-model]])
10. `npm run validate:post-generation` — 렌더된 public artifact를 검사하는 post-generation gate. ([[generator-validate]])
11. review PR 생성 → 사람 merge → GitHub Pages 반영. ([[generator-publish]], [[review-pr-publish-flow]])

정책 임계값과 bucket·selection window는 `src/shared/config/newsletter-policy.json`이 정본이다([[config-driven-policy]], [[newsletter-policy-json]]). 발행 안전 계약은 [[publish-safety-contract]], 실패 reason code는 [[reason-codes-and-failure-modes]] 참고. 상세 운영 문서는 [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md), 저장소 개요는 [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md).

## 구성 파일

- [orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)
- [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)
- [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [articles/data/newsletters.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/data/newsletters.json)  
*마지막 갱신: 2026-07-11*
