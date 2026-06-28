# 파이프라인 상태 저장소(state/)

`state/`는 파이프라인이 실행 중에 쌓는 **운영 state**를 둡니다. 읽기 전용 source registry([src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json))나 서빙되는 site data(`articles/data/`)와는 구분되는 곳이며, 여기 파일은 public newsletter renderer 입력이 아닙니다. JSON key와 enum-like 값은 machine contract라서 번역하지 않습니다([[agents-state]] 참고).

세 가지 핵심 저장소가 있습니다.

- **source-monitor-registry.json** — source snapshot monitor 계약입니다. source별로 `source_id`, `root_url`/`url_patterns`/`seed_urls`, `date_extractors`, `source_priority`/`selection_lane`/`expected_categories`, bounded fetch 값(`max_pages_per_run`, `fetch_timeout_ms`), boolean policy flag(`content_hash_enabled`, `main_article_allowed`, `fallback_only`)을 담아 어떤 출처를 어떻게 관찰할지 정의합니다.
- **source-snapshots/** — bounded fetch로 관찰한 source별 page snapshot의 reviewable generated state입니다. page마다 url/title, 여러 date extractor 결과, `content_hash`/`normalized_content_hash`, `first_seen_at`/`last_seen_at`/`seen_count`/`status`를 추적합니다. `processed_source_event_ids`, `processed_evidence_ids` 같은 내부 state도 여기 담기며 public output에 노출하지 않습니다.
- **article-exposure-history.json** — homepage headline 등 노출 이력을 추적하는 forward-only state입니다. article별로 `article_identity_key`, source/newsletter URL, `exposure_type`, `headline_score`, `reuse_reason`, `first_exposed_at`/`last_exposed_at`/`exposure_count`를 기록하고, `coverage`로 forward-only 모드와 coverage 시작일을 명시합니다.

코드(실제 파일)는 [state/README.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/README.md)가 정리한 3분류와 일치하며, 상세 계약·검증 규칙의 정본은 [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md)입니다. state JSON 계약·표시값을 바꾼 뒤에는 `npm.cmd run validate:config`, `validate:localization`, `validate`를 실행합니다.

연관 페이지: [[collector]], [[discovery]], [[generator-select]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [state/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/) · [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md) · [state/README.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/README.md) · [state/source-monitor-registry.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-monitor-registry.json) · [state/source-snapshots/aosp-camera-docs.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-snapshots/aosp-camera-docs.json) · [state/article-exposure-history.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/article-exposure-history.json)  
*마지막 갱신: 2026-06-28*
