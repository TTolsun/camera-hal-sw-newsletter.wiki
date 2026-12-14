# src/shared/domain

`src/shared/domain`은 두 가지를 담습니다. 하나는 **뉴스레터의 도메인 모델**, 즉 기사와 issue가 어떤
모양이어야 하는가입니다. 다른 하나는 **카메라 범위 분류 규칙**, 즉 "이 뉴스가 우리가 다룰 카메라
이야기가 맞는가"를 가리는 규칙입니다.

두 번째가 이 저장소의 핵심 판정 규칙입니다. 상위 layer 개요는 [[shared]], 범위·정책의 단일 출처는
[[config-driven-policy]]를 보세요.

## 카메라 범위 분류

[aosp-camera-scope.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/aosp-camera-scope.js)가 candidate를 bucket으로 분류합니다.
bucket은 후보의 주제 분류입니다(`direct_aosp_camera`·`camera_driver_image_pipeline` 등). 이 파일이
bucket을 분류하고 [정책 파일](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)의 `editorialPriority` 순서를 읽습니다. bucket이 무엇인지는 [[glossary]]에 있습니다.

주제 분류에 따라 main 자격과 기사 수 제한이 달라집니다.
`generic_tech_watchlist`는 main으로 올릴 수 없습니다.
`cpp_ai_tooling_fallback`은 카메라 본류 수와 보조 기사 상한에 포함하지 않는 독립 주제입니다.
카메라 본류가 없는 호도 허용됩니다. 출처와 날짜 근거는 독립 주제에도 필요합니다.

## 독자 의견이 후보 검토에 반영되는 조건

[editorial-feedback.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/editorial-feedback.js)는
[검토 기록](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/editorial-feedback.json)과 추가 입력에서 형식과 범위를 확인합니다.
`issue` 의견은 검토일에, `ongoing` 의견은 검토일부터 적용합니다.
정규화한 URL과 지정한 버전을 대조해 마지막으로 일치하는 의견을 씁니다.
의견만으로 새 출처를 만들 수 없습니다.

[release-signals.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/release-signals.js)는 릴리스의 버전과 URL, 동작 변경을 함께 검사합니다.
Codex·Claude Code의 테스트 실패 감지나 중단된 작업 재개, GKI의 최초 정식 빌드를 구별합니다.
[[collector]]는 이 신호를 검토 순서에 반영합니다. GKI 행의 발행 범위는 [[shared-collect]]에서 확인합니다.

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

## 근거는 한 필드 안에서만 찾는다

분류기는 후보의 여러 필드를 이어 붙인 글 하나에서 근거를 찾습니다. 이 글은 `candidateArticleText`가 만듭니다.
필드는 **줄바꿈으로** 잇습니다. 공백으로 이으면 서로 다른 필드가 한 문장처럼 읽히기 때문입니다.

- 이어 붙이는 필드는 title, summary, version_or_release, api_or_component, behavior_change, reason 계열입니다.
- **근접 패턴**은 두 단어가 한 문장 안에서 가까이 나오는지 보는 패턴입니다(예: `Claude Code` 뒤 180자 안의 `build`).
  "한 문장 안"은 `[^.\n]{0,N}`으로 씁니다. 그래서 줄바꿈으로 이으면 필드 경계를 넘지 못합니다.
- `\s+`로 단어를 잇는 패턴(예: `\bAndroid\s+CLI\b`)은 `\s`가 줄바꿈과도 맞으므로 지금도 경계를 넘을 수 있습니다.

공백 연결이 실제로 낸 오분류가 있습니다. 은행의 Claude 도입 보도자료에서 `api_or_component`의 "Claude Code"와
`behavior_change` 인용문의 "build"가 이어져 `cpp_ai_tooling_fallback`이 됐고, 호의 첫 기사가 됐습니다 (#1233, PR #1235).

요약에 URL이 섞이면 그 점(`.`)도 문장 끝으로 읽혀, 같은 필드 안의 근거가 끊길 수 있습니다.
Claude Blog 기사가 실제로 그랬습니다. 게시 정보 목록의 `Copy link https://…`가 요약에 들어가 진짜 도구 기사가 watchlist로 내려갔습니다.
이 목록은 이제 수집 단계에서 걷어냅니다([[shared-collect]]) (PR #1237).

버킷은 수집기가 후보를 만들 때 **한 번** 정합니다. 선정·기사 단계는 저장된 `relevance_bucket`이 있으면 그 값을 씁니다.
저장된 후보를 그대로 다시 분류하면 안 됩니다. `reason`·`collection_reason`에 버킷 정의 문장이 들어 있어
분류기가 그 문장을 근거로 다시 읽기 때문입니다. 영향을 재려면 수집기 입력 필드만 골라 넣습니다.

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
- [camera-change-layer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/camera-change-layer.js) — Gerrit 변경의 project와 바뀐 파일 경로로 카메라 변경 계층(CameraX, Camera2 framework, CameraService, HAL 인터페이스·구현, 플랫폼 테스트)을 판정합니다. 커밋 메시지의 증상 서술은 보지 않습니다.
- [editorial-feedback.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/editorial-feedback.js) — 검토 의견을 검증하고 대상 후보와 처리 결과를 연결합니다.
- [release-signals.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/release-signals.js) — 동작 변경이 확인된 개발 도구·커널 릴리스를 구분합니다.

---
**출처(repo 원본):** [src/shared/domain/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/domain/) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/editorial-feedback.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/editorial-feedback.json)  
*마지막 갱신: 2026-12-15*
