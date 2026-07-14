# src/collector layer

candidate 수집 layer. 실제 후보 수집 런타임은 [src/shared/cli/collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)에 있고, `src/collector/` 폴더에는 [build-raw-candidate-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/collector/build-raw-candidate-pr-body.js) 한 파일만 있다(코드 기준; CLAUDE.md는 collect를 `src/shared/cli/`로 분류한다).

수집 흐름: [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) source registry를 읽어(`parseStructuredSources`, 없으면 `docs/NEWS_SOURCES.md` legacy) 각 source를 fetch한다. RSS/HTML을 파싱하고 `normalizeCandidate`로 정규화하면서 keyword score(`CAMERA_KEYWORDS`/`TECH_KEYWORDS`)·evidence metadata·`finalSelectionEligibility`(main/short/watchlist/exclude)·`decision`을 붙인다. 그다음 `dedupe`(url/title) → lookback window 필터 → score≥30 또는 high priority 필터 → `collapseSeriesRepresentatives`((source, seriesId)별 대표 1건으로 collapse해, 한 patch 시리즈가 자기 조각 수십 개로 per-source 캡을 소진하고 통째로 밀려나는 것을 막음. seriesId 없는 후보는 그대로 통과, #799) → `capPerSource`(source당 최대 8개) → 상위 40개(`MAX_FINAL_CANDIDATES`) slice 후 image candidate를 보강한다.

산출물: `writeManualCandidateArtifacts`가 `articles/content/collected-news/YYYY-MM-DD/`에 candidate JSON(manual-candidates.json + 호환용 candidates.json)을 쓰고, `articles/content/newsroom/YYYY-MM-DD/news-candidates.md`(편집장 요약 표)와 linked-evidence diagnostics를 함께 기록한다. 후보가 0개면 throw해 빈 artifact를 남기지 않는다.

`build-raw-candidate-pr-body.js`는 위 artifact를 읽어 사람이 리뷰할 RAW candidate PR body(요약·체크리스트·verdict·handoff)를 만든다. direct Camera/HAL 후보 수 등으로 다음 단계 진행 가능 여부(`run_02`/`strengthen_candidates`/`blocked`)를 판정한다.

여기서 선택 자체를 확정하지는 않는다. 후보를 모아 리뷰 가능한 artifact만 만들고, main 승격 결정은 deterministic selection이 맡는다. [[discovery]], [[pipeline]], [[deterministic-selection-vs-llm]]와 연결된다.

## 구성 파일

- [build-raw-candidate-pr-body.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/collector/build-raw-candidate-pr-body.js)

---
**출처(repo 원본):** [src/collector/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/collector/)  
*마지막 갱신: 2026-07-14*
