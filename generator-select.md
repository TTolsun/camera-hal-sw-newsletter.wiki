# src/generator/select

## 무엇을 하는 곳인가

모아 온 뉴스 후보 중에서 **무엇을 기사로 낼지 고르는 곳**입니다. 여기서는 LLM을 쓰지 않습니다.
코드가 후보에 점수를 매기고, 추리고, 최종 기사를 정합니다.

핵심은 **어떤 후보가 main 기사가 될 자격이 있는지를 코드가 정한다**는 점입니다.
LLM은 이 자격의 테두리를 넘을 수 없습니다. 그 테두리 안에서 coverage 등급을 다시 배치하는 일만
LLM에게 맡깁니다([[coverage-authority]], [[deterministic-selection-vs-llm]]).

## 진입점: 후보를 추려 main을 고른다

[newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)가 이 layer의 진입점입니다.
그 안의 `buildShortlistReport`가 수집 단계의 결과를 받아 다음 일을 합니다.

- 후보마다 판단 재료를 붙입니다(decorate). 카메라 범위(scope), 점수, freshness window를 매깁니다.
- 중복을 하나로 묶습니다. 같은 patch 시리즈, 같은 URL, 비슷한 title이 대상입니다.
- 대상 주를 기준으로 `primary`, `fallback`, `reference`, `stale`을 구분합니다. 대상 주가 끝난 뒤에 나온 후보는 `not_yet_eligible`로 따로 세고 참고자료에서도 제외합니다.
- main 기사를 `MIN_FINAL_ARTICLES`개 이상 `MAX_FINAL_ARTICLES`개 이하로 고릅니다.
- reserve와 catch-up pool도 같이 만듭니다(아래 catch-up 절 참고).

main 슬롯에는 점수 게이트(`main_article_score_eligible`) 말고도 main 전용 술어 둘이 더 걸립니다
(`isMainSlotEligible`). 출처 정책이 main을 명시적으로 막은 후보(`main_article_source_allowed`가
`false`)와, 원문을 한 번도 받지 않은 후보(`evidence_validation_status`가 `not_checked`)입니다.
둘 다 명시적인 신호가 있을 때만 막습니다. 값이 없는 후보(로컬 실행·테스트 입력)를 프로덕션과
다르게 다루지 않기 위해서입니다. 이 술어에 걸린 후보는 main에서만 빠지고 reserve와 참고
레인에는 남을 수 있습니다. 예비 후보 승급 때는 출처가 명시적으로 허용됐는지도 확인합니다
([[coverage-authority]]). 원문 미수신 후보가 몇 건 막혔는지는 선정
리포트의 `evidence_unchecked_main_blocked`(건수·URL)에 남습니다.

같은 시리즈를 하나로 묶을지는 `candidatesAreDuplicate`와 `shouldPreferDuplicateCandidate`가 판단합니다.
묶는 기준이 되는 그룹 키(`seriesKey`)는 이 layer가 아니라 [[shared-common]]의 `article-groups.js`에서 옵니다.
이 키는 lore.kernel.org 시리즈와 patchwork.libcamera.org 시리즈를 모두 다룹니다.
patchwork 쪽은 REST `seriesId`와 제목의 `x/N` 표기를 단서로 씁니다.

## 뒤늦게 채우는 catch-up과 두 갈래 레인

catch-up은 아직 한 번도 내보내지 않은 지난 후보를 뒤늦게 main 기사로 올리는 단계입니다.
**레인(lane)**은 그 승급이 어떤 자격으로 일어났는지를 가리키는 이름입니다. 지금은 둘입니다.

- `fill_open_slots` — 원래부터 있던 일반 레인입니다. 새로 고른 기사 수가 목표
  (`catchUpPolicy.targetMainArticles`)에 못 미칠 때만 열리고, `reference` 창 후보만 받습니다.
