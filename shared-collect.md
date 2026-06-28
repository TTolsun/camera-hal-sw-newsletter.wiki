# src/shared/collect

`src/shared/collect`는 source page/RSS parsing과 candidate collection 공통 로직을 담는 하위 디렉터리다.

- source 모니터링: [source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js)가 source별 변경을 추적해 candidate를 만들고, `source-quality-classifier.js`가 source 품질을 분류한다.
- parser: `source-item-parsers.js`·`news-source-section-resolver.js`·`versioned-release-row.js`·[libcamera-release-announcements.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/libcamera-release-announcements.js) 등 source 유형별 파서.
- 보안 게시판: [security-bulletin-cve.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-cve.js)가 Android Security Bulletin 월별 페이지를 따라가 카메라/미디어 CVE를 CVE별 후보로 만든다.
- 상위 layer 개요는 [[shared]], 전체 수집·발행 흐름은 [[pipeline]], collector entrypoint는 [[collector]] 참고.

---
**출처(repo 원본):** [src/shared/collect/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/)  
*마지막 갱신: 2026-06-28*
