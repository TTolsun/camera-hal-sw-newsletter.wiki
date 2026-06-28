# newsletter-policy.json

[src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)은 발행 정책의 단일 출처(source of truth)이며 `schemaVersion: 1`로 버전을 표기한다. [[config-driven-policy]]에서 다루는 "정책은 config 기반" 원칙의 실제 데이터 파일이다.

주요 키:
- `articlePolicy` — main article 개수(`mainArticleCount`: min 1, max 5)와 bucket 분류. `primaryCameraStack.buckets`는 `direct_aosp_camera`, `camera_driver_image_pipeline`, `android_platform_camera_adjacent`이고, `forbiddenMainBuckets`는 `generic_tech_watchlist`다.
- `weeklyArticlePolicy` — 위클리 발행 한도(`dailyNewArticleLimit: 5`, `weeklyArticleLimit: 10`, `weeklyOverflowPolicy: "rank_then_drop"`). [[weekly-newsletter-model]] 참고.
- `selectionWindowPolicy` — selection window: `primarySelectionDays: 7`, `fallbackSelectionDays: 21`, `referenceContextDays: 35`.
- `qualityGatePolicy` — quality threshold(`threshold: 60`)와 `hardFailConditions` 배열. hard-fail 조건에는 `source-less main article`, `source candidate binding failure`, `missing dated evidence`, `fact-check must_fix`, `duplicate source URL`, `undated watch/reference page promoted to main article` 등이 포함된다. [[quality-gate-llm-handoff]] 참고.
- 그 외 `candidatePoolPreflight`, `catchUpPolicy`, `headlinePolicy`, `publishModePolicy`(DEEP/CONTEXT/QUIET 판정), `sourceEligibilityPolicy`(mailing-list 패치의 main article 자격), `selectionScoringPolicy`(`mainArticleScoreThreshold: 42` — deterministic main article 점수 임계값) 키가 있다.

주의: CLAUDE.md는 이 파일이 "article count, bucket, selection window, quality threshold, hard-fail condition의 source of truth"라고 서술하는데, 실제 코드를 보면 그 키들이 모두 존재하며 추가로 weekly/catch-up/headline/publish-mode 정책 키까지 함께 담고 있다.

---
**출처(repo 원본):** [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)  
*마지막 갱신: 2026-06-28*