- `release_class` — 릴리스 채널 후보 전용 레인입니다. 목표를 채운 주에도 열리며, main 기사
  최대치 아래에 자리가 남아 있으면 `catchUpPolicy.maxReleaseClassArticles`개까지 받습니다.
  현재 설정값은 1입니다. 이 레인은 `fallback` 창 후보까지 봅니다. (#825)

릴리스 채널인지는 후보의 `source_collection_mode`가 `release-note-watch`인지로 판단합니다
(`isReleaseClassCandidate`). 이 값은 소스 registry의 `collectionModeHint`에서 찍히는 기존
필드라, 이 레인을 만들면서 수집 쪽은 건드리지 않았습니다.

레인이 갈린 이유는 이렇습니다. 릴리스는 자주 나오지 않는데 발행은 주간이라, 릴리스 하나가
신선도 창을 벗어나면 기사 수가 모자란 주가 올 때까지 영영 기회가 없었습니다. 실측 사례는
libcamera v0.7.2로, 3주 연속 어느 선정 산출물에도 오르지 못했습니다. 일반 레인이 `reference`
창만 보는데 릴리스가 실제로 갇히는 자리는 `fallback` 창이라는 점이 원인이었습니다.

두 레인 모두 같은 검사를 그대로 통과해야 합니다. 대상 bucket, 최대 나이, 한 번도 게재된 적
없음, 근거 있음, `main_article_score_eligible` 하한, 그리고 같은 릴리스 노트 페이지·중복 가드
입니다. 그래서 이 레인이 품질 기준을 낮추지 않습니다.

승급된 기사에는 `catch_up_lane`이 붙어 선정 리포트와 PR 본문이 어느 레인이 올렸는지 구분해
보여 줍니다. 또 승급된 후보는 reserve에서 빼냅니다. 같은 기사가 선정 목록과 예비 목록에
동시에 실리면 리뷰 산출물이 자기모순이 되기 때문입니다.

레인이 아무것도 올리지 않은 주에도 흔적을 남깁니다. 선정 리포트의 `release_class_catch_up`에
후보 수(`pool_size`), 승급 수(`admitted`), 막힌 사유(`blocked_reason`)를 적습니다. 1차 판정에는
원문을 한 번도 받지 않아 main 슬롯 게이트에서 빠진 릴리스 수(`evidence_unchecked_skips`)도 함께
실려, `pool_size`가 0이어도 "릴리스가 없었다"와 "게이트에 걸렸다"를 구분할 수 있습니다. 사유는
아래 순서로 먼저 걸리는 하나이고, 승급이 있었으면 빈 값입니다. 같은 값이 선정 진단 문서에도
함께 찍힙니다.

- `lane_disabled` — 레인 자체가 꺼져 있습니다.
- `no_eligible_candidate` — 볼 후보가 없었습니다.
- `lineup_at_max` — 기사 최대치가 차서 후보를 평가조차 못 했습니다.
- `release_class_cap_reached` — 자리도 자격도 있었는데 호당 상한을 이미 다 썼습니다.
- `editorial_plan_not_main` — 편집 계획이 main이 아닌 등급을 매겼습니다.
- `not_in_reporter_output` — reporter 입력에는 있었는데 기사 본문이 쓰이지 않은 후보라 올릴 수 없습니다. 배선 결함 신호입니다.
- `shortlist_cap_no_capsule` — shortlist 상한에 밀려 reporter 입력에 실리지 못해 압축본이 없습니다. 용량 사실입니다.
- `duplicate_release_page` — 같은 릴리스 노트 페이지가 이미 실렸습니다.
- `unclassified` — 어느 카운터도 오르지 않았습니다. 분류 실패를 그대로 드러냅니다.

순서가 계약입니다. 상한에 막힌 것과 페이지가 겹친 것을 같은 주에 함께 겪을 수 있는데, 그때
먼저 알아야 할 것은 용량 신호이기 때문입니다.
덕분에 "자격 있는 릴리스가 없었다"와 "자리가 없었다"를 나중에 구분할 수 있습니다.
승급 수는 레인 이름이 아니라 후보가 릴리스 채널에서 왔는지로 셉니다. 그래서 일반 레인이
릴리스를 먼저 가져간 주에는 PR 본문의 레인별 건수와 이 값이 다를 수 있습니다.

### 자리는 재조정 뒤에 비워집니다

1차 판정은 결정론 선정 직후에 돕니다. 그때 라인업은 대개 최대치라 `lineup_at_max`로 끝납니다.
그런데 라인업은 그 뒤에도 줄어듭니다 — coverage 등급 재조정이 편집 계획대로 그룹을 강등하기
때문입니다. 실측 3주에서 판정 시점 5건이 실제로는 2·1·1건만 발행됐고, 자격 있는 릴리스가 매번
후보 pool에 남아 있었습니다.

그래서 재조정이 끝난 뒤 같은 pool에 같은 함수와 같은 상한을 한 번만 더 적용합니다. 일반 레인은
열지 않습니다 — 재조정이 방금 강등한 자리를 되메우면 편집 계획의 판단을 뒤집게 됩니다. 2차
pass가 올릴 수 있는 후보는 이미 기사 본문이 쓰인 것뿐입니다. 그렇지 않으면 선정 목록에는 있는데
렌더 결과에는 없는 그룹이 생겨 커버리지 등식이 깨집니다.

두 pass의 관측은 `release_class_catch_up`과 `release_class_catch_up_after_reconciliation`에 같은
모양으로 나란히 남습니다. 1차가 `lineup_at_max`인데 2차가 승급했다면 그 주에는 자격이 아니라
판정 시점이 문제였다는 뜻입니다.

## 게이트와 publish mode

composition gate는 뽑아 놓은 기사 구성이 검토·발행 기준을 만족하는지 보는 검사입니다.
그 로직(`reviewCompositionGatePasses`, `publishGatePasses`, `compositionMode`)과 composition mode 집합
(`NORMAL`, `FALLBACK_COMPOSITION`, `THIN_WEEK_REVIEW`, `NEEDS_FIX`)은
[selection-composition-gates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-composition-gates.js)에 있습니다.
이 함수들을 호출해 `review_gate_passed`, `publish_gate_passed`, `publish_ready`, `composition_mode` 같은
snake_case 출력 키로 조립하는 곳은 [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)입니다.

publish mode는 이번 호를 얼마나 깊게 낼지를 나타냅니다.
[publish-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/publish-mode.js)의 `resolvePublishMode`가 정합니다.
composition 카운트만 보고 `DEEP`, `CONTEXT`, `QUIET` 중 하나를 고릅니다. 여기에도 LLM은 쓰지 않습니다.

기준값(임계값)은 [selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js)에
모여 있습니다. 대부분은 [[newsletter-policy-json]] 설정에서 끌어옵니다([[config-driven-policy]]).
[후보 점수 계산](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-scoring.js)은 연결된 근거의 가감점을 더하기 전
`base_total`을 기준으로 하한을 검사합니다. 점수 외에도 날짜, 출처 공백, 구체적인 API·구성 요소 근거를 확인합니다.
기준 점수는 [[newsletter-policy-json]]에 있습니다.

## 사건 단위 편성 실험

[실행 설정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)의 `NEWSROOM_ISSUE_PLANNING`은 기본적으로 꺼져 있습니다.
기본 경로의 `prioritizeConfirmedFixes`는 공식 일자와 카메라 서비스 보안 수정 근거를 갖춘 후보를
다른 짧은 소식보다 앞에 놓습니다. 이때도 같은 등급 안의 기존 순서를 지킵니다.
켜면 사건 키를 중복 판정에 활용하고, 편성에 `orderEvents`를 적용합니다.
이때도 자격 검사는 그대로 유지합니다. 두 경로의 결과를 발행 없이 비교하는 방법은 [[generator-diagnostics]]에 있습니다.

## LLM에게 넘기는 압축본(capsule)

LLM에게는 후보 원문 전체가 아니라 압축본만 넘깁니다.
이 압축본은 [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)가 만듭니다.

`buildArticleCapsuleReport`와 `buildArticleCapsule`이 `article-capsules.json`의 내용을 구성합니다.

각 capsule은 `CAPSULE_TOKEN_TARGET`(700-1200 토큰) 크기로 줄입니다.
그리고 source-quality, readiness blocker(발행을 막는 사유), do_not_claim 가드레일을 함께 담습니다.
즉 "이건 주장하면 안 된다"는 제약을 압축본에 같이 실어 보냅니다.

## coverage 등급 재조정

LLM editorial-plan이 낸 `coverage_decision` 제안은 제안일 뿐입니다.
[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 순수 함수
`reconcileCoverage`가 그 제안을 받아 코드 규칙을 강제합니다. 이 권한은 조건 없이 항상 적용됩니다.

`reconcileCoverage`가 강제하는 것은 세 가지입니다.

- **승급 자격 가드** — 코드가 main 자격을 준 후보만 올라갈 수 있습니다.
- **상한 적용** — 전체·보조·드라이버 기사의 상한을 지킵니다. 경로별 정렬은 [[coverage-authority]]에서 설명합니다.
- **발행 floor backfill(하한 채우기)** — 기사 수가 하한에 못 미치면 모자란 만큼 채웁니다.

`reconcileCoverage`는 최종 main 집합과 함께 그 집합에서 파생되는 요약(`selection_summary`)도
같이 돌려줍니다. 기사 수와 대표 그룹키가 여기에 들어갑니다. 정본만 바꾸고 파생을 그대로 두면
발행 상태의 coverage 등식이 재조정 전 값과 재조정 후 값을 섞어 계산합니다. 그러면 정상 발행에도
그룹 커버리지가 어긋난 것처럼 보입니다.

이 함수를 어디서 어떻게 불러 쓰는지는 [[generator-publish]]에, 개념 설명은 [[coverage-authority]]에 있습니다.

## 후보별 판단을 커밋 기록에 남기기

[selection-candidate-projection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-projection.js)가
후보마다 "어디까지 갔고 몇 점이었나"를 `selection-report.json`에 실을 만한 크기로 줄입니다.
선택에는 관여하지 않고 읽어서 기록만 합니다.

이 투영이 필요한 이유는 전체 shortlist 산출물(`shortlisted-candidates.json`)이 커밋되지 않기
때문입니다. run이 끝나면 후보별 점수와 탈락 사유가 사라집니다. 사유별 합계만으로는 후보 수를
셀 수 없습니다. 한 후보가 사유를 여러 개 갖기 때문입니다.

투영된 기록으로 답할 수 있는 질문은 넷입니다.

- 통과선(`base_total`) 바로 아래에서 떨어진 후보가 몇 건인가
- 자격은 통과했는데 자리에서 밀린 후보가 무엇인가
- 특정 후보가 왜 떨어졌나
- 점수는 통과선을 넘었는데 출처 정책이 main 슬롯을 막은 후보가 무엇인가

넷째 질문에는 행 필드 `source_policy_blockers`가 답합니다. `main_article_source_allowed`가
`false`인 후보에만 값이 실리고, 막혔는데 blocker 목록이 비어 있으면
`main_article_source_allowed_false` 하나를 남겨 신호가 사라지지 않게 합니다. 점수와 `stage`만
보면 이런 후보는 "점수에서 밀렸다"로 읽히기 때문입니다(2026-09-14 실측: `base_total` 1위가
reserve였습니다).

둘째 질문에는 별도 필드도 함께 답합니다. 자격을 통과한 후보를 개수만이 아니라 목록으로도
남깁니다(`eligible_candidate_urls`). 정규화 전 URL을 쓰는 이유는 발행 기사가 기록하는
`source_candidate_url`이 같은 형태라 바로 이어 붙기 때문입니다.

후보마다 `stage` 하나를 붙입니다. `selected`·`reserve`·`demoted`·`shortlisted`·`excluded` 순서로
먼저 잡히는 것이 그 후보의 대표 단계입니다. 행은 최대 300개까지만 싣고, 넘치면 `truncated`
플래그로 알립니다. 관측된 주간 후보 수가 44~72건이라 정상 범위에서는 걸리지 않습니다.

행 수를 후보 총수로 읽으면 안 됩니다. 시리즈 대표 병합, 부모 roundup 제거, 재게재 쿨다운은
자격 심사보다 **먼저** 후보를 걷어내므로 어느 배열에도 남지 않습니다. 그 격차는
`input_count`와 대조해 알 수 있습니다(#1069).

## 앞뒤 단계

이 layer의 산출물은 [[generator-reporter]]와 [[generator-editor]]로 흘러갑니다.
출처 연결(source binding)과 hard blocker(협상 불가능한 차단 사유)의 최종 방어선은
[[generator-quality]]와 [[generator-validate]]가 맡습니다([[publish-safety-contract]]).

## 바뀌어 온 과정

- 시리즈 묶기의 그룹 키가 공용 `seriesKey`로 바뀌면서 patchwork.libcamera.org까지 다루게 됐습니다.
  그 전에는 lore 전용이었습니다(#795).
- coverage 등급 재조정을 코드가 강제하는 권한은 항상 켜져 있습니다(#724).

## 구성 파일

- [issue-events.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/issue-events.js) — 같은 사건을 식별하고 우선순위를 계산합니다. 후보별 판단과 누락된 주제를 기록합니다.

- [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)
- [camera-release-notes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/camera-release-notes.js)
- [coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)
- [mailing-list-patch-eligibility.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/mailing-list-patch-eligibility.js)
- [newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js)
- [publish-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/publish-mode.js)
- [selection-candidate-fields.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-fields.js)
- [selection-candidate-projection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-projection.js)
- [selection-candidate-scoring.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-candidate-scoring.js)
- [selection-composition-gates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-composition-gates.js)
- [selection-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-diagnostics.js)
- [selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js)
- [selection-scoring.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-scoring.js)
- [stage-status-tracker.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/stage-status-tracker.js)

---
**출처(repo 원본):** [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/select/) · [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)  
*마지막 갱신: 2026-12-15*
