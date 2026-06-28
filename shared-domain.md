# src/shared/domain

`src/shared/domain`은 newsletter 도메인 모델과 카메라 범위 분류 규칙을 담는 하위 디렉터리다.

- 카메라 범위: [aosp-camera-scope.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/aosp-camera-scope.js)가 candidate를 분류하는 bucket(direct_aosp_camera·camera_driver_image_pipeline 등)과 우선순위·정의를 정의한다.
- 도메인 모델: [newsletter-domain-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-schema.js)가 issue·article 필수 필드를 규정하고, `newsletter-domain-validate.js`·`newsletter-domain-normalize.js`·`newsletter-domain-errors.js`가 검증·정규화·오류 타입을 담당한다.
- 상위 layer 개요는 [[shared]], 범위·정책 단일 출처는 [[config-driven-policy]] 참고.

## 구성 파일

- [aosp-camera-scope.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/aosp-camera-scope.js)
- [newsletter-domain-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-errors.js)
- [newsletter-domain-normalize.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-normalize.js)
- [newsletter-domain-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-schema.js)
- [newsletter-domain-validate.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-validate.js)

---
**출처(repo 원본):** [src/shared/domain/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/)  
*마지막 갱신: 2026-06-28*
