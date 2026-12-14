# src/shared/common

`src/shared/common`은 여러 단계가 함께 쓰는 **공통 밑바탕**입니다. 실행할 때 필요한 설정을 읽고, 파일을
어디에 쓸지 정하고, 정책 값을 불러옵니다.

한 줄로 하면 shared layer의 runtime config·artifact path·policy loader를 담는 하위 디렉터리입니다.
상위 layer 전체 그림은 [[shared]]를 보세요.

## 실행 설정과 파일 경로

- [runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) — 이번 실행에서 쓸 설정을 해석합니다.
  어떤 provider와 model을 쓸지, 실패하면 어떤 fallback model로 넘어갈지, 단계별로 model을 어떻게
  배정할지(stage routing) 같은 값입니다. 우선순위는 [[llm-provider-operation]]에 있습니다.
  `NEWSROOM_ISSUE_PLANNING`은 `issuePlanning`으로 해석하며 기본값은 `false`입니다.
  [[generator-select]]의 이벤트별 정렬 실험을 켜는 설정입니다.
- [issue-title.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/issue-title.js)
- [artifact-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/artifact-paths.js) — 공개 파일과 산출물(사람이 검토하라고
  남기는 파일)이 디스크의 어느 경로에 놓이는지 매핑합니다. 산출물의 뜻은 [[glossary]]에 있습니다.

## 정책 loader — 파일 이름만 보면 헷갈린다

정책 값을 읽어오는 파일이 둘입니다. **이름과 담긴 내용이 어긋나므로 짐작하지 말고 아래를 보세요.**

- [newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/newsletter-policy.js) — 선택 window와 bucket을 로드합니다.
  거기에 더해 **quality gate threshold(기준값)까지 이 파일이 로드합니다.**
  기사·선정 기간·주간 정책 등은 각각의 속성으로 읽습니다. 품질 정책은 `qualityGatePolicy`로 읽습니다.
  내부 함수 `getQualityGatePolicy()`를 직접 내보내지는 않습니다.
- [quality-gate-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/quality-gate-policy.js) — 이름과 달리 threshold를 담지
  않습니다. content-quality 정규식 패턴과 상수 목록을 제공합니다
  (`SCOPE_SCORE_FIELDS`·`TOPIC_TIER_BUCKETS`·`LINKED_EVIDENCE_*`·`BRIEFING_*`).
  이 값을 쓰는 쪽은 [[generator-quality]]의 newsletter-quality.js입니다.

정책 값의 단일 출처가 왜 중요한지는 [[config-driven-policy]]와 [[newsletter-policy-json]]에 있습니다.

## 공통 헬퍼

`source-identity.js`·`article-identity.js`·`value-coercion.js`·`date-signals.js` 등이 있습니다. 다른 모듈이
공유하는 순수 유틸입니다. 식별과 정규화를 어디서나 같은 방식으로 하려고 여기 모아둡니다.

