# src/collector layer

뉴스레터를 만드는 첫 단계인 **후보 수집**을 맡는 layer입니다. 정해 둔 출처들을 돌면서 뉴스 항목을
긁어모으고, 사람이 검토할 수 있는 파일로 남깁니다.

여기서 무엇을 기사로 낼지는 정하지 않습니다. 재료를 모아 두기만 합니다. main 기사로 올릴지는
다음 단계의 결정론적 코드(같은 입력이면 늘 같은 결과가 나오는, LLM이 끼지 않는 코드)가 정합니다.
([[deterministic-selection-vs-llm]], [[glossary]])

## 코드가 어디에 있나

이름과 실제 위치가 어긋나 있으니 주의하세요.

- 실제 후보 수집 런타임은 [src/shared/cli/collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)에 있습니다.
- `src/collector/` 폴더에는 [build-raw-candidate-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/collector/build-raw-candidate-pr-body.js) 한 파일만 있습니다.

## 수집은 어떤 순서로 도나

먼저 어디를 볼지 읽습니다. source registry인
[src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)을 `parseStructuredSources`로
읽습니다. 이 파일이 없으면 예전 방식인 `docs/NEWS_SOURCES.md`를 씁니다.
그다음 각 source를 fetch합니다.

받아온 RSS/HTML을 파싱하고 `normalizeCandidate`로 형식을 통일합니다. 이때 후보마다 다음을 붙입니다.

- keyword score — `CAMERA_KEYWORDS`/`TECH_KEYWORDS`로 매깁니다.
- evidence metadata — 근거에 딸린 정보입니다.
- `finalSelectionEligibility` — 최종 선정 자격입니다. main/short/watchlist/exclude 중 하나입니다.
- `decision`

