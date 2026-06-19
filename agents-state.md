# state/AGENTS.md

[state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md)는 `state/`에 있는 파이프라인 운영 state의 계약을 정의합니다. 자세한 store 구조는 [[state-stores]]를 참고하세요.

- `state/`는 운영 state(source snapshot monitor, article exposure history)를 담는 곳입니다. 읽기 전용 source registry([src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json))와 서빙되는 site data(`articles/data/`)는 별도이므로 혼동하지 않습니다. source registry 편집 규칙은 그 파일을 소유한 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)에 있습니다.
- JSON 규칙: `state/` JSON 파일의 keys와 enum-like values는 영어로 유지하고, `schemaVersion`·`source_id` 같은 계약-bearing 값은 번역하지 않습니다.
- `state/source-monitor-registry.json`은 source snapshot monitor 계약입니다. `schemaVersion`, `source_id`, `url_patterns`, `date_extractors`, bounded fetch 값, boolean policy flag를 validator와 함께 갱신합니다.
- `state/source-snapshots/**`는 reviewable generated state이며 public newsletter renderer의 입력이 아닙니다.
- `processed_source_event_ids`, `processed_evidence_ids` 같은 내부 state는 public output에 노출하지 않습니다.
- state JSON 계약이나 표시값을 바꾼 뒤에는 `npm.cmd run validate:config`, `npm.cmd run validate:localization`, `npm.cmd run validate`를 실행합니다.

관련 문서: source registry는 [[shared]]·[[config-driven-policy]], state 소비 흐름은 [[pipeline]]과 연결됩니다.

---
**출처(repo 원본):** [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md) · [state/source-monitor-registry.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-monitor-registry.json) · [state/source-snapshots/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/source-snapshots/) · [state/article-exposure-history.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/article-exposure-history.json)  
*마지막 갱신: 2026-06-19*
