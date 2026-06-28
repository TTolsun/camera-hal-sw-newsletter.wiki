# src/shared/evidence

`src/shared/evidence`는 candidate에서 linked-evidence를 추출·해소(resolve)·진단하는 하위 디렉터리다.

- 추출: [linked-evidence-extractor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-extractor.js)가 candidate 텍스트에서 URL·Change-Id·bug id·CVE·anchor를 뽑아 evidence 후보로 만든다.
- 해소: [linked-evidence-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-resolver.js)가 `resolvers/` 하위의 source별 resolver(android-gerrit·cve·github·google-issue-tracker·mailing-list·generic-url)를 fetch-backed로 적용해 evidence를 확정한다.
- schema·types·diagnostics: `linked-evidence-schema.js`·`linked-evidence-types.js`·`linked-evidence-diagnostics.js`가 정규화와 진단을 담당한다.
- 상위 layer 개요는 [[shared]], 수집 흐름은 [[pipeline]] 참고.

## 구성 파일

- [event-bundle-builder.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/event-bundle-builder.js)
- [impact-classifier.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/impact-classifier.js)
- [linked-evidence-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-diagnostics.js)
- [linked-evidence-extractor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-extractor.js)
- [linked-evidence-link-classifier.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-link-classifier.js)
- [linked-evidence-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-resolver.js)
- [linked-evidence-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-schema.js)
- [linked-evidence-types.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-types.js)
- [android-gerrit-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/resolvers/android-gerrit-resolver.js)
- [cve-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/resolvers/cve-resolver.js)
- [generic-url-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/resolvers/generic-url-resolver.js)
- [github-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/resolvers/github-resolver.js)
- [google-issue-tracker-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/resolvers/google-issue-tracker-resolver.js)
- [mailing-list-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/resolvers/mailing-list-resolver.js)

---
**출처(repo 원본):** [src/shared/evidence/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/)  
*마지막 갱신: 2026-06-28*
