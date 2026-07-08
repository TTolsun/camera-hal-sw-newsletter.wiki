# 결정론적 선정 vs LLM

어떤 candidate가 main article **자격**이 되는지(source-binding/evidence/cap/floor/forbidden)는 LLM이 아니라 결정론적 코드가 결정한다(그 봉투 안 coverage 등급 재배치는 [[coverage-authority]]가 LLM에 위임하되 결정론 reconciler가 강제). [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/)의 `buildShortlistReport`가 후보를 점수화(`scoreCandidate`)·중복 제거·선정 window(primary/fallback/reference)로 분할한 뒤, `selectFinalArticlesFromPool`로 최종 main article을 고른다([newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)).

선정 결과는 [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)의 `buildArticleCapsuleReport`가 압축된 `article-capsules.json`(capsule당 약 700-1200 token 목표)으로 변환해 LLM에 넘긴다. capsule에는 본문 텍스트가 잘려 들어가고(`compactText`), `main_article_readiness` blocker와 `do_not_claim` 가드레일, source quality 필드가 함께 실린다.

LLM(default: Gemini)은 이 capsule을 받아 내용을 보강하고 초안을 작성할 뿐이며, source binding과 hard blocker에 대한 최종 방어선은 결정론적 validator다. 즉 LLM은 점수·선정을 되돌릴 수 없고, capsule이 미리 표시한 readiness blocker가 발행 가능 여부의 근거로 남는다.

**경계 재정의(#724, 무조건).** [[coverage-authority]]는 이 원칙을 좁게 재정의한다: 발행가능 main *자격*(source-binding/evidence/freshness/cap/floor/forbidden)은 여전히 결정론이 정하고, 그 봉투 *안에서* coverage 등급(main/short/reference/exclude) 재배치만 LLM editorial-plan이 제안한다. 제안은 [coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 결정론 reconciler가 승급 자격 가드·cap clamp·발행 floor로 강제한다. 이 권한은 플래그 없이 항상 켜져 있다(PR #769로 무조건화).

관련: [[generator-select]](선정 코드), [[generator-validate]](결정론적 최종 방어선), [[coverage-authority]](무조건 경계 재정의), [[pipeline]], [[quality-gate-llm-handoff]].

---
**출처(repo 원본):** [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)  
*마지막 갱신: 2026-07-08*
