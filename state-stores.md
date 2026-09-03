# 파이프라인 상태 저장소(state/)

파이프라인이 돌면서 쌓아 두는 **운영 state**를 모아 두는 폴더입니다. 쉽게 말해 "지금까지 무엇을
봤고 무엇을 내보냈는지"를 기억해 두는 곳입니다.

비슷해 보이지만 다른 것들과 구분해야 합니다.

- 읽기 전용 source registry([src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)) — 어디를 볼지 적어 둔 설정입니다.
- 서빙되는 site data(`articles/data/`) — 사이트가 실제로 보여 주는 데이터입니다.

`state/`의 파일은 public newsletter renderer의 입력이 아닙니다. 즉 이 파일들이 곧바로 사이트 화면이
되지는 않습니다. 안에 있는 JSON key와 enum 같은 값은 machine contract, 즉 기계가 읽는 약속이라
번역하지 않습니다([[agents-state]] 참고).

## 세 가지 핵심 저장소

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

## 정본과 검증

실제 코드(파일 구성)는 [state/README.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/README.md)가 정리한 3분류와 일치합니다.
상세 계약과 검증 규칙의 정본은 [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md)입니다.

state JSON 계약이나 표시값을 바꾼 뒤에는 `npm.cmd run validate:config`, `validate:localization`,
`validate`를 실행합니다.

연관 페이지: [[collector]], [[discovery]], [[generator-select]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [state/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/) · [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md) · [state/README.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/README.md) · [state/source-monitor-registry.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-monitor-registry.json) · [state/source-snapshots/aosp-camera-docs.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-snapshots/aosp-camera-docs.json) · [state/article-exposure-history.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/article-exposure-history.json)  
*마지막 갱신: 2026-09-03*
