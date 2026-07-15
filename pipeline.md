# 발행 파이프라인

뉴스 하나가 뉴스레터에 실리기까지 거치는 단계들입니다. 순서대로 한 줄로 이어져 있습니다.

두 가지 성질이 이 파이프라인의 성격을 정합니다.

- **단계마다 사람이 검토할 수 있는 파일(artifact)을 남깁니다.** 결과가 이상하면 어디서
  어긋났는지 되짚을 수 있습니다.
- **어떤 단계도 `main`에 자동 발행하지 않습니다.** 실제 발행은 사람이 PR을 merge할 때만
  일어납니다.

용어가 낯설면 [[glossary]]를 먼저 보세요.

## 단계별 흐름

### 1. 어디서 뉴스를 볼지 정한다

`src/shared/data/news-sources.json`이 출처 목록(source registry)입니다.
기계가 읽는 정본입니다. ([[shared]])

### 2. 후보를 모은다

candidate collector가 켜져 있는 출처의 RSS/HTML에서 후보를 수집합니다. ([[collector]])

그 앞에 Gemini source discovery 단계가 후보 출처를 보강합니다. ([[discovery]])

**남기는 파일:** `articles/content/collected-news/YYYY-MM-DD/`에 `candidates.json` 등 수집 결과.

### 3. 코드가 기사감을 고른다 (LLM 아님)

이 단계가 파이프라인의 핵심입니다. **LLM이 아니라** `src/generator/select/newsroom-selection.js`가
후보의 중복을 없애고 점수를 매겨 shortlist를 만듭니다. 기본 8~12개이고 상한은 12개입니다.

그다음 `article-capsules.json`의 압축본(capsule)만 LLM에게 넘깁니다. 본문 전체를 넘기지 않습니다.
([[generator-select]], [[deterministic-selection-vs-llm]])

### 4. LLM이 글을 만든다

네 역할이 순서대로 돕니다. 기본 모델은 Gemini입니다.

1. **reporter** — capsule을 받아 내용을 채웁니다. 단 코드가 정한 `selected=true` 결정은
   그대로 지켜야 합니다.
2. **editorial-plan** — shortlist 전체(selected + reserve) capsule을 보고, 기사마다 내부 계획과
   coverage 등급을 만들어 editor의 작성을 안내합니다.
   이 단계는 **건너뛸 수 없습니다.** 실패하면 파이프라인을 멈춥니다(#728).
   여기서 나온 등급 제안은 결정론 재조정의 입력이 됩니다([[coverage-authority]], #724).
3. **editor** — 한국어 초안을 씁니다.
4. **fact-checker** — 사실 확인 결과와 `must_fix` 판정을 남깁니다.

([[generator-reporter]], [[generator-editor]], [[generator-publish]], [[generator-quality]])

### 5. 발행해도 되는지 검사한다 (quality gate)

역할이 둘로 나뉘어 있습니다.

- **안전 검사**(출처·연결·hard-fail)는 코드가 합니다.
- **글이 쓸 만한지**는 fact-checker(LLM)가 판정합니다.

([[quality-gate-llm-handoff]])

**남기는 파일:** `articles/content/newsroom/YYYY-MM-DD/`에 quality-report, fact-check-report,
editor-draft, manifest 등 검토용 자료.

### 6. 정적 파일로 찍어낸다

static artifact writer가 공개 산출물을 만듭니다. ([[generator-render]])

**남기는 파일:** `articles/newsletters/YYYY-MM-DD/{newsletter.md,index.html}` 그리고
`articles/data/newsletters.json` 갱신.
주 단위로 묶는 방식은 [[weekly-newsletter-model]]에 있습니다.

### 7. 찍어낸 결과물을 다시 검사한다

`npm run validate:post-generation`이 렌더된 공개 산출물을 검사합니다.
발행 직전 마지막 관문입니다. ([[generator-validate]])

### 8. 사람이 승인해야 발행된다

검토용 PR을 만들고, 사람이 merge하면 GitHub Pages에 반영됩니다.
([[generator-publish]], [[review-pr-publish-flow]])

## 더 볼 것

- 정책 값(기준값·bucket·선정 기간)의 정본은 `src/shared/config/newsletter-policy.json`입니다.
  ([[config-driven-policy]], [[newsletter-policy-json]])
- 지켜야 할 안전 규칙은 [[publish-safety-contract]].
- 발행이 막혔을 때 원인 분류는 [[reason-codes-and-failure-modes]].
- 운영 문서 원본은 [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md), 저장소 개요는
  [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md).

## 구성 파일

- [orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)
- [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)
- [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [articles/data/newsletters.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/data/newsletters.json)  
*마지막 갱신: 2026-07-16*