lore.kernel.org 항목은 파싱 단계에서 세 가지를 더 합니다 (#822).

- 제목이 `Re:`로 시작하는 답장은 후보로 만들지 않습니다. 답장이 상한 자리만 차지하기 때문입니다.
  원본 패치가 같은 제목으로 들어오므로 시리즈 신호는 남습니다.
- 커널 테스트 로봇의 빌드 결과 통지도 같은 이유로 후보로 만들지 않습니다(`isLoreBotReportItem`).
  message-id가 `-lkp@intel.com`으로 끝나거나, 제목이 `[tree:branch …]` 꼴 접두 뒤에
  `BUILD SUCCESS`·`BUILD REGRESSION`·`warning:`·`error:`를 담으면 로봇 통지로 봅니다. 제목 검색
  피드에는 이런 통지가 그대로 걸리기 때문입니다(2026-09-14 실측: IPU 피드 첫 주 raw 8건 중 4건).
  패치 제목의 `[PATCH v2 1/3]`은 브래킷 안에 콜론이 없어 이 접두에 걸리지 않습니다.
- message-id 규칙으로 시리즈 키(`seriesId`)를 만들어 붙입니다. 파서는 선정 단계와 같은 것을
  재사용합니다([[shared-common]]의 article-groups).

fetch가 끝나면 후보 목록이 아래 순서의 체인을 통과합니다.

1. **carry-forward 합류** — 직전 주 실행이 "아직 이번 호 대상이 아니다"라며 남겨 둔 후보
   (`not_yet_eligible`)를 이번 풀 **뒤에** 붙입니다([carry-forward.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/carry-forward.js)).
   원시 상태 그대로 합류하므로 아래 체인을 전부 다시 통과합니다 — 파생 판정을 우회하지 않습니다.
   뒤에 붙이는 이유는 dedupe가 앞쪽 우선(first-win)이라, 같은 후보면 항상 live 쪽이 이기게
   하려는 것입니다.
2. `dedupe` — 출처 변경 이벤트를 우선하고 URL과 제목 중복을 제거합니다.
   버전이 있는 릴리스는 URL에 버전을 조합해 같은 목록에 실린 서로 다른 버전을 구분합니다.
   제목 중복 검사는 별도로 적용합니다.
3. **대상 주 경계 분리** — `partitionByCoverageEligibility`가 이번 대상 주(coverage)보다
   최신인 후보를 떼어냅니다. 떼어낸 것은 버리지 않고 `not_yet_eligible`로 보존해
   **다음 실행의 carry-forward 원천**이 됩니다.
4. lookback window 필터 — 기간을 벗어난 것을 뺍니다.
5. 대상 주의 검토 후보를 먼저 둡니다. 공식 출처의 날짜 있는 변경 중
   [reader-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/reader-review.js)의 `reviewSignal`이 잡은 후보가 해당합니다.
   날짜 근거가 있고 [편집 피드백](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/editorial-feedback.js)의 `interest` 또는
   `missed`에 해당하는 후보도 앞세웁니다. 각 그룹 안에서는 `candidateRankOrder`가 출처 우선순위,
   신뢰도, 대상 주 포함 여부, 관련성 점수 순으로 정렬합니다.
6. `collapseSeriesRepresentatives` — (source, seriesId)가 같은 것들을 대표 1건으로 묶습니다.
   대표의 자리는 순위가 가장 높은 조각의 자리를 쓰고, 내용은 patch 번호가 가장 낮은 조각
   (시리즈 개요를 담은 커버레터)으로 채웁니다. `seriesId`가 없는 후보는 그대로 통과합니다.
   이어서 같은 함수 안에서 `collapseSeriesRerolls`를 한 번 더 돌려 재제출 버전을 묶습니다(아래 참고).
7. `capPerSource` — 출처당 최대 8건을 검토합니다.
   `androidx-gerrit-camera-changes`만 검토 대상을 60건까지 넓힙니다.
   다음 단계로 넘기는 상한은 이 출처도 8건입니다.
8. [LLM 1차 선별](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/candidate-triage.js) — 앞에서부터 최대 400건을 검토하고
   전체 최대 50건을 넘깁니다. LLM이 적게 고르면 판단 목록 안에 있는 키워드 후보로 보충합니다.
   이어 자격을 갖춘 독립 주제와 검토 후보를 출처별·전체 상한 안에서 보존합니다.
   이 과정은 검토 기회를 확보합니다. 발행 여부는 다음 단계가 결정합니다.

LLM을 못 쓰면(키 없음, 호출 실패, 응답 형식 오류) 예전 방식으로 돌아갑니다. score≥30 또는
high priority인 것만 남기고, 같은 정렬·시리즈 묶기·source 상한을 거쳐 상위 50개를 자릅니다.
예전에는 이 방식이 늘 쓰였고, 키워드 하한과 전역 상한에서 실무 가치가 큰 글까지 LLM 판단 전에
사라졌습니다. 그래서 전역 상한 자리를 LLM 판단으로 바꿨습니다(#1258, #1259).

어느 쪽으로 골랐는지는 후보 파일의 `candidate_triage` 리포트에 남습니다. `mode`는 셋입니다.

- `llm` — LLM이 골랐습니다.
- `all_fit` — LLM 호출 경로가 있고 후보가 전체·출처별 상한을 모두 충족해 호출을 생략했습니다.
  예를 들어 AndroidX 한 출처에서 9건만 들어와도 8건을 골라야 하므로 이 모드가 아닙니다.
- `keyword_fallback` — LLM을 못 써서 키워드 순서로 잘랐습니다. `failure_reason`에 이유가 남습니다.

수집 통계에서 triage가 뺀 후보는 상한에 잘린 것과 따로 셉니다(`triage` 대 `global_cap`, #1261).

후보가 빠졌다면 `candidate_triage.review_trace`에서 추적 대상의 탈락 단계를 먼저 확인합니다.
LLM 선별 결과 중 독립 주제로 보존한 항목은 `coverage_preserved`, 검토 신호로 보존한 항목은
`review_preserved`에 남습니다. 출처별 파싱 문제는 `extraction_issues_by_source`를 봅니다.
이후 이미지 후보를 보강합니다.

carry-forward가 어떻게 됐는지는 `carry_forward_status`로 남습니다. 값은 다섯입니다.

- `loaded` — 직전 주 원천을 정상적으로 읽어 합류시켰습니다.
- `not_applicable` — 직전 주 원천이 애초에 없는 게 정상인 경우입니다(첫 주 등).
- `missing_expected` — 직전 주 실행 흔적은 있는데 원천 파일이 없습니다. 유실 신호입니다.
- `invalid` — 원천 파일이 있는데 읽거나 파싱할 수 없습니다.
- `overflow` — 보존 상한을 넘겨 일부를 잘라냈습니다. 다른 status보다 우선합니다.

이 status와 coverage 경계는 산출물 계약이기도 합니다. merged-candidate manifest
schema_version 3부터는 payload에 `coverage` 객체와 `not_yet_eligible` 배열, manifest에
`carry_forward_status`가 없으면 검증이 실패합니다
([candidate-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/candidate-artifacts.js)).
다음 실행의 carry-forward 원천이 끊긴 것이기 때문입니다.
v1·v2로 이미 커밋된 과거 산출물은 이 검사를 받지 않습니다. (#929, #941)

6번(시리즈 묶기)이 있는 이유는 이렇습니다. 한 patch 시리즈가 자기 조각 수십 개로 per-source 상한을 다 써버리면,
그 시리즈가 통째로 밀려나 버립니다. 대표 1건으로 묶어 이 일을 막습니다. (#799)

처음에는 seriesId를 실어 주는 patchwork에만 실효가 있었습니다. lore 후보에는 seriesId가 없어서
이 단계가 그냥 지나갔고, 2026-W31에는 최근 시리즈 2~3개의 조각이 lore 상한 8자리를 다 차지해
수집 창 앞쪽 시리즈를 놓쳤습니다. 그래서 lore도 파싱 때 시리즈 키를 붙이게 했습니다 (#822).

`candidateRankOrder`의 세 번째 항(최신성)도 같은 문제의 다음 갈래입니다. 캡은 35일 lookback 풀 전체에 걸리는데 정렬에
최신성 항이 없었습니다. 그러면 같은 우선순위·신뢰도 안에서 **오래된 후보가 앞자리를 차지해** 정작
이번 주 신호를 밀어냅니다. 2026-W32 실측이 이렇습니다. lore 피드는 수집 창 안의 비-답장 카메라 신호를
75건 돌려줬는데 실제로 남은 건 8건이었고, 그중 3건이 7월 24~26일 항목이었습니다. 그래서 R-Car ISP
확장 uAPI 13-patch 시리즈, CAMSS 하드웨어 버전 보고, qcom-mipi-csi2 DPHY가 통째로 잘렸습니다.
이제 같은 우선순위·신뢰도 안에서는 primary selection window 안의 후보를 앞세웁니다. 창 밖 후보를
버리는 게 아니라 순서만 뒤로 미루므로, catch-up 레인이 볼 재고는 그대로입니다 (#834).

여기에도 구멍이 하나 더 있었습니다. 같은 시리즈를 고쳐서 다시 내는 것을 **재제출(re-roll)**이라고
부릅니다. v1을 냈다가 v2로 다시 내는 식입니다. 재제출하면 patchwork는 새 series id를, lore는 새
message-id를 발급하므로, 위 6번의 (source, seriesId) 묶기를 그냥 통과합니다. 그래서 같은 신호가
상한 자리를 두 개씩 먹었습니다. 실측으로 2026-W31 patchwork 8자리 중 4자리가 v1/v2 중복이었습니다.

`collapseSeriesRerolls`가 이 두 번째 묶기를 합니다. 시리즈 대표들끼리 제목 앞의 브래킷 부분
(`[PATCH v2 3/6]`, `[RFC,v2,1/1]` 같은 것)을 떼고 남은 제목이 **정확히 같을 때만** 하나로 묶습니다.
비슷한 제목을 묶는 퍼지 매칭은 쓰지 않습니다. 잘못 묶는 위험이 자리 중복보다 나쁘기 때문입니다.
그래서 제목을 고쳐서 재제출한 시리즈는 일부러 묶지 않습니다(실측 사례: Tegra VI RFC v2가 제목에
`tegra:`를 붙여 미병합).

대표를 고르는 규칙은 patch 번호가 낮은 쪽이 이기고, 같으면 최신 버전이 이깁니다. #822가 세운
커버레터 우선 원칙을 버전 경계 너머까지 유지하려는 것입니다. 최신 버전의 커버레터가 피드 창에서
밀려나 조각만 남는 일이 실제로 있었기 때문에, 구버전에 살아 있는 커버레터를 버리지 않습니다. (#824)

## 무엇을 남기나

`writeManualCandidateArtifacts`가 파일을 씁니다.

- `articles/content/collected-news/YYYY-MM-DD/` — candidate JSON입니다.
  `manual-candidates.json`과, 호환용인 `candidates.json`을 함께 씁니다.
- `articles/content/newsroom/YYYY-MM-DD/news-candidates.md` — 편집장이 볼 요약 표입니다.
- linked-evidence diagnostics도 같이 기록합니다.

산출물을 쓰는 코드가 하나 더 있습니다. 출처 페이지가 바뀌었는지 지켜보는
[source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js)가
`articles/content/source-events/YYYY-MM-DD/` 아래에 변경 이벤트 기록을 남깁니다.
기계가 읽는 `source-change-events.json`과 사람이 읽는 `source-change-events.md` 두 개입니다.
이 둘은 워크플로 01이 명시적으로 커밋하는 산출물입니다.
그래서 `check:artifact-retention`이 이 폴더도 훑어, 보존 등급과 실제 Git 추적 상태가 어긋나지
않는지 봅니다
([artifact-retention-tracked-check.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/artifact-retention-tracked-check.js)). (#1103)

후보가 0개면 throw합니다. 빈 artifact(검토용 산출물 파일)를 남기지 않으려는 것입니다.

## 리뷰용 PR 본문 만들기

`build-raw-candidate-pr-body.js`는 위 artifact를 읽어, 사람이 리뷰할 RAW candidate PR body를 만듭니다.
요약·체크리스트·verdict·handoff가 들어갑니다.

또 direct Camera/HAL 후보가 몇 개인지 등을 보고 다음 단계로 가도 되는지 판정합니다.
결과는 `run_02`/`strengthen_candidates`/`blocked` 중 하나입니다.

관련: [[discovery]], [[pipeline]], [[deterministic-selection-vs-llm]].

## 구성 파일

- [build-raw-candidate-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/collector/build-raw-candidate-pr-body.js)

---
**출처(repo 원본):** [src/collector/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/collector/) · [src/shared/cli/collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js) · [src/shared/collect/carry-forward.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/carry-forward.js) · [src/shared/collect/candidate-triage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/candidate-triage.js) · [src/shared/common/candidate-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/candidate-artifacts.js) · [src/shared/collect/source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js) · [src/shared/tooling/validate/artifact-retention-tracked-check.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/validate/artifact-retention-tracked-check.js) · [src/shared/collect/reader-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/reader-review.js) · [src/shared/domain/editorial-feedback.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/editorial-feedback.js)  
*마지막 갱신: 2026-12-15*
