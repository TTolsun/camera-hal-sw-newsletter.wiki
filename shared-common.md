# src/shared/common

`src/shared/common`은 shared layer의 runtime config·artifact path·policy loader를 담는 하위 디렉터리다.

- 핵심 모듈: [runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)(provider/model·fallback·stage routing 등 runtime 설정 해석), [artifact-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/artifact-paths.js)(공개·산출물 디스크 경로 매핑).
- policy loader: [newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/newsletter-policy.js)(선택 window·bucket에 더해 quality gate threshold까지 — `getQualityGatePolicy`/`qualityGatePolicy` export — 정책 로드), [quality-gate-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/quality-gate-policy.js)(threshold가 아니라 content-quality 정규식 패턴·상수 목록(`SCOPE_SCORE_FIELDS`·`TOPIC_TIER_BUCKETS`·`LINKED_EVIDENCE_*`·`BRIEFING_*`)을 제공하며 [[generator-quality]]의 newsletter-quality.js가 소비).
- 식별·정규화 헬퍼: `source-identity.js`·`article-identity.js`·`value-coercion.js`·`date-signals.js` 등 다른 모듈이 공유하는 순수 유틸.
- 시리즈/그룹 dedup: [article-groups.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/article-groups.js)가 patch 시리즈 그룹 키를 만든다. generic `seriesKey`/`seriesPatchNumber`는 lore.kernel.org 시리즈(message-id의 date-slug/datetime.pid base + patch 번호)와 patchwork.libcamera.org 시리즈(수집기가 실어준 REST `seriesId` + 제목의 `x/N`)를 모두 커버한다(source별 파서를 generic 키 뒤에 둠). [[generator-select]]의 `candidatesAreDuplicate`·`shouldPreferDuplicateCandidate`·`fallbackGroupKey`가 이를 소비해 한 시리즈를 patch 번호 최저 대표 하나로 collapse한다. #795 이전엔 `loreSeriesKey`가 lore 전용이라 patchwork 시리즈 조각이 각각 main slot을 도배했다.
- 상위 layer 개요는 [[shared]], 정책 단일 출처는 [[config-driven-policy]]·[[newsletter-policy-json]] 참고.

## 구성 파일

- [article-groups.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/article-groups.js)
- [article-identity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/article-identity.js)
- [artifact-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/artifact-paths.js)
- [audit-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/audit-paths.js)
- [candidate-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/candidate-artifacts.js)
- [common.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/common.js)
- [date-signals.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/date-signals.js)
- [editor-pr-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/editor-pr-summary.js)
- [json.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/json.js)
- [markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/markdown.js)
- [newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/newsletter-policy.js)
- [playlist-url.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/playlist-url.js)
- [publication-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/publication-mode.js)
- [quality-gate-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/quality-gate-policy.js)
- [runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)
- [section-identity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/section-identity.js)
- [selection-normalizers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/selection-normalizers.js)
- [source-identity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/source-identity.js)
- [source-url-key.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/source-url-key.js)
- [status-format.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/status-format.js)
- [text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/text.js)
- [value-coercion.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/value-coercion.js)

---
**출처(repo 원본):** [src/shared/common/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/)  
*마지막 갱신: 2026-07-14*
