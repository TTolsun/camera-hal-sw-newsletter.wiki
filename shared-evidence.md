# src/shared/evidence

기사에 담길 주장에는 근거가 필요합니다. `src/shared/evidence`는 그 **근거를 찾아내고, 진짜인지 확인하고,
안 되면 왜 안 됐는지 알려주는** 코드를 모아둔 곳입니다.

여기서 다루는 것은 linked evidence입니다. 후보 글이 링크로 가리키는 다른 자료(커밋·CVE·버그 등)까지
따라가서 확인한 근거를 말합니다. 용어가 낯설면 [[glossary]]를 보세요.

## 세 단계로 나뉜다

- **뽑기(추출)** — [linked-evidence-extractor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-extractor.js)가
  후보 텍스트에서 URL·Change-Id·bug id·CVE·anchor를 뽑습니다. 이 단계의 결과는 아직 근거 후보입니다.
- **확인하기(해소)** — [linked-evidence-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-resolver.js)가
  근거를 확정합니다. `resolvers/` 하위에 출처별 resolver가 있습니다(android-gerrit·cve·github·
  google-issue-tracker·mailing-list·generic-url). 허용된 경우에만 네트워크로 확인합니다.
- **정규화·진단** — `linked-evidence-schema.js`·`linked-evidence-types.js`·
  `linked-evidence-diagnostics.js`가 형식을 맞추고 진단을 담당합니다.

## 추출된 링크가 검증되지 않은 이유

[실행 설정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)의 기본값은 `extract_only`입니다.
링크가 발견돼도 이 모드에서는 네트워크 조회를 건너뜁니다.
[진단 보고서](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/evidence/linked-evidence-diagnostics.js)의 `linked_evidence_mode`와
`enable_network`를 먼저 확인하세요. `mode_extract_only`는 기본 설정에 따른 생략입니다.

`resolve_allowed_official_links`는 허용된 공식 링크만 조회합니다.
`offline_fixture_test`는 테스트가 넘긴 조회 함수가 있어야 동작합니다.
링크를 추출했다는 사실만으로 내용을 확인했다고 볼 수 없습니다.

상위 layer 개요는 [[shared]], 전체 수집 흐름은 [[pipeline]]을 보세요.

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
**출처(repo 원본):** [src/shared/evidence/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/evidence/) · [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)  
*마지막 갱신: 2026-12-15*
