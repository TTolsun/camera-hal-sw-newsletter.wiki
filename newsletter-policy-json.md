# newsletter-policy.json

## 이 파일은 무엇인가

[src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)은
**뉴스레터 발행 정책의 단일 출처(source of truth)**입니다.

기사를 몇 개 낼지, 어떤 주제를 다룰지, 무엇을 발행 못 하게 막을지 같은 값이 여기 한곳에 모여 있습니다.
**이런 값은 코드에 박혀 있지 않습니다.** 그래서 정책을 바꾸려면 코드가 아니라 이 JSON을 고칩니다.
이것이 [[config-driven-policy]]에서 다루는 "정책은 config 기반" 원칙이고, 이 파일이 그 실제 데이터입니다.

파일 버전은 `schemaVersion: 1`로 표기합니다. 용어가 낯설면 [[glossary]]를 보세요.

## 주요 키

### `articlePolicy` — 기사 수와 주제 분류

- main article 개수(`mainArticleCount`)는 최소 1개(min), 최대 5개(max)입니다.
- `primaryCameraStack.buckets`는 카메라 본류 주제입니다.
  `direct_aosp_camera`, `camera_driver_image_pipeline`, `android` 셋입니다.
- `editorialPriority`는 다섯 bucket 전체의 편집 순서입니다. `direct_aosp_camera` →
  `cpp_ai_tooling_fallback` → `android` → `generic_tech_watchlist` → `camera_driver_image_pipeline`
  순이며, 결정론 정렬과 coverage 재조정이 1차 기준으로 씁니다.
- `independentMainBuckets`는 카메라 기사 수에도 보조 상한에도 세지 않는 독립 main 주제입니다.
  `cpp_ai_tooling_fallback` 하나입니다(예전에는 supporting이었습니다).
- `driverMainMaxAllowed: 2` — driver/image pipeline main 기사는 주간호당 최대 2개입니다.
- `supportingMainBuckets`는 main 기사가 될 수는 있지만 한 호에 최대 1개(`supportingMainMaxAllowed`)인
  주제입니다. `android_supporting` 하나입니다.
- `forbiddenMainBuckets`는 main 기사가 될 수 없는 주제입니다. `generic_tech_watchlist`가 여기 해당합니다.

### `weeklyArticlePolicy` — 위클리 발행 한도

- `dailyNewArticleLimit: 5`
- `weeklyArticleLimit: 10`
- `weeklyOverflowPolicy: "rank_then_drop"` (넘치면 순위를 매겨 뒤엣것을 버립니다)

자세한 내용은 [[weekly-newsletter-model]]을 보세요.

### `selectionWindowPolicy` — 후보가 얼마나 최근이어야 하는가

- `primarySelectionDays: 7`
- `fallbackSelectionDays: 21`
- `referenceContextDays: 35`

### `qualityGatePolicy` — 발행을 막는 조건

- quality threshold는 `threshold: 60`입니다.
- `hardFailConditions` 배열에 **협상 불가능한 차단 사유**가 들어 있습니다. 포함되는 조건은
  `source-less main article`, `source candidate binding failure`, `missing dated evidence`,
  `fact-check must_fix`, `duplicate source URL`,
  `undated watch/reference page promoted to main article` 등입니다.

[[quality-gate-llm-handoff]] 참고.

### 그 밖의 키

- `candidatePoolPreflight` — 후보 풀 사전점검.
- `catchUpPolicy` — 지난 소식을 뒤늦게 채우는 규칙. `maxReleaseClassArticles: 1`은 릴리스 채널
  후보만 쓰는 별도 레인의 호당 상한입니다. 0이거나 키가 없으면 그 레인은 꺼집니다([[generator-select]]).
- `headlinePolicy` — 홈페이지 헤드라인 규칙.
- `publishModePolicy` — DEEP/CONTEXT/QUIET 판정.
- `sourceEligibilityPolicy` — mailing-list 패치가 main article이 될 자격.
- `selectionScoringPolicy` — `mainArticleScoreThreshold: 42`. main article 점수 임계값이며 코드가 결정론적으로 씁니다.

## 짚어둘 점

CLAUDE.md는 이 파일을 "article count, bucket, selection window, quality threshold, hard-fail condition의
source of truth"라고 서술합니다. 실제 코드를 보면 **그 키들이 모두 존재하고**, 거기에 더해
weekly/catch-up/headline/publish-mode 정책 키까지 함께 담고 있습니다.

---
**출처(repo 원본):** [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)  
*마지막 갱신: 2026-09-20*
