# 파이프라인 상태 저장소(state/)

파이프라인이 돌면서 쌓아 두는 **운영 state**를 모아 두는 폴더입니다. 쉽게 말해 "지금까지 무엇을
봤고 무엇을 내보냈는지"를 기억해 두는 곳입니다.

비슷해 보이지만 다른 것들과 구분해야 합니다.

- 읽기 전용 source registry([src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)) — 어디를 볼지 적어 둔 설정입니다.
- 서빙되는 site data(`articles/data/`) — 사이트가 실제로 보여 주는 데이터입니다.

상태 파일 자체를 사이트에 배포하지 않습니다. 다만 기기 우회 장부에서 검증한 일부 항목은
주간호 표를 만드는 데 씁니다. JSON 키와 열거값은 코드에서 읽으므로 번역하지 않습니다.

## 네 가지 핵심 저장소

### source-monitor-registry.json

source snapshot monitor 계약입니다. 어떤 출처를 어떻게 관찰할지 정의합니다.
source별로 다음을 담습니다.

- `source_id`
- `root_url`/`url_patterns`/`seed_urls`
- `date_extractors`
- `source_priority`/`selection_lane`/`expected_categories`
- bounded fetch 값 — `max_pages_per_run`, `fetch_timeout_ms`
- boolean policy flag — `content_hash_enabled`, `main_article_allowed`, `fallback_only`

### source-snapshots/

bounded fetch로 관찰한 source별 page snapshot입니다. 코드가 만들지만 사람이 검토할 수 있는
state입니다. page마다 다음을 추적합니다.

- url/title
- 여러 date extractor의 결과
- `content_hash`/`normalized_content_hash`
- `first_seen_at`/`last_seen_at`/`seen_count`/`status`

`processed_source_event_ids`, `processed_evidence_ids` 같은 내부 state도 여기 담기며,
public output에는 노출하지 않습니다.

### article-exposure-history.json

homepage headline 등에 무엇을 노출했는지 추적하는 forward-only state입니다.
한번 쌓인 기록을 되돌리지 않고 앞으로만 쌓는다는 뜻입니다. article별로 다음을 기록합니다.

- `article_identity_key`
- `series_identity_key`/`series_subject_key` — 시리즈 후보에만 붙습니다
- source/newsletter URL
- `exposure_type`과 누적 이력 `exposure_types`
- `headline_score`
- `reuse_reason`
- `first_exposed_at`/`last_exposed_at`/`exposure_count`
- `cooldown_until` — main 기사로 나간 기록에만 붙습니다

그리고 `coverage`로 forward-only 모드와 coverage 시작일을 명시합니다.

**시리즈 키 두 개가 URL 옆에 함께 붙는 이유**가 있습니다. 수집 단계는 한 패치 시리즈를 대표 1건으로
줄이는데 그 대표 URL이 주마다 바뀝니다. 지난주에 조각 URL로 발행한 시리즈가 이번 주에 커버레터 URL로
들어오면, URL만 보는 재게재 검사는 같은 시리즈를 못 알아보고 통과시킵니다. 그렇다고 identity 자체를
시리즈 인지형으로 바꾸면 이미 쌓인 기록의 키가 전부 달라져 조회가 통째로 깨집니다. 그래서 바꾸지 않고
옆에 병기합니다 (#1036·#1041).

두 키는 **쓰는 시점에 후보에서 유도해 저장합니다.** 읽는 시점에 `title`에서 다시 만들면 안 됩니다 —
`title`은 표시용 값이라 발행 단계의 홈페이지 헤드라인 갱신이 렌더된 한국어 헤드라인으로 덮어쓰고,
그러면 매 호의 헤드라인 기사 1건만 조용히 판정에서 빠집니다.

재게재 제한과 지난 소식 보충 여부는 `newsletter_article` 노출을 기준으로 합니다.
홈 헤드라인 노출만으로는 기사를 다시 쓰지 못하게 막지 않습니다.
`coverage`의 시작일과 과거 기록 보충 범위는 [[agents-state]]에서 확인하세요.

### quirk-ledger.json

[기기 우회 장부 생성기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-quirk-ledger-report.js)가 AndroidX Gerrit에서
기기별 우회 코드 변경을 조회합니다. [장부 저장 모듈](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/quirk-ledger-state.js)이
최근 12주를 보존합니다. 이번에 조회한 범위는 교체하고, 목록 조회에 실패하면 기존 상태를 유지합니다.

[공개 표](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js)에는 실제 코드에 등장하는 기기(`diff_code`)만
별도로 추려 냅니다. 커밋 설명이나 주석에만 등장하는 이름은 영향을 받는 기기로 단정할 수 없기 때문입니다.
`queried_windows`는 조회를 완료한 기간입니다. 기록이 없는 주와 조회했지만 변경이 없는 주를 구분합니다.

## 정본과 검증

[state/README.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/README.md)는 장부를 `shadow`로 소개합니다. 현재 주간 출력은
[weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)에서 장부를 읽습니다.
상세 기록·검증 계약은 [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md)를 따릅니다.

state JSON 계약이나 표시값을 바꾼 뒤에는 `npm.cmd run validate:config`, `validate:localization`,
`validate`를 실행합니다.

연관 페이지: [[collector]], [[discovery]], [[generator-select]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [state/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/state/) · [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md) · [state/README.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/README.md) · [state/source-monitor-registry.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-monitor-registry.json) · [state/source-snapshots/aosp-camera-docs.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-snapshots/aosp-camera-docs.json) · [state/article-exposure-history.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/article-exposure-history.json) · [state/quirk-ledger.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/quirk-ledger.json) · [src/generator/publish/build-quirk-ledger-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-quirk-ledger-report.js) · [src/generator/diagnostics/quirk-ledger-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/quirk-ledger-state.js) · [src/generator/render/device-workarounds.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js) · [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)  
*마지막 갱신: 2026-12-15*
