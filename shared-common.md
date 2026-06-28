# src/shared/common

`src/shared/common`은 shared layer의 runtime config·artifact path·policy loader를 담는 하위 디렉터리다.

- 핵심 모듈: [runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)(provider/model·fallback·stage routing 등 runtime 설정 해석), [artifact-paths.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/artifact-paths.js)(공개·산출물 디스크 경로 매핑).
- policy loader: [newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/newsletter-policy.js)(선택 window·bucket 등 정책 로드), [quality-gate-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/quality-gate-policy.js)(quality gate threshold 로드).
- 식별·정규화 헬퍼: `source-identity.js`·`article-identity.js`·`value-coercion.js`·`date-signals.js` 등 다른 모듈이 공유하는 순수 유틸.
- 상위 layer 개요는 [[shared]], 정책 단일 출처는 [[config-driven-policy]]·[[newsletter-policy-json]] 참고.

---
**출처(repo 원본):** [src/shared/common/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/)  
*마지막 갱신: 2026-06-28*
