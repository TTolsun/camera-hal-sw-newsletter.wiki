# config 기반 정책

**기사 몇 개를 내는지, 며칠 이내 뉴스를 보는지 같은 값은 코드에 박혀 있지 않습니다.**
설정 파일 하나가 정본입니다.

정본은 [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)입니다.
기사 개수, bucket(주제 분류), 선정 기간, quality 기준값, hard-fail 조건이 모두 이 JSON에 모여 있습니다.

## 실제로 들어 있는 값

- **`articlePolicy.mainArticleCount`** = `{ "min": 1, "max": 5 }` — main 기사는 최소 1개, 최대 5개.
- **bucket(주제 분류)** — 카메라 본류는 `primaryCameraStack.buckets`에 셋입니다.
  `direct_aosp_camera`, `camera_driver_image_pipeline`, `android_platform_camera_adjacent`.
  그 밖에 `supportingMainBuckets`가 있고, `forbiddenMainBuckets`에는
  `generic_tech_watchlist`가 들어 있습니다(main 기사가 될 수 없는 분류).
- **`selectionWindowPolicy`(선정 기간)** — `primarySelectionDays:7`,
  `fallbackSelectionDays:21`, `referenceContextDays:35`.
- **`qualityGatePolicy.threshold`** = `60`. `hardFailConditions`에는
  `source-less main article`, `source candidate binding failure`, `missing dated evidence`,
  `fact-check must_fix` 등 **11개 조건**이 있습니다.
  (이 `threshold` 값이 실제로 어떻게 쓰이는지는 [[quality-gate-llm-handoff]]를 함께 보세요.)
- **`weeklyArticlePolicy`** — 주간 발행 한도는 따로 분리되어 있습니다.
  `dailyNewArticleLimit:5`, `weeklyArticleLimit:10`. ([[weekly-newsletter-model]])

## 출처 목록은 별도 파일이다

[src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)은 위 정책과 별개인
**출처 목록(source registry)**입니다. 구성은 셋입니다.

- `schemaVersion:2`
- `sectionMap` — 카테고리를 뉴스레터 섹션으로 이어주는 표.
- `sources` — 약 68개 출처 항목의 배열.

각 출처는 수집·검증에 쓰는 정보를 가집니다. `priority`, `reliability`, `mainArticlePolicy`,
`linkedEvidencePolicy` 등입니다.

## 문서에 있는 정책 값은 자동 생성물이다

README와 docs에 적힌 정책 텍스트는 **위 JSON에서 만들어 낸 결과물**입니다.
그래서 JSON을 고쳤으면 반드시 다음을 실행해야 합니다.

```
npm.cmd run sync:policy-docs
```

`validate`에 포함된 `check:policy-docs`가 둘이 일치하는지 검사합니다.
안 맞으면 검증이 실패합니다.

관련: [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[newsletter-policy-json]], [[agents-state]].

---
**출처(repo 원본):** [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)  
*마지막 갱신: 2026-07-16*
