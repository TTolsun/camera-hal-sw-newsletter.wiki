# src/shared/domain

`src/shared/domain`은 두 가지를 담습니다. 하나는 **뉴스레터의 도메인 모델**, 즉 기사와 issue가 어떤
모양이어야 하는가입니다. 다른 하나는 **카메라 범위 분류 규칙**, 즉 "이 뉴스가 우리가 다룰 카메라
이야기가 맞는가"를 가리는 규칙입니다.

두 번째가 이 저장소의 핵심 판정 규칙입니다. 상위 layer 개요는 [[shared]], 범위·정책의 단일 출처는
[[config-driven-policy]]를 보세요.

## 카메라 범위 분류

[aosp-camera-scope.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/aosp-camera-scope.js)가 candidate를 bucket으로 분류합니다.
bucket은 후보의 주제 분류입니다(`direct_aosp_camera`·`camera_driver_image_pipeline` 등). 이 파일이
bucket의 정의와 우선순위를 정합니다. bucket이 무엇인지는 [[glossary]]에 있습니다.

분류가 중요한 이유는 간단합니다. 카메라 본류로 분류돼야 main 기사가 될 수 있기 때문입니다.
`generic_tech_watchlist`로 떨어지면 그냥 지켜보는 항목이 됩니다.

## 드라이버 이름 자체가 카메라 근거다

문제는 제목이 짧을 때입니다. 커널 패치 제목에는 "camera"나 "image" 같은 말이 아예 없을 수 있습니다.
사람은 `media: rkisp1: …`만 봐도 카메라 ISP 드라이버인 줄 알지만, 단어만 찾는 코드는 놓칩니다.

그래서 `DRIVER_PATTERNS`는 `\bISP\b` 인접 패턴 외에 **벤더 카메라/ISP 드라이버 모듈명 자체를 직접
인식**합니다(`atomisp`·`rkisp\d*`·`camss`·`mtk-isp`·`mtk-cam`). 별도 image/sensor 리터럴이 없는 짧은 lore
패치 제목도 `generic_tech_watchlist`가 아니라 `camera_driver_image_pipeline`로 분류됩니다.
드라이버 이름이 그 자체로 카메라 근거이기 때문입니다 (#744). 선정 점수와 게이트는 그대로입니다.

같은 취지로 두 패턴을 더 인식합니다.

- `uvcvideo` — USB Video Class webcam 드라이버입니다.
- `vidioc_[a-z]` — V4L2 `VIDIOC_*` userspace ioctl 식별자입니다.

USB 웹캠과 V4L2 ioctl 제목을 놓치지 않으려는 것입니다(#739 recall, PR #754). 이것도 분류만 확장했고
게이트는 불변입니다.

## 공용 토큰은 문맥을 봐야 한다 — STRONG과 SHARED

위까지가 "놓치지 말자" 방향이었다면, #795는 반대 방향을 보강했습니다. **엉뚱한 것을 집지 말자**는
쪽입니다.

왜 필요했나. 공용 V4L2/media 토큰(`V4L2`·`vidioc_`·`media controller`·`DMA-BUF`)은 카메라 전용이
아닙니다. video decoder/encoder도, DVB도, 튜너도 같은 API를 씁니다. 그러니 이 토큰이 보인다고
카메라라고 단정하면 코덱 기사가 카메라 bucket으로 샙니다.

그래서 `DRIVER_PATTERNS`를 두 목록으로 분리했습니다.

- **`STRONG_CAMERA_DRIVER_PATTERNS`** — 벤더 카메라/ISP 드라이버명, image sensor, CSI-2, libcamera,
  그리고 libcamera의 공용 알고리즘 라이브러리 `libipa`입니다 (#821 추가).
  이건 **무조건 카메라 근거**입니다. 문맥을 볼 필요가 없습니다.
- **`SHARED_MEDIA_API_PATTERNS`** — 공용 토큰입니다. **문맥 게이트**를 통과해야 근거로 칩니다.

### 판정 규칙

`driverEvidenceTerms`가 판정합니다. 규칙은 한 줄입니다.

> 비카메라 미디어 신호(`vdec`/`venc`/codec/DVB 등)가 있고 카메라 특정 토큰이 없으면, SHARED를
> 카메라 근거로 세지 않는다.

두 조건이 **모두** 맞아야 뺍니다. 그래서 결과가 이렇게 갈립니다.

- `media: meson: vdec` 같은 순수 video decoder — 비카메라 신호가 있고 카메라 토큰이 없습니다.
  `generic_tech_watchlist`로 흘려보냅니다.
- rkisp·camss·uvcvideo·image sensor 항목 — 카메라 특정 토큰이 있습니다. 디코드 언급이 섞여 있어도
  그대로 유지합니다. 과도한 제외는 없습니다.

`STRONG_CAMERA_DRIVER_PATTERNS`는 export합니다. 벤더 ISP 토큰을 한 곳에서만 관리하기 위해서입니다.
재사용하는 곳은 두 곳입니다. 하나는 선정 점수기입니다 (#792). 다른 하나는 수집 쪽 evidence 파서
`componentFromText`입니다 — 일반 component 패턴이 못 잡은 제목에서 이 어휘로 폴백하되,
토큰 길이의 매치만 근거로 인정합니다 (#821).

## 도메인 모델

- [newsletter-domain-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-schema.js) — issue와 article의 필수
  필드를 규정합니다.
- `newsletter-domain-validate.js` — 검증을 담당합니다.
- `newsletter-domain-normalize.js` — 정규화를 담당합니다.
- `newsletter-domain-errors.js` — 오류 타입을 담당합니다.

## 구성 파일

- [aosp-camera-scope.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/aosp-camera-scope.js)
- [newsletter-domain-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-errors.js)
- [newsletter-domain-normalize.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-normalize.js)
- [newsletter-domain-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-schema.js)
- [newsletter-domain-validate.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/newsletter-domain-validate.js)

---
**출처(repo 원본):** [src/shared/domain/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/)  
*마지막 갱신: 2026-07-29*
