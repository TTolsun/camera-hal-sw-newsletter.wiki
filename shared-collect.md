# src/shared/collect

`src/shared/collect`는 source page/RSS parsing과 candidate collection 공통 로직을 담는 하위 디렉터리다.

- source 모니터링: [source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js)가 source별 변경을 추적해 candidate를 만들고, `source-quality-classifier.js`가 source 품질을 분류한다.
- parser: `source-item-parsers.js`·`news-source-section-resolver.js`·`versioned-release-row.js`·[libcamera-release-announcements.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/libcamera-release-announcements.js) 등 source 유형별 파서.
- 보안 게시판: [security-bulletin-cve.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-cve.js)가 Android Security Bulletin 월별 페이지를 따라가 카메라/미디어 CVE를 CVE별 후보로 만든다.
- followed-source 리졸버: [followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js)가 인덱스 페이지(월별/아카이브 링크)만 가진 공식 소스를 `source.id` 기준 레지스트리 테이블로 디스패치(새 리졸버는 테이블 항목만 추가, OCP)해 상세를 따라가 dated 후보를 만든다. 등록: `android-security-bulletin`·`libcamera-release-announcements`·[raspberrypi-libcamera-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/raspberrypi-libcamera-releases.js)(Raspberry Pi 다운스트림 libcamera `releases.atom`을 파싱해 릴리스 태그 후보를 만들고 `pios/`·`upstream/` packaging 태그는 제외 — upstream libcamera-devel 메일링엔 릴리스 공지가 없어 구조적으로 0건인 것과 대조. 업스트림 libcamera 릴리스는 GitLab tags atom(`gitlab.com/libcamera/libcamera/-/tags?format=atom`)으로 발표되며, 이를 감시하던 소스가 없어 W29에 upstream v0.7.2를 놓쳤다 → #798로 `libcamera-upstream-releases`를 [news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)에 추가했다. 단 이 소스는 followed-resolver가 아니라 일반 `parseRss` 경로로 수집한다)·[patchwork-libcamera-patches.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/patchwork-libcamera-patches.js)(`patchwork.libcamera.org` REST API의 patch 목록 JSON을 파싱해 patch별 실제 date로 dated 후보를 만들고, `project_mailing_list_source` cross-check 경로로 흘려보낸다 — summary에 카메라 키워드를 넣지 않고 relevance bucket 힌트도 안 줘 `technicalDepth`가 patch 제목만으로 결정되게 함으로써 실질 카메라 패치만 main 승급되고 dev churn은 watch에 남는다, #755). 또한 REST patch의 series id를 `seriesId`로 실어, 같은 patch 시리즈 조각을 [[shared-common]] `article-groups.js`의 시리즈 dedup이 하나의 대표 기사로 묶게 한다(#795·#796; patchwork 후보는 URL·message-id로 시리즈를 못 묶어 REST series id가 유일 신호다). 단 `seriesId`는 `normalizeCandidate`의 field whitelist를 통과해야 `candidates.json`에 남아 선정 dedup이 읽으므로 #797에서 whitelist에 추가했다.
- 폴백 억제 계약: followed-resolver가 등록된 소스는 큐레이션 추출이 비면 "이번 window 신호 없음"이므로 `shouldSuppressGenericFallback`가 제너릭 `parseRss`/`parseHtmlPage` 폴백을 막는다([collect-news-candidates.js:1382](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js#L1382)). 인덱스 나비링크(pipermail 아카이브·bulletin 목차)를 후보로 만들던 origin을 제거한다.
- 상위 layer 개요는 [[shared]], 전체 수집·발행 흐름은 [[pipeline]], collector entrypoint는 [[collector]] 참고.

## 구성 파일

- [collection-intent.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/collection-intent.js)
- [followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js)
- [libcamera-release-announcements.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/libcamera-release-announcements.js)
- [linked-release-note-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/linked-release-note-evidence.js)
- [news-source-section-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/news-source-section-resolver.js)
- [outgoing-links.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/outgoing-links.js)
- [patchwork-libcamera-patches.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/patchwork-libcamera-patches.js)
- [raspberrypi-libcamera-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/raspberrypi-libcamera-releases.js)
- [roundup-child-topic-extractor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/roundup-child-topic-extractor.js)
- [security-bulletin-cve.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-cve.js)
- [source-intelligence-utils.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-intelligence-utils.js)
- [source-item-parsers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-item-parsers.js)
- [source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js)
- [source-quality-classifier.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-quality-classifier.js)
- [versioned-release-row.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/versioned-release-row.js)

---
**출처(repo 원본):** [src/shared/collect/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/)  
*마지막 갱신: 2026-07-14*
