# LLM coverage 권한 (#724)

LLM에게 편집 권한을 줬습니다.

"이 뉴스는 크게 다루자. 저건 짧게 언급만 하자."

그리고 그 권한이 할 수 있는 일을 전부 코드로 잠갔습니다.

모순처럼 들리죠. 이 페이지는 그 모순이 어떻게 성립하는지에 대한 이야기입니다.

## 권한이라고 부르지만 제안입니다

editorial-plan 단계의 LLM이 후보마다 `coverage_decision`을 냅니다.

[편집 계획 프롬프트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/newsletter-prompts.js)가 요청하는 값은 두 가지입니다.
`main_article`은 주요 기사 제안, `exclude`는 제외 제안입니다.
주요 기사 제안이 있으면 [정책 검토](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)가
각 제안을 원문과 다시 대조합니다. 검토 응답이 입력 ID를 빠뜨리거나 중복하면 실행이 중단됩니다.
검토를 마쳐도 코드의 재조정을 거쳐야 실제 주요 기사로 들어갑니다.

이건 발행 안전 계약을 건드리는 기능입니다.
그동안 "무엇을 main으로 낼지는 전부 코드가 정한다"였으니까요.

그래서 재조정기가 세 가지를 강제합니다. 그 덕에 차단 사유와 발행 하한은 그대로 보존됩니다.

## 경계를 어떻게 다시 그었나

[[deterministic-selection-vs-llm]]의 원칙이 여기서 좁게 다시 그어집니다.

- **자격은 여전히 코드가 정합니다.**
  출처 연결, 근거, 최신성, 상한, 하한, 금지 분류.
  차단 사유는 [[generator-quality]]와 [[generator-validate]]가 그대로 담당하고,
  **재조정은 이것들을 우회하지 못합니다**([[publish-safety-contract]]).
- **코드가 이미 허용한 범위 안에서만** LLM이 등급 재배치를 제안합니다.

편집자에게 지면 배치를 맡기되, 실을 수 없는 기사는 애초에 책상에 올리지 않는 것과 같습니다.

## 자물쇠 셋

