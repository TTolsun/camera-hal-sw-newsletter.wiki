# config 기반 정책

이 저장소의 발행 정책은 코드에 하드코딩되지 않고 [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)이 단일 출처(source of truth)다. article count, bucket 분류, selection window, quality threshold, hard-fail condition이 모두 이 JSON에 모여 있다.

실제 키 예시:
- `articlePolicy.mainArticleCount` = `{ "min": 1, "max": 5 }`, bucket은 `primaryCameraStack.buckets`(`direct_aosp_camera`, `camera_driver_image_pipeline`, `android_platform_camera_adjacent`)와 `supportingMainBuckets`, `forbiddenMainBuckets`(`generic_tech_watchlist`)로 정의.
- `selectionWindowPolicy` = `primarySelectionDays:7`, `fallbackSelectionDays:21`, `referenceContextDays:35`.
- `qualityGatePolicy.threshold` = `60`, `hardFailConditions`에 `source-less main article`, `source candidate binding failure`, `missing dated evidence`, `fact-check must_fix` 등 11개 조건.
- weekly 발행 관련은 `weeklyArticlePolicy`(`dailyNewArticleLimit:5`, `weeklyArticleLimit:10`)에 분리되어 있다(참고: [[weekly-newsletter-model]]).

[src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)은 별도의 source registry로, `schemaVersion:2`, 카테고리를 뉴스레터 섹션으로 매핑하는 `sectionMap`, 그리고 약 68개 source 항목을 담은 `sources` 배열로 구성된다. 각 source는 `priority`, `reliability`, `mainArticlePolicy`, `linkedEvidencePolicy` 같은 수집·검증용 메타데이터를 가진다.

README와 docs에 들어 있는 정책 텍스트는 이 JSON에서 생성된 산출물이므로 JSON을 고친 뒤에는 `npm.cmd run sync:policy-docs`를 실행해야 하고, `validate`에 포함된 `check:policy-docs`가 둘의 일치를 검증한다.

관련: [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[newsletter-policy-json]], [[agents-state]].

---
**출처(repo 원본):** [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)  
*마지막 갱신: 2026-07-14*
