# state/AGENTS.md

[state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md)는 `state/` 폴더에 있는 파일들의 계약을 정의합니다.
`state/`에는 파이프라인 운영 state, 즉 파이프라인이 돌면서 기억해 두는 값이 들어 있습니다.
출처 모니터와 관측 기록, 기사 노출 이력, 기기 우회 장부가 여기에 속합니다.
각 store가 어떻게 생겼는지는 [[state-stores]]를 보세요.

## 이 셋을 혼동하지 않기

이름이 비슷해 섞이기 쉽지만 서로 다른 것들입니다.

- `state/` — 운영 state입니다.
- [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) — 읽기 전용
  source registry입니다.
- `articles/data/` — 서빙되는 site data입니다.

source registry를 고치는 규칙은 여기가 아니라, 그 파일을 소유한
[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)에 있습니다.

## JSON 규칙

- `state/` JSON 파일의 key와 enum-like value는 영어로 유지합니다.
- `schemaVersion`, `source_id` 같은 계약-bearing 값은 번역하지 않습니다.

## 각 store 규칙

- `state/source-monitor-registry.json`은 source snapshot monitor 계약입니다.
  `schemaVersion`, `source_id`, `url_patterns`, `date_extractors`, bounded fetch 값,
  boolean policy flag는 validator와 함께 갱신합니다.
- `state/source-snapshots/**`는 reviewable generated state입니다.
  public newsletter renderer의 입력이 아닙니다.
- `processed_source_event_ids`, `processed_evidence_ids` 같은 내부 state는
  public output에 노출하지 않습니다.

### 기사 노출 이력을 볼 때

재게재 제한과 지난 소식 보충 여부를 판정할 때는 `exposure_type` 또는 `exposure_types`에
`newsletter_article`이 있는 기록만 셉니다. `homepage_headline`만 있는 기록은 제외합니다.

`coverage`는 사람이 이력의 범위를 파악할 때 쓰는 선언입니다. 과거 호에 복사된 값보다
[현재 노출 이력](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/article-exposure-history.json)이 우선합니다.
시작일은 [재게재 검사](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-republication-cooldown.test.js)의
`BACKFILL_WINDOW_START`와 일치해야 합니다. 지난 소식을 찾는 기간을 늘리거나 이전 주를 다시 실행하면
기록 시작 전의 기사가 다시 선정될 수 있습니다. (#1037)

### 기기 우회 장부를 보완할 때

`state/quirk-ledger.json`은 `npm run report:quirk-ledger`로만 갱신합니다. 빠진 조회 기간은
`--since`와 `--until`로 지정하고, `queried_windows`를 추측해 쓰지 않습니다.
제조사나 SoC를 임의로 매핑하지 않습니다. `exynos` 표시는 근거 문자열이 필요합니다.
조회 실패와 주간호 공개 표에 적용되는 규칙은 [[state-stores]]에 있습니다.

## 검증

state JSON 계약이나 표시값을 바꾼 뒤에는 다음을 실행합니다.

- `npm.cmd run validate:config`
- `npm.cmd run validate:localization`
- `npm.cmd run validate`

## 관련 문서

source registry는 [[shared]]·[[config-driven-policy]], state 소비 흐름은 [[pipeline]]과
연결됩니다.

---
**출처(repo 원본):** [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md) · [state/source-monitor-registry.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-monitor-registry.json) · [state/source-snapshots/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/state/source-snapshots/) · [state/article-exposure-history.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/article-exposure-history.json) · [state/quirk-ledger.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/quirk-ledger.json) · [src/shared/test/contract/selection-republication-cooldown.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/contract/selection-republication-cooldown.test.js)  
*마지막 갱신: 2026-12-15*
