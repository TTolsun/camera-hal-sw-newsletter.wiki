# LLM coverage 권한 (#724)

**LLM에게 "이 뉴스는 크게 다루자, 저건 짧게 언급만 하자"를 제안할 권한을 준 기능**입니다.
다만 제안일 뿐이고, 코드가 규칙에 맞는지 검사해 반영합니다.

LLM(editorial-plan 단계)이 후보마다 `coverage_decision`을 냅니다. 값은 넷입니다.
`main_article` / `short_mention` / `reference_only` / `exclude`.
이 제안은 **결정론 재조정 단계**를 거쳐야만 실제 main 기사 구성에 반영됩니다.

발행 안전 계약을 건드리는 기능이지만, 재조정기가 아래 불변식을 강제하므로
hard blocker(차단 사유)와 발행 하한은 그대로 보존됩니다.

## 경계를 어떻게 다시 그었나

이 기능은 [[deterministic-selection-vs-llm]]의 원칙을 좁게 재정의합니다.
예전에는 "무엇을 main으로 낼지는 전부 코드가 정한다"였습니다. 지금은 이렇게 나뉩니다.

- **자격은 여전히 코드가 정합니다.** 출처 연결·근거·최신성·상한·하한·금지 분류가 기준입니다.
  hard blocker는 [[generator-quality]]와 [[generator-validate]]가 그대로 담당하고,
  **재조정은 이것들을 우회하지 못합니다**([[publish-safety-contract]]).
- **코드가 이미 허용한 범위 *안에서* 등급 재배치만 LLM이 제안합니다.**
  그 제안을 결정론 재조정기가 검사해 불변식을 강제합니다.

## 재조정기가 강제하는 세 가지

[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의
`reconcileCoverage({ shortlistReport, editorialPlanReport })`가 이 일을 합니다. 순수 함수입니다.

### 1. 승급 자격 확인

`tier=main` 제안은 **코드가 이미 main 자격을 준 후보에만** 허용합니다. 조건은 셋 다 만족입니다.

- `main_article_source_allowed === true`
- `main_article_score_eligible !== false`
- 금지 분류(forbidden bucket)가 아님

위반하면 main에서 제외합니다. 즉 **LLM은 코드가 자격을 주지 않은 후보를 main으로 못 올립니다.**

### 2. 상한 자르기

`mainArticleCount.max`, `supportingMainMaxAllowed`, 금지 분류 규칙을 적용합니다.

상한을 넘으면 살아남을 후보를 impact 순으로, 같으면 `deterministic_score` 순으로 고릅니다.
단 **내보내는 순서는 결정론 `editorial_priority` 입력 순서를 그대로 지킵니다.**
리드 기사가 뒤집히지 않게 하기 위해서입니다.

### 3. 발행 하한 채우기

main 기사 수가 `mainArticleCount.min`보다 적으면 코드가 뽑은 최고점 후보로 채웁니다.
**LLM이 기사를 다 빼버려 뉴스레터를 발행 불가로 만드는 것을 막습니다.**

## 이 기능이 다루는 범위

LLM이 내는 등급은 넷이지만, **이 기능은 `main_article`만 main으로 반영합니다.**
`short_mention`/`reference_only`/`exclude`는 모두 "main 아님"으로 합칩니다.
셋을 서로 구분한 정보는 diff 산출물에만 기록됩니다.

참고자료(reference) 섹션은 [[generator-render]]의 기존 결정론 로직을 그대로 씁니다.
즉 `reference_only`와 `exclude`의 실제 구분은 아직 이 기능의 범위가 아닙니다(별도 후속 과제).

## 파이프라인 어디에 붙어 있나

[[generator-publish]]의 `gemini-newsroom-newsletter.js`가 **editorial-plan과 editor 사이에서
항상** 재조정을 실행합니다.

재조정의 입력은 늘 **손대지 않은 결정론 기준값**(`primary_selected_articles`)입니다.
그래서 재시도해도 결과가 누적되지 않습니다(retry-idempotent).

매 실행에서 다음을 합니다.

1. `reconcileCoverage`를 호출하고, 결과 diff를 `coverage-reconciliation.json`에 항상 기록합니다.
   (결정론 편성 / LLM 제안 / 재조정 diff)
2. `shortlistReport.selected_articles`를 재조정 결과로 교체하고, 승급된 후보를
   `reserve_candidates`에서 제거합니다.
3. `composition_summary`를 다시 계산합니다. `publish_ready`는 결정론 값에서 **낮추기만 합니다.**
   재조정 결과가 관문을 못 넘으면 false가 되며, 반대로 올리지는 않습니다.
4. **reporter 선택을 재조정된 main 집합에 다시 맞춥니다**(`syncReporterSelectionToMain`).
   이게 없으면 editor·fact-check·repair·completion·judge가(모두 reporter 선택 capsule을 씁니다)
   재조정 전 집합을 기준으로 글을 쓰고 검증해서, **발행되는 내용이 관문이 승인한 편성과
   어긋납니다.**
5. `article-capsules.json`을 재조정 결과로 다시 만듭니다.

editorial-plan에 넘기는 입력은 항상 shortlist 전체(selected + reserve) 화면입니다. 그래야 승급
후보에도 등급을 매길 수 있습니다([orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)).

## 바뀌어 온 과정

- 처음에는 runtime 플래그 뒤에서 동작했습니다(PR #766).
- 이후 플래그 `NEWSROOM_LLM_COVERAGE_AUTHORITY`를 제거하고 **항상 켜지도록** 바꿨습니다(PR #769).
  그래서 지금 코드에는 켜고 끄는 분기가 없습니다. 경계 계약의 정본은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)입니다.

관련: [[deterministic-selection-vs-llm]], [[generator-select]], [[generator-publish]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)  
*마지막 갱신: 2026-07-16*
