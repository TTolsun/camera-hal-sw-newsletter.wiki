# src/generator/select

candidate를 점수화·shortlist·최종 선정하는 결정론적 layer다. 코드가 어떤 candidate가 main 기사 **자격**이 되는지 정하고, 그 봉투 안 coverage 등급 재배치만 [[coverage-authority]]가 LLM에 위임한다([[deterministic-selection-vs-llm]]).

- [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)가 진입점이다. `buildShortlistReport`가 collect 결과를 받아 candidate를 decorate(scope·점수·freshness window 부여)하고, 중복(같은 patch 시리즈/URL/유사 title)을 합치고, selection window(primary/fallback/reference/stale)로 나눈 뒤 `MIN_FINAL_ARTICLES`~`MAX_FINAL_ARTICLES`개의 main을 고른다. reserve와 catch-up pool도 같이 만든다. 시리즈 collapse(`candidatesAreDuplicate`/`shouldPreferDuplicateCandidate`)의 그룹 키는 [[shared-common]] `article-groups.js`의 generic `seriesKey`에서 오며, lore.kernel.org 시리즈와 patchwork.libcamera.org 시리즈(REST `seriesId` + 제목 `x/N`)를 모두 커버한다(#795 이전엔 lore 전용).
- composition gate 로직(`reviewCompositionGatePasses`/`publishGatePasses`/`compositionMode`)과 composition mode 집합(`NORMAL`/`FALLBACK_COMPOSITION`/`THIN_WEEK_REVIEW`/`NEEDS_FIX`)은 [selection-composition-gates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-composition-gates.js)에 있다. 이를 호출해 `review_gate_passed`/`publish_gate_passed`/`publish_ready`/`composition_mode` 같은 snake_case 출력 키로 조립하는 곳은 [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)다.
- publish mode 판정은 [publish-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/publish-mode.js)의 `resolvePublishMode`로, composition 카운트만 보고 `DEEP`/`CONTEXT`/`QUIET`을 결정론적으로 고른다(LLM 미사용).
- 임계값은 [selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js)에 모이고, 대부분 [[newsletter-policy-json]] / [[config-driven-policy]]에서 끌어온다(`SHORTLIST_CAP=12`, `MAIN_ARTICLE_SCORE_THRESHOLD=42` 등).
- LLM에 넘기는 압축본은 [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)가 만든다. CLAUDE.md는 이를 `article-capsules.json`이라 부르는데, 코드상 실제 빌더는 `buildArticleCapsuleReport`/`buildArticleCapsule`이며 각 capsule을 `CAPSULE_TOKEN_TARGET`(700-1200 토큰)으로 줄이고 source-quality·readiness blocker·do_not_claim 가드레일을 같이 담는다.
- coverage 권한(#724, 무조건)에서 [coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 순수 함수 `reconcileCoverage`가 editorial-plan LLM의 `coverage_decision` 제안을 받아 승급 자격 가드(결정론 main-eligible만)·cap clamp(emit은 `editorial_priority` 순서 보존)·발행 floor backfill을 강제한다. 배선은 [[generator-publish]], 개념은 [[coverage-authority]] 참고.
- 이 layer의 산출물은 [[generator-reporter]]·[[generator-editor]]로 흘러가고, source binding과 hard blocker의 최종 방어선은 [[generator-quality]]·[[generator-validate]]가 맡는다([[publish-safety-contract]]).

## 구성 파일

- [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)
- [camera-release-notes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/camera-release-notes.js)
- [coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)
- [mailing-list-patch-eligibility.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/mailing-list-patch-eligibility.js)
- [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)
- [publish-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/publish-mode.js)
- [selection-candidate-fields.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-fields.js)
- [selection-candidate-scoring.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-scoring.js)
- [selection-composition-gates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-composition-gates.js)
- [selection-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-diagnostics.js)
- [selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js)
- [selection-scoring.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-scoring.js)
- [stage-status-tracker.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/stage-status-tracker.js)

---
**출처(repo 원본):** [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/)  
*마지막 갱신: 2026-07-14*
