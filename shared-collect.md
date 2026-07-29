# src/shared/collect

뉴스레터를 만들려면 먼저 재료가 있어야 합니다. `src/shared/collect`는 **바깥 웹페이지와 RSS를 읽어
후보를 만들어 내는** 공통 코드를 담습니다.

후보(candidate)란 아직 기사가 아니라 기사가 될 수도 있는 뉴스 항목 하나입니다([[glossary]]).
여기서 만든 후보를 뒷단계가 고르고 씁니다. 전체 흐름은 [[pipeline]], 수집 명령의 진입점은 [[collector]],
상위 layer 개요는 [[shared]]를 보세요.

## 기본 구성

- **source 모니터링** — [source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js)가 source별 변경을
  추적해 candidate를 만듭니다. 감시 대상은 [[state-stores]] registry의 seed URL입니다.
  AOSP 카메라 문서에 더해 Camera ITS 문서 페이지도 봅니다 (#823).
  devsite 꼬리글의 "Last updated" 날짜를 연도만 잡아 매년 1월 1일로 둔갑시키던 추출 버그도
  같이 고쳤습니다 — 이제 문구 뒤 전체 구간을 날짜 매처에 넘겨 온전한 날짜를 뽑습니다 (#823).
- **source 품질 분류** — `source-quality-classifier.js`가 source 품질을 분류합니다.
- **parser** — source 유형마다 파서가 다릅니다. `source-item-parsers.js`·
  `news-source-section-resolver.js`·`versioned-release-row.js`·
  [libcamera-release-announcements.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/libcamera-release-announcements.js) 등이 있습니다.
- **보안 게시판** — [security-bulletin-cve.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-cve.js)가 Android
  Security Bulletin 월별 페이지를 따라가, 카메라/미디어 CVE를 CVE별 후보로 만듭니다.

## 인덱스 페이지만 있는 소스 따라가기 (followed-source 리졸버)

어떤 공식 소스는 목록 페이지밖에 없습니다. 월별 링크나 아카이브 링크만 나열되어 있고, 정작 내용은
그 링크를 눌러야 나옵니다. 이런 소스를 목록째 후보로 만들면 알맹이 없는 항목만 쌓입니다.

[followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js)가 이 문제를
맡습니다. `source.id` 기준 레지스트리 테이블로 소스마다 맞는 리졸버를 디스패치한 뒤, 링크를 따라가
날짜가 있는(dated) 후보를 만듭니다. 새 리졸버를 붙일 때는 테이블에 항목만 추가하면 됩니다(OCP).

등록된 소스는 넷입니다.

- `android-security-bulletin`
- `libcamera-release-announcements`
- [raspberrypi-libcamera-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/raspberrypi-libcamera-releases.js)
- [patchwork-libcamera-patches.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/patchwork-libcamera-patches.js)

뒤의 둘은 사연이 있어서 따로 설명합니다.

### Raspberry Pi libcamera 릴리스

Raspberry Pi 다운스트림 libcamera의 `releases.atom`을 파싱해 릴리스 태그 후보를 만듭니다.
`pios/`·`upstream/` packaging 태그는 제외합니다.

이 소스가 필요한 이유는 대조해 보면 드러납니다. upstream libcamera-devel 메일링에는 릴리스 공지가
아예 없어서 구조적으로 0건입니다. 즉 메일링만 봐서는 릴리스를 알 수 없습니다.

### upstream libcamera 릴리스는 GitLab에서 발표된다

업스트림 libcamera 릴리스는 GitLab tags atom으로 발표됩니다
(`gitlab.com/libcamera/libcamera/-/tags?format=atom`). 이걸 감시하는 소스가 없어서 W29에 upstream
v0.7.2를 놓쳤습니다. 그래서 `libcamera-upstream-releases`를
[news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)에 추가했습니다 (#798).

**주의:** 이 소스는 followed-resolver가 아닙니다. 일반 `parseRss` 경로로 수집합니다.

### patchwork libcamera patch

`patchwork.libcamera.org` REST API의 patch 목록 JSON을 파싱합니다. patch마다 실제 date가 있으므로
dated 후보를 만들고, `project_mailing_list_source` cross-check 경로로 흘려보냅니다.

여기엔 일부러 **하지 않는** 일이 있습니다.

- summary에 카메라 키워드를 넣지 않습니다.
- relevance bucket 힌트도 주지 않습니다.

그래서 `technicalDepth`가 patch 제목만으로 결정됩니다. 결과적으로 실질 카메라 패치만 main으로
승급하고, dev churn(개발 과정에서 오가는 잡다한 변경)은 watch에 남습니다 (#755).

또 하나. REST patch의 series id를 `seriesId`로 실어 보냅니다. 그러면 같은 patch 시리즈의 조각들을
[[shared-common]] `article-groups.js`의 시리즈 dedup이 하나의 대표 기사로 묶습니다 (#795·#796).
patchwork 후보는 URL이나 message-id로 시리즈를 묶을 수 없어서, REST series id가 유일한 신호입니다.

단 `seriesId`는 `normalizeCandidate`의 field whitelist를 통과해야 `candidates.json`에 남습니다.
남아야 선정 단계의 dedup이 읽을 수 있습니다. 그래서 whitelist에 추가했습니다 (#797).

## 폴백 억제 계약

followed-resolver가 등록된 소스에서 큐레이션 추출이 비었다면, 그건 실패가 아니라 **"이번 window에
신호 없음"**이라는 뜻입니다. 그러므로 `shouldSuppressGenericFallback`가 제너릭
`parseRss`/`parseHtmlPage` 폴백을 막습니다
([collect-news-candidates.js:1382](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js#L1382)).

이 계약은 인덱스 나비링크(pipermail 아카이브 목록, bulletin 목차 같은 것)를 후보로 만들던 origin을
제거합니다.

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
*마지막 갱신: 2026-07-29*
