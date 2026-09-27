# src/generator/diagnostics

## 이 디렉터리는 무엇인가

뉴스레터를 만드는 과정이 잘 돌아가는지 **들여다보는 리포트**를 만드는 곳입니다.
뉴스레터 자체를 만들지는 않습니다. 어느 출처가 쓸모 있었는지, 신호 품질이 괜찮았는지를
분석해 진단 리포트로 남깁니다. 용어가 낯설면 [[glossary]]를 보세요.

## 무엇을 진단하나

- **source 효과와 품질** — [source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis.js)와
  `source-effectiveness-report.js`가 출처별로 후보를 얼마나 기여했는지와 자격(eligibility)을
  진단합니다. 한국어 라벨은 `source-quality-diagnosis-labels.ko.js`가 붙입니다.
- **HAL 신호 품질** — [hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js)가
  품질 리포트를 만듭니다. main article 신호 점검과, 선택이 부족할 때의 힌트가 담깁니다.
  이 리포트가 무엇을 재고 무엇을 막지 않는지는 [[hal-signal-quality]]에 있습니다.
- **공통 헬퍼** — `diagnostics-helpers.js`와 `evidence-pack-summary.js`가 후보 텍스트와 근거 요약
  유틸을 제공합니다.
- **되풀이되는 권고의 후속 이슈 초안** — [source-followup-issues.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-followup-issues.js)가
  같은 출처에 같은 조치형 권고가 계속 붙는지 보고, 오래 끌어온 것만 이슈 초안으로 뽑습니다.
  자세한 규칙은 아래 "되풀이되는 권고를 이슈 초안으로"에 있습니다. (#479, #1118, #1120)
- **과거 진단 재구성** — [candidate-diagnostics-backfill.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/candidate-diagnostics-backfill.js)가
  커밋된 후보 풀에 현재 선정 로직을 다시 돌려 과거 날짜의 후보별 진단을 만듭니다. 새로 진단하는
  것이 아니라 앞으로의 run에만 생기는 값을 지난 주에 대해 재계산하는 도구입니다. 발행 아티팩트는
  고치지 않고 별도 출력 디렉터리에만 씁니다.

## 되풀이되는 권고를 이슈 초안으로

기준은 **10회 연속**입니다(`FOLLOWUP_CONSECUTIVE_RUNS`). 같은 출처에 같은 조치형 권고가 10회 연속
붙어야 초안이 하나 나옵니다. 한 번 끊기면 연속은 0부터 다시 셉니다.

세는 단위는 **주가 아니라 실행**입니다. 지금 발행은 주 1회지만 저장소 역사에는 데일리 실행이 섞여
있고, 재실행이나 복구 실행도 한 회로 셉니다. 정확히는 "진단 산출물을 남긴 실행"만 셉니다. 진단
파일이 아예 없는 회차는 목록에 들어오지 않아 연속을 끊지도 않고 한 회로 세지도 않습니다. 반대로
파일이 있는데 읽히지 않으면 연속을 끊고 경고를 남깁니다.

대상 권고는 화이트리스트로 좁힙니다(`ACTIONABLE_SOURCE_ACTIONS`). 셋뿐입니다.

- `KEEP_AND_FIX_PARSER`
- `REVIEW_SOURCE_GAP`
- `DOWNGRADE_GENERIC_SOURCE`

`KEEP_AND_MONITOR`가 빠진 것은 의도입니다. 그 값은 진단이 아무 문제도 못 찾았을 때 떨어뜨리는
기본값이라, 주워 담으면 멀쩡한 출처에 작업을 시키게 됩니다.

출처가 아니라 실행 전체를 가리키는 진단 두 갈래는 따로 정했습니다(#479, PR #1182). 커밋된 진단
31회분을 현재 코드로 다시 계산한 결과가 근거입니다. 초기 8회는 입력이 커밋되지 않아 재계산하지
못했습니다.

- `taxonomy_missing`은 **이번 실행에서 참이면 곧바로 초안 1건**을 냅니다. 연속을 기다리지 않습니다.
  재계산 가능한 23회 중 0회 참인 드문 신호이기 때문입니다. 예전 기록의 21/29회는 bucket이 빈 후보까지
  누락으로 세던 판정의 값이고, PR #1125가 그 판정을 `bucket && !KNOWN_CAMERA_BUCKETS.has(bucket)`로
  고쳤습니다. 이 초안은 `scope: 'run'`, 빈 `source_ids`, 진단이 쓰는 권고 코드 `ADD_MULTIMEDIA_BUCKET`을
  갖고 목록 맨 앞에 옵니다. 연속 횟수는 정보로만 싣고, 읽을 수 없는 회차는 이 연속도 끊습니다.
  소스 초안에는 `scope: 'source'`가 붙습니다.
- `duplicate_or_noop_source_discovery`는 **초안을 만들지 않습니다.** 켜지는 조건 중 하나(수동 후보와
  겹치는 URL이 1건 이상)가 기록된 31회 모두 참이라, 연결하면 매 실행 같은 초안이 나옵니다. owner
  결정으로 원인 쪽을 #1180에서 다룹니다.

산출물은 **검토용 초안일 뿐입니다.** GitHub 이슈를 만들지 않고, 발행 판정에도 들어가지 않습니다.
`source-followup-issues.json`과 같은 이름의 markdown 파일 두 개를 그 회차 뉴스룸 디렉터리에 씁니다.

돌리는 쪽은 생성 워크플로(03)입니다. 소스 품질 진단 스텝 바로 뒤에 `Draft source follow-up issues`
스텝이 매 실행 `npm run report:source-followup-issues`를 부릅니다. 이번 실행의 진단 파일과 `main`에
커밋된 이전 실행분을 함께 읽어 연속을 세므로 그 뒤여야 합니다. 초안이 0건이어도 파일은 생기고,
스텝이 실패해도 PR 생성과 발행 판정을 막지 않습니다(`continue-on-error`). 초안이 PR 본문에 어떻게
실리는지는 [[generator-publish]]에 있습니다.

## 관련 페이지

결정론적 선택은 [[generator-select]], 실패 분류와 코드는 [[reason-codes-and-failure-modes]],
품질 판정 흐름은 [[quality-gate-llm-handoff]]를 참고하세요.

## 구성 파일

- [candidate-diagnostics-backfill.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/candidate-diagnostics-backfill.js)
- [candidate-dispositions.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/candidate-dispositions.js)
- [diagnostics-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/diagnostics-helpers.js)
- [evidence-pack-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/evidence-pack-summary.js)
- [hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js)
- [source-effectiveness-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-effectiveness-report.js)
- [source-followup-issues.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-followup-issues.js)
- [source-quality-diagnosis-labels.ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis-labels.ko.js)
- [source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis.js)

---
**출처(repo 원본):** [src/generator/diagnostics/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/)  
*마지막 갱신: 2026-09-27*
