# LLM coverage 권한 (#724)

editorial-plan LLM이 만드는 `coverage_decision`(main_article/short_mention/reference_only/exclude)을 **결정론 재조정 스테이지**를 거쳐 실제 main-set composition에 반영하는 기능이다(#724, PR #766 merge=`8d0c923`, 2026-07-07). 발행안전 계약을 바꾸는 가장 민감한 슬라이스라 **runtime 플래그 `NEWSROOM_LLM_COVERAGE_AUTHORITY`(default OFF) 뒤**에 있고, **현재는 OFF라 프로덕션 동작이 변하지 않는다.**

## 경계 재정의

이 기능이 [[deterministic-selection-vs-llm]]의 원칙을 재정의한다. 종전 "어떤 candidate를 main으로 낼지는 전부 결정론"에서:

- **발행가능 main *자격***(source-binding/evidence/freshness/cap/floor/forbidden bucket)은 **여전히 결정론**이 결정한다. hard blocker는 [[generator-quality]]·[[generator-validate]]가 그대로 담당하며 재조정은 이를 우회하지 못한다([[publish-safety-contract]]).
- 그 결정론적으로 허용된 봉투 *안에서* **coverage 등급 재배치**(main/short/reference/exclude)만 LLM이 *제안*하고, 결정론 reconciler가 불변식을 강제한다.

## 재조정 모듈 (순수 함수)

[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 `reconcileCoverage`가 LLM 제안을 받아 세 불변식을 강제한다:

1. **승급 자격 가드** — tier=main 제안은 결정론적으로 main-eligible한 후보(`main_article_source_allowed===true` ∧ `main_article_score_eligible!==false` ∧ 비-forbidden 버킷)에만 허용. 위반은 main에서 제외 → LLM은 결정론이 자격을 주지 않은 후보를 main으로 못 올린다.
2. **cap clamp** — `mainArticleCount.max`·`supportingMainMaxAllowed`·forbidden 규칙. 생존 후보는 impact→deterministic_score로 고르되, **emit 순서는 결정론 `editorial_priority` 입력 순서를 보존**한다(리드 기사가 뒤집히지 않게).
3. **발행가능 floor backfill** — main < `mainArticleCount.min`이면 결정론 최고점 후보로 채워 LLM이 뉴스레터를 발행불가로 만들지 못하게 한다.

LLM 4등급 중 이 슬라이스는 **`main_article`만 main으로 매핑**하고 `short_mention`/`reference_only`/`exclude`는 "main 아님"으로 collapse한다(상호 구분은 diff 아티팩트에만 기록). 참고자료(reference) 섹션은 [[generator-render]]의 기존 결정론 로직을 유지한다.

## 파이프라인 배선

[[generator-publish]]의 `gemini-newsroom-newsletter.js`가 editorial-plan과 editor 사이에 재조정을 삽입한다. 재조정 입력은 항상 **pristine 결정론 baseline(`primary_selected_articles`)**이라 attempt 재시도에도 누적되지 않는다(교차-attempt 안전, 적대적 리뷰로 검증됨). 플래그 ON일 때만:

- `shortlistReport.selected_articles`를 재조정 집합으로 교체하고 승급된 reserve를 `reserve_candidates`에서 제거,
- `composition_summary`를 재계산하고 `publish_ready`를 **단조 하향**만 한다(재조정 편성이 composition/publish 게이트를 못 넘으면 false),
- `article-capsules.json`을 재조정 집합으로 다시 빌드,
- editorial-plan 입력도 ON에서만 `shortlisted`(selected+reserve) view를 받아 승급 후보까지 등급을 매긴다([orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)의 `editorialPlanCapsuleView`).

플래그 OFF는 `shortlistReport`/capsule/editorial-plan 입력을 전혀 건드리지 않아 현행과 바이트 동일하다. 재조정 결과는 항상 `coverage-reconciliation.json`(결정론 편성 vs LLM 제안 vs 재조정 diff)로 기록된다.

## 재개 가능한 롤아웃 상태 (이 기능은 아직 "완료"가 아니다)

코드 슬라이스는 **OFF로 랜딩만** 됐다. 기능이 실제로 작동하려면 아래가 남았다(언제든 여기서 재개):

1. **플래그를 워크플로에 배선** — 현재 `NEWSROOM_LLM_COVERAGE_AUTHORITY`는 [runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)에서 파싱만 되고 어떤 워크플로 env에도 연결돼 있지 않다. 프로덕션 A/B를 켜려면 workflow_dispatch 입력→env 배선이 선행이다. (로컬은 `NEWSROOM_LLM_COVERAGE_AUTHORITY=true npm.cmd run generate`로 즉시 실행 가능.)
2. **프로덕션 A/B** — ON vs OFF를 ≥2 주기 돌려 각 run의 `coverage-reconciliation.json` diff가 "사람 리뷰어에게 방어 가능"한지 + 안전 불변식 무회귀를 확인한다("더 낫다"는 증명은 요구 안 함 — 동기가 버그 수정이 아니라 #700 설계 완성).
3. **default ON 승격** — 승인 후에만 `DEFAULT_RUNTIME_CONFIG.newsroomLlmCoverageAuthority`를 `true`로(별도 커밋).
4. **Phase 2(별도)** — 참고자료 섹션 위임(`reference_only` vs `exclude` 실제 구분)은 이 슬라이스에서 제외했다.

정본 스펙/계획: [design](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/superpowers/specs/2026-07-07-issue-724-llm-coverage-authority-design.md) · [plan](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/superpowers/plans/2026-07-07-issue-724-llm-coverage-authority.md). 이슈 #724는 이 롤아웃을 추적하기 위해 OPEN 유지.

관련: [[deterministic-selection-vs-llm]], [[generator-select]], [[generator-publish]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [docs/superpowers/specs/2026-07-07-issue-724-llm-coverage-authority-design.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/superpowers/specs/2026-07-07-issue-724-llm-coverage-authority-design.md)  
*마지막 갱신: 2026-07-07*