`summary-truncation.js`는 후보 요약이 수집 단계의 500자 상한에 걸려 잘렸는지 판정하는 단일 지점입니다(#1226).
수집기와 capsule·근거 항목 빌더가 같은 기준을 쓰도록 여기에 둡니다. 수집기가 실어 둔 `summary_truncated` 값이 있으면
그 값을 따르고, 없으면 요약 길이로 유도합니다.

## 대상 주(coverage week) 계산

주간호가 "몇 주차를 다루는 호인가"를 정하는 계산은
[coverage-week.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/coverage-week.js) 한 곳에만 있습니다.
발행 시점으로 붙는 호 번호와는 다릅니다. 그쪽은 generator의 `weeklyKeyForDate`가 정합니다
([[weekly-newsletter-model]]). 여기는 **독자에게 보이는 대상 주**만 다룹니다.

- `coverageForAnchorDate(anchorDate)` — 실행 기준일에서 직전 완결 주를 구합니다. 주중에 돌려도
  같은 주가 나옵니다.
- `coverageForWeekKey('2026-W33')` — 그 주의 시작일·끝일과 끝 배타 시각
  (`coverage_end_exclusive_at`)을 냅니다.
- `previousCoverageWeekKey(weekKey)` — 한 주 앞의 주 키입니다. 연도 경계를 넘습니다.
- `classifyCoverageWindow(publishedAt, coverage, windowDays)` — 후보의 발행일을
  `primary`·`fallback`·`reference`·`stale`·`not_yet_eligible`·`unknown` 중 하나로 가릅니다.

판정은 UTC ISO 주와 반개구간 `[coverage_start 00:00Z, coverage_end_exclusive_at)`으로 합니다.
끝 시각 정각은 그 주에 들어가지 않고 `not_yet_eligible`이 됩니다.

이 함수의 primary 구간은 ISO 주로 고정됩니다.
fallback·reference 경계만 `windowDays`로 조절합니다. 입력이 없을 때의 기본 기간은
[[newsletter-policy-json]]의 현재 기간과 같습니다.

이번 주에 아직 이르다고 떼어 둔 `not_yet_eligible` 후보를 다음 실행이 이어받는 흐름은
[[shared-collect]]의 carry-forward에 있습니다.

## 기사 계약 버전 표 — 왜 shared에 있나

기사 하나에는 계약 버전을 알려주는 표식이 셋 있습니다. 호 전체에 붙는 `public_contract_version`
(`story-v1` 같은 문자열), 같은 호의 `generation_contract_version`(숫자), 기사마다 붙는
`story_contract_version`(숫자)입니다. 셋은 **항상 같은 버전을 가리켜야 합니다.** 하나라도 다르면
그 산출물이 어느 계약으로 만들어졌는지 판정할 수 없습니다.

[story-contract-version.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/story-contract-version.js)가 이 대응표를 갖습니다.
표를 여기(shared)에 둔 이유는 두 곳이 같은 표를 봐야 하기 때문입니다 — 계약 검증은
[[generator-reporter]]에 있고 도메인 정규화는 [[shared-domain]]에 있는데, shared는 generator를
가져다 쓸 수 없습니다(`check:layer-direction`). 표를 양쪽에 복사하면 한쪽만 고쳐지는 어긋남이
생깁니다.

## patch 시리즈를 대표 하나로 묶기

[article-groups.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/article-groups.js)가 patch 시리즈의 그룹 키를 만듭니다.
그룹 키는 "이 조각들은 원래 한 덩어리"라고 알려주는 표식입니다. 한 시리즈는 여러 조각으로 올라오고,
제목에 `x/N` 같은 번호가 붙습니다.

- generic 키인 `seriesKey`/`seriesPatchNumber`가 두 출처의 시리즈를 모두 커버합니다.
  - lore.kernel.org 시리즈 — message-id의 date-slug/datetime.pid base에 patch 번호를 붙여 묶습니다.
  - patchwork.libcamera.org 시리즈 — 수집기가 실어준 REST `seriesId`에 제목의 `x/N`을 붙여 묶습니다.
- source별 파서는 generic 키 뒤에 둡니다.
- 이 키를 소비하는 쪽은 [[generator-select]]의 `candidatesAreDuplicate`·`shouldPreferDuplicateCandidate`·
  `fallbackGroupKey`입니다. 한 시리즈를 patch 번호가 가장 낮은 대표 하나로 collapse(하나로 묶기)합니다.
- 수집 단계도 같은 파서를 재사용합니다. [[collector]]의 수집 CLI가 lore 후보에 `loreSeriesKey`로
  시리즈 키를 붙이고, `seriesPatchNumber`로 커버레터 대표를 고릅니다 (#822).

## 바뀌어 온 과정

- 예전에는 `loreSeriesKey`가 lore 전용이었습니다. 그래서 patchwork 시리즈 조각이 각각 main slot을
  도배했습니다 (#795 이전).

## 구성 파일

- [korean-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/korean-text.js)

- [article-groups.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/article-groups.js)
- [article-identity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/article-identity.js)
- [artifact-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/artifact-paths.js)
- [audit-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/audit-paths.js)
- [candidate-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/candidate-artifacts.js)
- [common.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/common.js)
- [coverage-week.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/coverage-week.js)
- [date-signals.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/date-signals.js)
- [editor-pr-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/editor-pr-summary.js)
- [json.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/json.js)
- [markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/markdown.js)
- [newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/newsletter-policy.js)
- [playlist-url.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/playlist-url.js)
- [publication-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/publication-mode.js)
- [quality-gate-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/quality-gate-policy.js)
- [runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)
- [section-identity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/section-identity.js)
- [selection-normalizers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/selection-normalizers.js)
- [source-identity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/source-identity.js)
- [source-url-key.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/source-url-key.js)
- [status-format.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/status-format.js)
- [story-contract-version.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/story-contract-version.js)
- [summary-truncation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/summary-truncation.js)
- [text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/text.js)
- [value-coercion.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/value-coercion.js)

---
**출처(repo 원본):** [src/shared/common/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/common/)  
*마지막 갱신: 2026-12-15*
