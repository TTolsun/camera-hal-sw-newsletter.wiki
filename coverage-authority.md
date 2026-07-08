# LLM coverage 권한 (#724)

editorial-plan LLM이 만드는 `coverage_decision`(main_article/short_mention/reference_only/exclude)을 **결정론 재조정 스테이지**를 거쳐 실제 main-set composition에 반영하는 기능이다(#724). 초기 슬라이스는 runtime 플래그 뒤에서 랜딩했으나(PR #766), 이후 **플래그 `NEWSROOM_LLM_COVERAGE_AUTHORITY`를 제거하고 무조건(unconditional) 항상 켜지도록 승격**됐다(PR #769). 발행안전 계약을 바꾸는 슬라이스지만, 결정론 reconciler가 아래 불변식을 강제하므로 hard blocker와 발행 floor는 보존된다.

## 경계 재정의

이 기능이 [[deterministic-selection-vs-llm]]의 원칙을 재정의한다. 종전 "어떤 candidate를 main으로 낼지는 전부 결정론"에서:

- **발행가능 main *자격***(source-binding/evidence/freshness/cap/floor/forbidden bucket)은 **여전히 결정론**이 결정한다. hard blocker는 [[generator-quality]]·[[generator-validate]]가 그대로 담당하며 재조정은 이를 우회하지 못한다([[publish-safety-contract]]).
- 그 결정론적으로 허용된 봉투 *안에서* **coverage 등급 재배치**(main/short/reference/exclude)만 LLM이 *제안*하고, 결정론 reconciler가 불변식을 강제한다.

## 재조정 모듈 (순수 함수)

[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 `reconcileCoverage({ shortlistReport, editorialPlanReport })`가 LLM 제안을 받아 세 불변식을 강제한다:

1. **승급 자격 가드** — tier=main 제안은 결정론적으로 main-eligible한 후보(`main_article_source_allowed===true` ∧ `main_article_score_eligible!==false` ∧ 비-forbidden 버킷)에만 허용. 위반은 main에서 제외 → LLM은 결정론이 자격을 주지 않은 후보를 main으로 못 올린다.
2. **cap clamp** — `mainArticleCount.max`·`supportingMainMaxAllowed`·forbidden 규칙. 생존 후보는 impact→deterministic_score로 고르되, **emit 순서는 결정론 `editorial_priority` 입력 순서를 보존**한다(리드 기사가 뒤집히지 않게).
3. **발행가능 floor backfill** — main < `mainArticleCount.min`이면 결정론 최고점 후보로 채워 LLM이 뉴스레터를 발행불가로 만들지 못하게 한다.

LLM 4등급 중 이 슬라이스는 **`main_article`만 main으로 매핑**하고 `short_mention`/`reference_only`/`exclude`는 "main 아님"으로 collapse한다(상호 구분은 diff 아티팩트에만 기록). 참고자료(reference) 섹션은 [[generator-render]]의 기존 결정론 로직을 유지한다.

## 파이프라인 배선

[[generator-publish]]의 `gemini-newsroom-newsletter.js`가 editorial-plan과 editor 사이에서 **항상** 재조정을 실행한다. 재조정 입력은 항상 **pristine 결정론 baseline(`primary_selected_articles`)**이라 attempt 재시도에도 누적되지 않는다(교차-attempt 안전, retry-idempotent). 매 실행에서:

- `reconcileCoverage`를 호출하고 결과 diff를 항상 `coverage-reconciliation.json`(결정론 편성 vs LLM 제안 vs 재조정 diff)로 기록,
- `shortlistReport.selected_articles`를 재조정 집합으로 교체하고 승급된 reserve를 `reserve_candidates`에서 제거,
- `composition_summary`를 재계산하고 `publish_ready`를 결정론 값에서 **단조 하향**만 한다(재조정 편성이 composition/publish 게이트를 못 넘으면 false — 결정론 편성 불변식을 재조정이 우회하지 못하게),
- **reporter 선택을 재조정 main-set에 재동기화**한다(`syncReporterSelectionToMain`). 이것이 없으면 editor/fact-check/repair/completion/judge(전부 reporter 선택 캡슐 소비)가 재조정 前 집합을 작성·검증해 발행 콘텐츠가 게이트가 승인한 편성과 어긋난다,
- `article-capsules.json`을 재조정 집합으로 다시 빌드한다.

editorial-plan 입력은 항상 `shortlisted`(selected+reserve) view를 받아 승급 후보까지 등급을 매긴다([orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)). coverage 권한이 무조건 켜져 있어 별도 토글 분기는 없다(경계 계약은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)).

## 슬라이스 경계

이 슬라이스는 **main 집합 권한만** 배선한다. 참고자료 섹션 위임(`reference_only` vs `exclude` 실제 구분)은 [[generator-render]] 결정론 로직에 남아 있다(별도 후속 범위).

관련: [[deterministic-selection-vs-llm]], [[generator-select]], [[generator-publish]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)  
*마지막 갱신: 2026-07-08*
