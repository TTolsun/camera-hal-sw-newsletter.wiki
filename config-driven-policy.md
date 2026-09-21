# config 기반 정책

README와 docs에 적힌 정책 문장들이 있습니다.

기사는 최대 몇 개인지, 며칠 이내 뉴스를 보는지 같은 것들이요.

그건 사람이 쓴 문장이 아닙니다. **만들어진 문장입니다.**

읽으라고 있는 것이지, 고치라고 있는 게 아닙니다.
거기를 고치면 정책은 안 바뀌고, 검증만 실패합니다.

왜 이렇게까지 할까요.

## 정본이 하나여야 하기 때문입니다

**기사 몇 개를 내는지, 며칠 이내 뉴스를 보는지 같은 값은 코드에 박혀 있지 않습니다.**
설정 파일 하나가 정본입니다.

정본은 [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)입니다.
기사 개수, bucket(주제 분류), 선정 기간, quality 기준값, hard-fail 조건이 모두 이 JSON에 모여 있습니다.

값이 여기 하나에만 있으니, 값을 바꾸려면 여기를 열 수밖에 없습니다.
코드를 뒤질 필요도, 어느 쪽이 진짜인지 헷갈릴 일도 없습니다.

## 그 파일에는 이런 값이 들어 있습니다

- **`articlePolicy.mainArticleCount`** = `{ "min": 1, "max": 5 }` — main 기사는 최소 1개, 최대 5개.
- **bucket(주제 분류)** — 카메라 본류는 `primaryCameraStack.buckets`에 셋입니다.
  `direct_aosp_camera`, `camera_driver_image_pipeline`, `android`.
  (Android 계열 세 분류는 `android` 하나로 합쳐졌습니다.) 그 밖에 `supportingMainBuckets`는
  `android_supporting` 하나이고, `cpp_ai_tooling_fallback`은 `independentMainBuckets`
  (카메라 기사 수에도 보조 상한에도 세지 않는 독립 main)로 분리됐으며, `forbiddenMainBuckets`에는
  `generic_tech_watchlist`가 들어 있습니다(main 기사가 될 수 없는 분류). bucket 전체의 편집
  순서는 `editorialPriority`가 정하고, driver main 기사는 `driverMainMaxAllowed`(2)로
  주간호당 상한이 걸립니다.
- **`selectionWindowPolicy`(선정 기간)** — `primarySelectionDays:7`,
  `fallbackSelectionDays:21`, `referenceContextDays:35`.
- **`qualityGatePolicy.threshold`** = `60`. `hardFailConditions`에는
  `source-less main article`, `source candidate binding failure`, `missing dated evidence`,
  `fact-check must_fix` 등 **11개 조건**이 있습니다.
  (이 `threshold` 값이 실제로 어떻게 쓰이는지는 [[quality-gate-llm-handoff]]를 함께 보세요.)
- **`weeklyArticlePolicy`** — 주간 발행 한도는 따로 분리되어 있습니다.
  `dailyNewArticleLimit:5`, `weeklyArticleLimit:10`. ([[weekly-newsletter-model]])

## 출처 목록은 다른 파일에 있습니다

[src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)은 위 정책과 별개인
**출처 목록(source registry)**입니다. 구성은 셋입니다.

- `schemaVersion:2`
- `sectionMap` — 카테고리를 뉴스레터 섹션으로 이어주는 표.
- `sources` — 출처 항목 73개의 배열(2026-09-06 실측). 이 값은 계속 늘어납니다.

각 출처는 수집·검증에 쓰는 정보를 가집니다. `priority`, `reliability`, `mainArticlePolicy`,
`linkedEvidencePolicy` 등입니다.

## 그래서 JSON을 고쳤으면 문서를 다시 만들어야 합니다

README와 docs에 적힌 정책 텍스트는 **위 JSON에서 만들어 낸 결과물**입니다.
그래서 JSON을 고쳤으면 반드시 다음을 실행해야 합니다.

```
npm.cmd run sync:policy-docs
```

`validate`에 포함된 `check:policy-docs`가 둘이 일치하는지 검사합니다.
안 맞으면 검증이 실패합니다.

이게 처음의 그 이야기입니다.

문서를 안 고치면 넘어가는 게 아니라, 검증이 막습니다.
문서만 고쳐도 마찬가지로 막힙니다.

## 남는 것

정본이 하나라는 건 사본을 없앤다는 뜻이 아닙니다.

README에도 docs에도 값은 여전히 적혀 있습니다. 사람은 그걸 읽습니다.

다만 그 사본을 **손으로 쓰지 않고 만들어 내고, 어긋나면 검증이 막습니다.**
정본을 하나로 만든 뒤, 그 하나에서 멀어지지 못하게 잠가둔 것입니다.

관련: [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[newsletter-policy-json]], [[agents-state]].

---
**출처(repo 원본):** [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)  
*마지막 갱신: 2026-09-20*
