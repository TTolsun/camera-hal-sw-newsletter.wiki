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

[00 워크플로](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml)가 이미 발행된 호인지 확인합니다.
01에서 [[collector]]가 활성 출처의 후보를 수집한 뒤 02의 [[discovery]]가 보강합니다.
수집에 성공했다면 보강에 실패해도 03의 생성 단계로 넘어갑니다.

입력은 `articles/content/collected-news/YYYY-MM-DD/`에 남습니다. 수동 수집 후보와 보강 결과,
각각의 입력 정보를 기록한 파일을 구분합니다. ([[agents-articles-content]])

### 3. 코드가 기사감을 고른다

[newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)가 중복을 처리하고 점수를 매깁니다.
후보 압축 목록의 기본 상한은 [selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js)의
`SHORTLIST_CAP`입니다. 기자 단계에는 후보 압축본과 선정 맥락을 전달합니다.

[03 워크플로](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)는 생성 전 별도로 주간 선정을
비교하고 기기 우회 장부를 갱신합니다. 비교 결과를 실제 선정 결과로 쓰지 않습니다.
`NEWSROOM_ISSUE_PLANNING`을 켰을 때의 사건별 구성은 [[generator-select]]에서 설명합니다.
([[generator-select]], [[deterministic-selection-vs-llm]])

### 4. LLM이 글을 만든다

[생성 진입점](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js)의 주요 역할은 다음과 같습니다.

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

[주간 출력 모듈](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)이 발행 주에 맞춰
`articles/newsletters/YYYY-Wnn/` 아래에 HTML·Markdown·`issue.json`을 쓰고
`articles/data/newsletters-weekly.json`을 갱신합니다. 같은 주의 기사를 합치는 규칙과
대상 주 판정은 [[weekly-newsletter-model]]에 있습니다. 공개 가능한 우회 기기가 있으면
[[state-stores]]의 장부에서 확인한 표도 실립니다.

### 7. 찍어낸 결과물을 다시 검사한다

03은 공개 파일이 준비되면 `npm run validate:post-generation`을 실행합니다.
이미지 계보 감사도 따로 확인합니다. PR을 만들 수 있는 조건과 발행할 수 있는 조건은 다릅니다.
([[generator-validate]], [[review-pr-publish-flow]])

### 8. 사람이 검토하고 배포 결과를 확인한다

검토한 한국어 PR을 merge하면 Pages 배포와 영문 번역 작업이 시작됩니다. 번역은 별도 PR을 거칩니다.
새 호의 파일과 인덱스 확인 기준은 [[agents-workflows]], 영문판의 원본 대조는
[[generator-translate]]에 있습니다.

## 더 볼 것

- 정책 값(기준값·bucket·선정 기간)의 정본은 `src/shared/config/newsletter-policy.json`입니다.
  ([[config-driven-policy]], [[newsletter-policy-json]])
- 지켜야 할 안전 규칙은 [[publish-safety-contract]].
- 발행이 막혔을 때 원인 분류는 [[reason-codes-and-failure-modes]].
- 운영 문서 원본은 [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md), 저장소 개요는
  [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md).

## 관련 파일

- [orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)
- [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)
- [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js) · [.github/workflows/newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml) · [articles/data/newsletters-weekly.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/data/newsletters-weekly.json)  
*마지막 갱신: 2026-12-15*