[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의
`reconcileCoverage({ shortlistReport, editorialPlanReport })`가 이 일을 합니다. 순수 함수입니다.

### 하나, 자격 없는 승급은 튕겨냅니다

`tier=main` 제안은 **코드가 이미 main 자격을 준 후보에만** 허용합니다.

예비 후보를 승급할 때 다음 조건을 모두 확인합니다.

- `main_article_source_allowed === true`
- `main_article_score_eligible !== false`
- 금지 분류에 속하지 않음
- `evidence_validation_status`가 `not_checked`가 아님

위반하면 main에서 제외합니다.
**LLM은 코드가 자격을 주지 않은 후보를 main으로 못 올립니다.**

### 둘, 너무 많으면 자릅니다

전체 기사 수, 보조 기사 수, 드라이버 기사 수 상한을 지킵니다.
기본 경로는 정책의 주제 우선순위를 먼저 보고, 우선순위가 같으면 `deterministic_score`가 높은 후보를 고릅니다.
결과는 주제 우선순위로 정렬하며 같은 주제에서는 원래 입력 순서를 유지합니다.
[[generator-select]]의 사건 단위 편성 실험을 켜면 선별과 출력에 `orderEvents` 순서를 적용합니다.

### 셋, 너무 적으면 채웁니다

main 기사 수가 `mainArticleCount.min`보다 적으면 코드가 뽑은 최고점 후보로 채웁니다.

이게 왜 필요할까요.

LLM이 이것도 애매하고 저것도 약하다며 전부 `exclude`로 밀어버리면,
그 주에는 뉴스레터가 나가지 못합니다.

**LLM에게 발행을 중단시킬 권한은 주지 않았습니다.**

## 놓치기 쉬운 한 가지

재조정은 편성만 바꾸는 게 아닙니다. 뒷단 전체를 다시 맞춰야 합니다.

[[generator-publish]]의 `gemini-newsroom-newsletter.js`가 **editorial-plan과 editor 사이에서 항상**
재조정을 실행하고, 매번 다음을 합니다.

1. `reconcileCoverage`를 호출하고 diff를 `coverage-reconciliation.json`에 항상 기록합니다.
   (결정론 편성 / LLM 제안 / 재조정 diff)
2. `shortlistReport.selected_articles`를 재조정 결과로 교체하고,
   승급된 후보를 `reserve_candidates`에서 제거합니다.
3. `composition_summary`를 다시 계산합니다.
   `publish_ready`는 **낮추기만 합니다.** 재조정 결과가 관문을 못 넘으면 false가 되고,
   반대로 올라가는 일은 없습니다.
4. 재조정된 main 집합에서 뽑아 둔 요약 숫자도 같이 갱신합니다.
   `selected_article_count`, `selected_group_count`, `selected_representative_group_keys` 셋입니다.
5. **reporter 선택을 재조정된 main 집합에 다시 맞춥니다**(`syncReporterSelectionToMain`).
6. `article-capsules.json`을 재조정 결과로 다시 만듭니다.

5번이 조용하지만 중요합니다.

editor·fact-check·repair·completion·judge는 전부 reporter 선택 capsule을 씁니다.
이 재동기화가 없으면 그들이 **재조정 전 집합**을 기준으로 글을 쓰고 검증합니다.

결과는 이렇습니다.
**발행되는 내용이, 관문이 승인한 편성과 어긋납니다.**

게이트는 A를 통과시켰는데 독자는 B를 읽는 셈이죠.

같은 부류의 누락이 한 번 더 있었습니다.

editor에게는 기사 재료 말고 **배경 설명**도 함께 넘어갑니다.
그 배경 설명은 재조정 전 집합으로 만들어집니다.
그대로 넘기면 editor는 재조정에서 빠진 기사까지 자기가 다뤄야 할 대상으로 읽고,
"이건 뺐습니다"라고 스스로 선언합니다.
그 선언은 편성에 없는 기사에 대한 것이라 뒷단 셈이 어긋납니다.

그래서 editor를 부르는 자리에서 배경 설명을 재조정된 main 집합으로 좁힙니다
([gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js)의
`filterBackgroundContextToSelected`).

좁히기는 **그 인자에만** 겁니다.
공유 변수를 덮어쓰면 뒤 단계에서 예비 후보를 기사로 올릴 때 그 후보의 배경이 사라집니다.
산출물에도 좁히기 전 원본을 그대로 남깁니다.

그리고 재조정의 입력은 언제나 손대지 않은 결정론 기준값(`primary_selected_articles`)입니다.
그래서 재시도해도 결과가 누적되지 않습니다(retry-idempotent).

[편집 계획](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js)은 압축본이 있는 후보 전체를 채점합니다.
재조정기가 직접 편성을 바꿀 수 있는 범위는 최초 선정과 예비 후보입니다.
이후 릴리스 후보를 별도로 보충하면 최종 기사 수와 그룹 요약을 다시 계산합니다([[generator-select]], #879).

## 정본만 바꾸면 숫자가 어긋납니다

재조정이 바꾸는 정본은 `selected_articles` 하나입니다.
그런데 그 목록에서 미리 뽑아 둔 요약 숫자가 따로 저장돼 있습니다.

정본만 갈아끼우고 요약을 그대로 두면 같은 산출물 안에서 두 값이 서로 다른 시점을 가리킵니다.
편성 요약은 재조정 뒤 값인데 맨 위 카운트는 재조정 전 값으로 남습니다.

그러면 발행 뒤 점검이 깨집니다.
`generation-status.json`은 "고른 그룹 = 실린 그룹 + 강등된 그룹 + 막힌 그룹"이 맞는지 셉니다.
왼쪽이 재조정 전 값이고 오른쪽이 재조정 후 값이면, 문제없이 나간 호에도 `group_coverage_ok=false`가 찍힙니다.

그래서 재조정기가 최종 집합과 그 집합의 요약(`selection_summary`)을 한 묶음으로 돌려줍니다.
호출부는 그 묶음을 통째로 반영합니다.
필드를 하나씩 손으로 대입하지 않으니 같은 누락이 다시 생기지 않습니다.

무엇이 떨어졌는지도 남아야 합니다. 그런데 한동안 남지 않았습니다.

diff를 담은 `coverage-reconciliation.json`은 저장소에 커밋되지 않습니다.
그래서 발행 뒤에는 "결정론이 고른 다섯 건이 왜 네 건이 됐는지"를 되짚을 방법이 없었습니다.

지금은 결정론이 고른 그룹키와, 재조정으로 강등·승급된 그룹키가
커밋되는 `generation-status.json`에 함께 실립니다.

키만으로는 "왜 빠졌나"에 답하지 못합니다.
그래서 강등된 그룹에는 **사유도 같이** 실립니다 —
그 그룹에서 빠진 후보마다 LLM이 매긴 등급(`coverage_decision`)과 사유 코드(`reason_code`)가 따라갑니다.

사유를 후보 안에 붙여 두는 데는 이유가 있습니다.
사유와 후보를 각각 따로 배열로 만들면 둘이 독립적으로 걸러지다가 짝이 어긋납니다.
길이가 우연히 맞는 날에는 뒤집힌 짝이 조용히 남습니다.

이 기록은 위 등식에 참여하지 않습니다. 순수한 발자국입니다.
editor가 스스로 선언한 강등 목록에 합치지 않습니다.
그 목록은 editor 출력 전용이라, 거기에 섞으면 등식이 새로 깨집니다.

## 제외한 기사가 참고자료에 보이는 이유

[참고자료 선정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js)은 `coverage_decision`을 읽지 않습니다.
그래서 주요 기사에서 제외한 후보가 참고자료의 자체 기준을 충족할 수 있습니다.

2026-08-24호에서는 커널 카메라 신호 네 건이 `short_mention`으로 분류됐지만 이를 보여 줄 경로가 없었습니다.
이 등급을 제거하고(#969), 실제 참고자료 선정을 지시하지 못했던 `reference_only`도 제거했습니다(#1000).
지금은 미채점 후보에 기존 등급을 유지합니다. 알려지지 않은 값으로 강등했다면
원문 값은 보관하고 사유는 `editorial_plan_unrecognized`로 기록합니다.

## 바뀌어 온 과정

처음에는 조심스러웠습니다. runtime 플래그 뒤에 숨겨두고 랜딩했습니다(PR #766).

그다음 플래그 `NEWSROOM_LLM_COVERAGE_AUTHORITY`를 제거하고 **항상 켜지도록** 바꿨습니다(PR #769).

이 원칙은 사건 단위 편성 실험을 끈 상태에서도 적용됩니다.

> 경계 계약의 정본은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)입니다.

## 남는 이야기

권한을 준다는 건 통제를 놓는 것과 다릅니다.

이 기능이 한 일은 **LLM이 틀릴 수 있는 범위를 먼저 정한 것**입니다.
그 안에서는 자유롭게 제안하고, 그 밖으로는 한 발도 못 나갑니다.

무엇을 맡길지보다, 맡긴 것이 틀렸을 때 무엇이 막아주는지를 먼저 설계한 셈입니다.

관련: [[deterministic-selection-vs-llm]], [[generator-select]], [[generator-publish]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [src/generator/publish/orchestrator-editorial-plan-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editorial-plan-stage.js) · [src/generator/publish/orchestrator-status-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-status-builders.js) · [src/generator/reporter/background-context.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/background-context.js) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [src/generator/reporter/newsletter-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/newsletter-prompts.js) · [src/generator/render/reference-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js)  
*마지막 갱신: 2026-12-15*
