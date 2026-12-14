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
- **Camera ITS 릴리스 노트 증거** —
  [camera-its-release-note-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/camera-its-release-note-evidence.js)가
  릴리스 노트 페이지에서 내용을 뽑고, 직전 관측과 섹션 단위로 비교해 **이번에 바뀐 부분만** 증거로
  만듭니다. 모니터는 "언제 바뀌었나"는 알지만 후보에 자리표시자만 넣고, 수집 파서는 내용은 읽어도
  변화 여부를 모릅니다. 그래서 판정은 모니터에 두고 이 모듈은 내용 추출과 비교만 맡습니다.
  순환 의존을 피하려고 모니터·파서 어느 쪽에도 의존하지 않습니다.
- **source 품질 분류** — `source-quality-classifier.js`가 source 품질을 분류합니다.
- **parser** — source 유형마다 파서가 다릅니다. `source-item-parsers.js`·
  `news-source-section-resolver.js`·`versioned-release-row.js`·
  [libcamera-release-announcements.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/libcamera-release-announcements.js) 등이 있습니다.
- **보안 게시판** — 게시판 세 곳을 봅니다.
  [security-bulletin-cve.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-cve.js)는 Android Security
  Bulletin 월별 페이지를, [mediatek-security-bulletin.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/mediatek-security-bulletin.js)는
  MediaTek 제품 보안 게시판 월별 페이지를 따라가 카메라/이미징 CVE를 CVE별 후보로 만듭니다.
  표 구조는 서로 다릅니다. Android는 CVE 한 건이 한 행인 컬럼 표이고, MediaTek은 CVE 하나당 표 하나에
  각 행이 라벨/값 쌍입니다. 그래서 표 파서만 따로 두고,
  **"무엇을 카메라로 볼 것인가"와 "어느 심각도부터 실을 것인가"는**
  [security-bulletin-shared.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-shared.js) **한 곳에서만
  정합니다.** 세 모듈에 각자 두면 한쪽만 고쳐도 나머지 수집 결과가 말없이 달라지기 때문입니다.
  단 어휘를 공유해도 패턴에 넣는 필드는 리졸버마다 다릅니다. Android는 section·component·type·
  References href를, MediaTek은 subcomponent·CWE·description을 넣습니다. 그래서 토큰을 하나 추가해도
  한쪽에서만 발동할 수 있습니다.

  세 번째가 Qualcomm입니다.
  [qualcomm-security-bulletin.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/qualcomm-security-bulletin.js)는 앞의 둘과 달리
  **인덱스 HTML을 아예 파싱하지 않습니다.** 등록된 인덱스 URL이 자바스크립트로 그려지는 껍데기라
  서버가 주는 HTML에는 링크가 한 개도 없습니다. 그래서 이 사이트의 공개 검색 API를 직접 두드립니다.
  경로는 세 홉입니다.

  1. **검색 POST** — 수집 창이 걸친 연도별로 그 해 게시판 목록을 받습니다. 제목·발행일·URL과
     문서 id(`dcn`)가 나옵니다. 한 번에 받는 행 수는 50입니다(`SEARCH_ROWS`).
  2. **본문 GET** — 본문은 `dcn`으로 만든 주소에만 있고, `Referer`가 없으면 404입니다. 그래서 같은
     사이트의 게시판 인덱스를 참조자로 보냅니다. 한 실행에서 본문을 여는 게시판은 최신 3건까지입니다
     (`MAX_BULLETIN_BODIES`). 창 안 게시판이 그보다 많으면 오래된 쪽이 빠지고, 무엇이 빠졌는지 이름까지
     경고로 남깁니다.
  3. **표 파싱** — 본문의 5열 표(Public ID / Security Rating / CVSS Rating / Technology Area /
     Date Reported)에서 Technology Area가 카메라 계열인 행만 골라 CVE별 후보로 만듭니다.

  날짜의 정본은 본문이 스스로 적은 "Published"입니다. 검색 목록의 `publishedOn`은 재발행
  타임스탬프라 창 사전 필터로만 쓰고, 본문에 발행일이 없으면 날짜를 추정하지 않고 그 게시판을
  버립니다.

## 인덱스 페이지만 있는 소스 따라가기 (followed-source 리졸버)

어떤 공식 소스는 목록 페이지밖에 없습니다. 월별 링크나 아카이브 링크만 나열되어 있고, 정작 내용은
그 링크를 눌러야 나옵니다. 이런 소스를 목록째 후보로 만들면 알맹이 없는 항목만 쌓입니다.

[followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js)가 이 문제를
맡습니다. `source.id` 기준 레지스트리 테이블로 소스마다 맞는 리졸버를 디스패치한 뒤, 링크를 따라가
날짜가 있는(dated) 후보를 만듭니다. 새 리졸버를 붙일 때는 테이블에 항목만 추가하면 됩니다(OCP).

전체 목록은 `followedSourceResolverIds()`로 확인합니다. 아래는 처리 방식별 진입점입니다.

- [compatibility-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/compatibility-releases.js) (`aosp-camera-compatibility`)
- [android-developer-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/android-developer-articles.js) (`android-developers-blog`)

- `android-security-bulletin`
- [mediatek-security-bulletin.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/mediatek-security-bulletin.js)
- `qualcomm-security-bulletins`
- [aosp-site-update-dates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/aosp-site-update-dates.js) (`aosp-site-updates`)
- `libcamera-release-announcements`
- [raspberrypi-libcamera-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/raspberrypi-libcamera-releases.js)
- [patchwork-libcamera-patches.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/patchwork-libcamera-patches.js)
- [aosp-release-camera-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/aosp-release-camera-changes.js)
- `aosp-gerrit-camera-changes`
- `androidx-gerrit-camera-changes`, `androidx-gerrit-heifwriter-changes`
- `chromeos-gerrit-camera-changes`
- `claude-blog`
- `anthropic-news`
- [ai-coding-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/ai-coding-releases.js) (`codex-releases`, `claude-code-changelog`, `android-ndk-releases`)

AOSP·AndroidX·ChromeOS의 Gerrit 출처는 [gerrit-camera-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/gerrit-camera-changes.js)를 공유합니다.
사용하는 저장소와 경로는 각 출처의 질의가 정합니다.

Codex, Claude Code, Android NDK는 [ai-coding-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/ai-coding-releases.js)를 공유합니다.
NDK는 `r30` 같은 태그를 허용하고 나머지 두 제품은 세 자리 버전 형식을 확인합니다.
GitHub Releases API를 3건씩 최대 8페이지까지 정해진 예산 안에서 읽고, 정식 릴리스만 날짜 있는
후보로 만듭니다 — draft·prerelease, `published_at`이 없는 태그, 변경 항목(bullet)이 없는 릴리스
본문은 후보가 되지 않습니다. 예산 상한에 닿으면 "소식 없음"과 구분되는 진단
(`release_scan_page_cap`)을 남깁니다.

`claude-blog`와 `anthropic-news`는 둘 다
[dated-article-index-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-index-resolver.js)를 쓰고
`pathPrefix`·`origin`만 다릅니다. 아래 "목록에 날짜가 함께 있는 기사 소스" 절에서 설명합니다.
어떤 출처가 제한된 용량 안에서 본문을 읽는지 보려면 `sourceIdsRequiringFetchClient()`를 확인합니다.
등록부의 `requiresFetchClient: true`가 [수집기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)에
해당 클라이언트를 준비하도록 지시합니다.

### 호환성 테스트와 버전별 변경의 근거

호환성 테스트는 다운로드 목록에서 찾은 버전으로 CTS와 VTS 태그를 조회합니다.
주석이 붙은 태그의 날짜가 수집 기간에 들고 해당 버전의 `Android.bp`에서 카메라 모듈이 확인돼야 후보가 됩니다.
이 정보만으로 테스트 합격 기준이 달라졌다고 추정하면 안 됩니다.

[출처별 파서](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-item-parsers.js)는 Samsung 월별 공지의 발행일과
각 항목의 적용 버전·수정 설명을 함께 확인합니다. GKI는 해당 브랜치의 정식 빌드 표에서
날짜와 최초 태그(`_r1`)가 맞는 행을 읽습니다.
[수집기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)의 `dated_build_reference`는 참고용 표시입니다.
`finalSelectionEligibility`가 `short`여도 이 행의 `main_eligible`은 거짓입니다.

### Raspberry Pi libcamera 릴리스

Raspberry Pi 다운스트림 libcamera의 `releases.atom`을 파싱해 릴리스 태그 후보를 만듭니다.
`pios/`·`upstream/` packaging 태그는 제외합니다.

이 소스가 필요한 이유는 대조해 보면 드러납니다. upstream libcamera-devel 메일링에는 릴리스 공지가
아예 없어서 구조적으로 0건입니다. 즉 메일링만 봐서는 릴리스를 알 수 없습니다.

본문 없이 태그만 올린 릴리스에는 수집기가 `Released <태그> (Raspberry Pi downstream libcamera).`
라는 문장을 대신 넣습니다. 이 문장은 출처가 말한 사실이 아니라 수집기가 지어낸 자기 참조입니다.
그래서 수집기가 `collector_template_sentence` 필드로 그 문장을 표식하고, 수집 CLI가 동작 변경
근거를 고를 때 그 문장을 건너뜁니다. 본문이 없는 릴리스는 이제 근거 미달로 main 자격을 얻지
못합니다.

표식을 필드 이름이 아니라 문장 자체로 둔 이유가 있습니다. 본문이 없으면 같은 문장이 동작 변경
칸과 요약 칸 두 경로로 흘러와서, 칸 하나를 건너뛰는 방식으로는 다른 칸이 그대로 통과합니다.
비교는 앞부분이 같은지로 합니다 — 하류가 요약을 500자에서 자르고 문장 단위로 쪼개는데, 둘 다
앞 조각을 남기기 때문에 자르는 길이를 몰라도 됩니다.

표식은 후보 JSON에도 남습니다. 남지 않으면 산출물만 보고는 왜 근거가 없다고 판정됐는지 알 수
없습니다.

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

시리즈 이름과 리비전도 함께 싣습니다(`seriesName`·`seriesVersion`, 스네이크 표기 `series_name`·
`series_version`). 같은 목록 응답의 `series[0]`이 id 옆에 들고 오는 값입니다. 이 값을 싣는 이유는
실패한 적이 있기 때문입니다. 조각 하나의 제목만 보면 시리즈 전체가 그 조각이 하는 일인 줄 알게
되는데, 그 오인이 실제 발행본에 나갔습니다. 그래서 capsule이 이 두 값을 `series_context`로 LLM에게
함께 넘겨 조각과 시리즈를 구분하게 합니다 (#1109·#1113). 어느 단계가 이 규칙을 받는지는
[[generator-reporter]]를 보세요.

단 `seriesId`는 `normalizeCandidate`의 field whitelist를 통과해야 `candidates.json`에 남습니다.
남아야 선정 단계의 dedup이 읽을 수 있습니다. 그래서 whitelist에 추가했습니다 (#797).

**목록 한 응답은 수집 창을 못 덮습니다.** 이 소스가 실제로 보는 기간은 파이프라인의 lookback(기본
35일)이 아니라 "응답 한 페이지가 덮는 시간"이고, 그 폭은 제출량에 반비례합니다. 조용한 주에는 한
페이지가 며칠을 덮어 문제가 안 보이고, 바쁜 주에만 신호를 잃습니다. 그래서 lookback 경계에 닿을
때까지 page를 따라갑니다 (#970).

페이지 순회에는 상한이 있습니다(`MAX_PATCH_PAGES`). 상한까지 읽었는데 마지막 페이지가 아직 창
안이면 이번 창을 다 읽지 못한 것입니다. 그 상태는 산출물에서 "이번 주 신호 적음"과 똑같이 보이므로
[[reason-codes-and-failure-modes]]가 말하는 조용한 실패에 해당합니다. 그래서 창을 짧게 끊는 모든
종료 경로가 `collection_window_truncated` 진단을 냅니다 (#1059). 이 진단은 커밋되는 후보 산출물의
`dated_article_collection.events[]`에 남습니다.

### Gerrit 제안·리뷰 단계의 카메라 변경

릴리스 드롭이 "공개된 확정 변경"을 몇 달에 한 번 보여 준다면, Gerrit은 그보다 앞선 제안·리뷰 단계를
날짜와 상태가 붙은 채로 보여 줍니다. 둘은 대체가 아니라 제안 → 반영 관계라 함께 봅니다 (#1033).

[gerrit-camera-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/gerrit-camera-changes.js)가
`android-review.googlesource.com`과 `chromium-review.googlesource.com`의 `/changes/?q=...` REST
응답을 읽습니다. 지켜야 하는 계약이 셋입니다.

- **날짜는 상태가 정합니다.** MERGED는 `submitted`, NEW는 `created`를 쓰고 `updated`는 절대 쓰지
  않습니다. `updated`는 댓글 한 줄에도 갱신돼서, 그걸 기사 날짜로 쓰면 오래된 변경이 매주 "이번 주
  소식"으로 되살아납니다.
- **변경 페이지 본문은 받아올 수 없습니다.** Gerrit UI는 브라우저에서 그려지는 방식이라 change URL을
  그대로 받으면 안내 문구 97자만 옵니다. 그래서 후보 요약은 REST 응답에서 읽은 사실만으로 스스로
  완결돼야 합니다.
- **camera 경로를 건드렸다는 사실만으로는 카메라 뉴스가 아닙니다.** 트리 전역 리팩터링이 camera
  아래 파일 몇 개를 스쳐 가는 경우가 있어서, 실질 변경 파일의 절반 이상이 카메라 경로일 때만 후보로
  삼습니다. `platform/frameworks/support`에서는 `heifwriter/`도 카메라 출력 경로로 인정합니다.

`Code-Review`에 긍정 표가 없는 NEW 변경은 후보 수준에서 `mainArticlePolicy`를 `watchlist_only`로
내립니다. 자동 검증 label(`Verified`, `Presubmit-Verified`)에만 긍정 표가 붙은 변경도 여기에
들어갑니다. 검증을 통과했다는 것은 사람이 코드를 봤다는 뜻이 아니기 때문입니다. 부정 표는
반대로 세 label을 함께 봅니다 — 리뷰어가 +1을 줬어도 검증이 깨진 제안은 올리지 않습니다.
2026-09-02에 확인한 AOSP 표본은 대부분 감시 목록에 해당했습니다.

목록의 첫 페이지가 수집 기간을 덮지 못하면 최대 5페이지까지 읽습니다.
상세 조회는 보통 최신 12건까지, `androidx-gerrit-camera-changes`는 100건까지입니다.
목록이나 상세가 잘리면 `collection_window_truncated`를 기록합니다 (#1059).
상세 조회 수와 [[collector]]의 후보 전달 상한은 서로 다릅니다.

Google이 운영하는 JSON API(Gerrit·Gitiles)는 응답 앞에 방어용 접두사 한 줄을 붙여 보냅니다.
`JSON.parse` 전에 떼야 하는데, 이 규칙을 수집기마다 따로 적으면 한쪽만 고친 순간 다른 수집기가 조용히
파싱에 실패합니다. 그래서 [google-json.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/google-json.js) 한 곳만 씁니다.

### AOSP 릴리스 드롭의 카메라 변경

공개 AOSP는 이제 개발 과정을 실시간으로 보여주지 않습니다. 2025년 3월 이후 main 브랜치로 개발이
흘러들지 않고, 몇 달에 한 번 릴리스 태그(`android-N.M.P_rK`)로 통째로 공개됩니다. 그래서 **확정된**
Camera HAL 변경은 드롭에 들어온 카메라 변경을 릴리스 단위로 읽어야 잡힙니다.

제안·리뷰 단계는 위 Gerrit 절이 따로 봅니다. 그쪽 층에는 신호가 있고, 여기서 안 잡히는 것은 공개
Gerrit에 반영 완료된 camera 변경이 없기 때문입니다 (#1033).

[aosp-release-camera-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/aosp-release-camera-changes.js)가 이 일을
합니다. build-numbers 표에서 릴리스 태그와 보안 패치 레벨을 뽑고, 보안 패치 레벨이 가장 늦은 릴리스와
그 직전 태그를 고릅니다. 두 태그 사이 델타에서 경로에 `camera`가 들어간 커밋만 모아, 저장소마다 후보
1건을 만듭니다. 보는 저장소는 셋입니다.

- `platform/hardware/interfaces` — Camera HAL 인터페이스(AIDL)
- `platform/frameworks/av` — camera framework / cameraserver
- `platform/hardware/google/camera` — Google Camera HAL

**날짜는 커밋 시각을 쓰지 않습니다.** 같은 릴리스라도 저장소별 태그 커밋 시각이 흩어져 있어서
(`android-17.0.0_r1` 기준 frameworks/av는 5월 14일, hardware/google/camera는 3월 28일) 어느 쪽도
"언제 공개됐는지"가 아닙니다. 대신 표에 AOSP가 직접 적어 둔 보안 패치 레벨을 씁니다. 저장소와 무관하게
하나이고, 출처가 스스로 라벨한 값입니다. 표에 ISO 날짜가 없는 행은 날짜를 추정하지 않고 건너뜁니다
(빌드 ID의 여섯 자리를 날짜로 디코딩하면 773행 중 400행에서 보안 패치 레벨과 어긋납니다).

릴리스 델타는 수천 커밋일 수 있어 전량 조회가 비쌉니다. 최신 쪽부터 정해진 분량만 읽고, 다 읽지 못했으면
건수를 **하한**으로 낮춰 말합니다. 집계를 전체 건수인 척하지 않습니다. 수집 창은 파이프라인이 준
`now`와 `lookbackDays`에서 파생하고, 창 밖이면 조회 자체를 하지 않습니다 (#836).

### AOSP Site Updates 표의 월 정밀도 날짜 올리기

[aosp-site-update-dates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/aosp-site-update-dates.js)의
`resolveAospSiteUpdateItems`가 "2026년 7월"까지만 아는 후보의 날짜를 일 단위로 올립니다.

사이트 업데이트 표는 월별 묶음 제목에만 날짜를 답니다. 그래서 표 파서가 만든 후보는
`datePrecision: 'month'`가 되고, 선정은 월 정밀도를 참고 레인까지만 구제하고 catch-up
승격에서 뺍니다. 모르는 날짜를 기사 날짜로 발행하지 않겠다는 규칙입니다.

그런데 날짜를 모르는 것이 아닙니다. 표가 가리키는 페이지에는 일 단위 날짜가 적혀 있습니다.
후보를 만드는 쪽(표 파서)은 그 페이지를 열지 않고, 페이지를 읽는 쪽(source-monitor)은
`seed_urls`에 있는 페이지만 봅니다. 이 리졸버가 그 사이를 잇습니다.

올리는 조건이 둘 있습니다.

- **일 단위로 읽힌 날짜여야 합니다.** `explicitDayDate`로 좁힙니다. 기본 해석기는
  "July 2026"을 2026-07-01로 만들어 주는데, 그 값을 받으면 아무도 모르는 "1일"을
  발행일로 박게 됩니다.
- **그 날짜가 행이 실린 달 안이어야 합니다**(`describesSameMonth`). 페이지의
  "Last updated"는 그 페이지를 아무 이유로든 마지막으로 손댄 날이지, 그 행이 말하는
  변경이 일어난 날이 아닙니다. 실측으로 183일까지 벌어집니다. 이 검사가 없으면 몇 달 지난
  행이 이번 주 날짜를 얻어 수집 창 안으로 들어옵니다.

조건을 못 맞추면 항목을 그대로 둡니다. 월 정밀도인 채 참고 레인에 머무는 것이 못 읽은
날짜를 지어내는 것보다 낫습니다. 조회는 한 번에 최대 12건이고, 대상 페이지를 가져오지
못해도 표 파서가 만든 후보는 그대로 나갑니다.

URL에 `hl=en`을 붙여 가져옵니다. bounded fetch client는 `Accept-Language`를 보내지 않아서,
붙이지 않으면 Google 문서 사이트가 기계 번역본을 줍니다. 번역본은 원문보다 두 달까지
뒤처지고 "Last updated" 표기도 번역돼 날짜를 못 읽습니다.

배경과 대안 비교는 선정 보조 저장소(`camera-hal-sw-newsletter-retrieval`)의
`docs/aosp-site-updates-date-precision.md`에 있습니다.

## 목록에 날짜가 함께 있는 기사 소스 (dated-article 리졸버)

Claude Blog(`/blog`)와 Anthropic News(`/news`)는 목록 페이지에 기사 링크와 발행일이 함께 있습니다.
그래서 목록에서 (링크, 날짜) 쌍을 읽고, 그 링크를 따라가 개별 기사 페이지에서 날짜를 한 번 더
확인한 뒤에만 후보를 만듭니다. 목록 URL 자체는 후보가 되지 않습니다 (#943).

일은 네 파일로 나뉩니다.

### 목록 카드 읽기

[dated-article-card-parsing.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-card-parsing.js)가 목록
HTML에서 (기사 slug, 발행일) 쌍을 뽑습니다.

링크에서 가까운 날짜를 집으면 옆 카드 날짜를 훔쳐 옵니다. 실측으로 Claude Blog는 날짜가 링크 앞에,
Anthropic News는 뒤에 오기도 해서 거리 부호까지 뒤집힙니다. 그래서 거리 대신 **카드 블록**을
경계로 씁니다. 여는 태그부터 짝이 맞는 닫는 태그까지 깊이를 세어 자르고, 그 안에서만 slug와 날짜를
찾습니다.

카드 하나가 지켜야 할 것이 넷이고, 하나라도 깨지면 그 카드를 버립니다.

1. 블록 경계가 닫힌다.
2. 블록 안 기사 slug가 정확히 하나다.
3. 블록 안 날짜가 정확히 하나이고 달력에 있는 날이다.
4. 같은 slug의 사본들이 같은 날짜를 말한다.

`datedArticleCardCollectionFailure`는 한 건도 못 뽑은 경우를 따로 봅니다. **0건은 "이번 주 신규
없음"이 아니라 수집 실패입니다.** 사이트가 링크 표기를 바꾸면 미해결 slug 목록이 텅 빈 채 깨끗해
보이므로, 남은 slug가 아니라 뽑아낸 카드 수 자체를 판정 근거로 씁니다.

### 개별 기사 페이지 읽기

[dated-article-page-parsing.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-page-parsing.js)가 기사
페이지에서 정본(canonical) URL과 발행일을 읽습니다. 날짜 신호는 둘입니다. 제목(h1) 다음부터 첫
소제목 직전까지 구간의 가시 날짜, 그리고 JSON-LD의 `datePublished`입니다.

- 두 신호를 서로 메우지 않습니다. 어느 쪽이 없었는지가 그대로 보여야 소스가 조용히 바뀐 것을
  나중에 알아챕니다.
- 두 값이 다르면 날짜를 비웁니다(`date_conflict`).
- `dateModified`는 쓰지 않습니다. 재발행일이 발행일로 둔갑합니다.

Claude Blog에는 JSON-LD가 있고 Anthropic News에는 없습니다. 한쪽 신호만 믿는 구현은 나머지 한
소스에서 구조적으로 0건이 됩니다.

### 바이트 예산을 지키는 fetch

[bounded-fetch-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/bounded-fetch-client.js)는 상한까지만 읽고
스트림을 끊습니다.

- 기사 하나 750KB, 목록 페이지 1536KB, 한 소스 실행 전체 6MB.
- 상한에 걸리면 본문을 빈 문자열로 만듭니다. 잘린 본문을 파싱하지 못하게 구조로 막습니다.
- 재시도는 429·5xx에만 1회입니다. 네트워크 오류와 timeout은 재시도하지 않습니다.
- 실패한 시도가 이미 받은 바이트도 예산에서 뺍니다. 이 값을 잃으면 실패가 잦은 호스트에서 소스
  누적 상한이 사실상 무제한이 됩니다.

세는 바이트는 압축을 푼 뒤 크기입니다(실측: 회선 108,489바이트가 해제 후 557,949바이트).
상한은 파싱 대상 크기의 상한이지 회선 바이트의 상한이 아닙니다.

### 흐름 조립과 판정 순서

[dated-article-index-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-index-resolver.js)가 위
셋을 이어 붙입니다. 목록 → 카드 → 창 분류 → 우선순위 → 기사 fetch → 페이지 파싱 → 후보 순입니다.
두 소스의 차이는 `pathPrefix`와 `origin` 설정으로만 받습니다.

- 최근 7일 카드를 먼저 큐에 넣고, 그다음 8일~lookback 구간을 넣습니다.
- 같은 구간 안에서는 slug의 workflow 신호(build·test·CI·log·agent 같은 어휘) 점수로 순서를
  가릅니다. 실행당 8건만 가져오는데 라이브 목록은 창 안이 21건이라, 문서 순서만 쓰면 컷 바로 밖에
  있는 글이 매주 조용히 사라집니다.
- 상한 때문에 못 가져온 건수는 사건이 아니라 소스별 카운터로 남깁니다. 상한 도달은 정상입니다.

**판정 순서를 바꾸면 안 됩니다.** 예산 초과를 먼저 보고, 그다음 fetch 실패, 그다음 canonical
일치, 마지막이 날짜입니다. 상한에 걸린 2xx는 `ok`가 false라서, 순서를 뒤집으면 예산 초과가 fetch
실패로 둔갑합니다.

날짜는 이렇게 정합니다.

1. 페이지 자기 안에서 날짜가 갈렸으면 그 카드를 버립니다. 페이지가 스스로 못 믿겠다고 말한 것을
   목록 날짜로 메우면, 자기모순인 페이지가 신뢰도 높은 후보로 세탁됩니다.
2. 페이지가 날짜를 주면 그 값을 씁니다. 단 목록 날짜와 다르면 버립니다.
3. 페이지가 날짜를 못 줄 때만 목록 날짜로 메웁니다(`release_row_date`). canonical이 이미 일치한
   경우에 한합니다.

**fetch가 실패한 기사는 목록 날짜로 대신 만들지 않습니다.** 목록 날짜만으로는 후보를 묶을 근거가
없습니다.

**본문에서 게시 정보 목록을 뺍니다.** Claude Blog 기사는 제목 바로 뒤에 게시 정보 목록을 둡니다
(`<ul class="hero_blog_post_details_list">`: 카테고리, 날짜, 읽기 시간, Copy link와 자기 URL, 작성자).
`extractArticleBody`는 본문을 평문으로 바꾸기 전에 이 목록만 지웁니다. 지우지 않으면 세 가지가 어긋납니다.

- 목록이 summary의 앞부분을 차지합니다.
- 카테고리 라벨(예: "Claude Code")이 `api_or_component`로 잡힙니다.
- 자기 URL의 점이 문장 끝으로 읽혀 분류 근접 패턴이 끊깁니다([[shared-domain]]).

날짜는 이 목록이 아니라 원본 HTML에서 따로 읽으므로(`resolveDatedArticlePage`) 영향이 없습니다 (PR #1237).

진단 어휘는 닫혀 있습니다. 지금 열한 가지이고, 정본은 이 파일입니다. 수집 CLI가 같은 목록을 따로
들고 있으면 새 kind가 생겼을 때 사건은 나는데 요약 집계는 조용히 0으로 남습니다. 어휘에 없는
이름은 요약에서 `unknown`으로 접히므로, 여기 적지 않으면 사건이 났다는 것만 알고 무슨 사건인지는
모르게 됩니다.

**닫힌 어휘는 kind를 내는 모든 위치가 공유하는 계약입니다.** 그래서 이 리졸버가 내지 않는 kind도
정본은 여기입니다. 내는 쪽은 넷으로 나뉩니다.

- 이 리졸버가 내는 다섯 — `skipped_article_budget`·`article_fetch_failed`·`fail_closed`·
  `recent_window_budget_exhausted`·`index_collection_failed`.
- 수집 CLI가 내는 둘 — 인덱스를 받다 예산에 걸린 `skipped_index_budget`, 그리고 인덱스는 정상으로
  받았는데 리졸버가 0건을 낸 `followed_resolver_yielded_nothing` (#1086).
- 목록을 페이지로 따라가는 수집기(patchwork·Gerrit)가 내는 `collection_window_truncated` (#1059).
- AOSP Site Updates 날짜 리졸버가 내는 셋 — `aosp_site_update_date_lookup_failed`·
  `aosp_site_update_date_lookup_skipped`·`aosp_site_update_date_outside_row_month` (#1085).
  이 리졸버도 같은 bounded client를 쓰기 때문에 사건이 같은 배열에 모이고 같은 요약이 셉니다.

## 지난주에 미뤄둔 후보 이어받기 (carry-forward)

[carry-forward.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/carry-forward.js)는 직전 주 정기 실행이 남긴
`not_yet_eligible` 후보를 이번 수집 풀에 합류시킵니다. 대상 주 경계 밖이라 지난 호에는 쓸 수 없던
후보입니다. 대상 주를 정하는 계산은 [[shared-common]]의 coverage-week.js에 있습니다.

- 원천은 `articles/content/collected-news/*/merged-candidates.json` 중 직전 주 키를 갖고
  `run_mode`가 `scheduled`인 파일 하나입니다. 여럿이면 기준일이 가장 늦은 것을 고릅니다.
- 상한을 넘겼을 때만 남는 진단용 `.tmp` 파일은 절대 읽지 않습니다.
- 읽어온 후보는 원시 상태 그대로입니다. 수집 CLI가 이번 실행 후보 **뒤에** 붙인 다음, 기존 필터
  체인(dedupe → 대상 주 분리 → 창 확인 → 관련성 → 순위 → 상한)을 다시 통과시킵니다. dedupe가
  배열 앞쪽을 이기게 되어 있어서 같은 기사면 언제나 이번 주 수집분이 남습니다.

판정 결과는 다섯 가지로 기록합니다.

- `loaded` — 정상입니다. 빈 목록도 loaded입니다("넘길 후보가 없었다"도 정상 결과입니다).
- `not_applicable` — 직전 주 후보 파일도 실행 흔적도 없습니다.
- `missing_expected` — 실행 흔적(newsroom `generation-status.json`)은 있는데 후보 파일이 없습니다.
- `invalid` — 스키마가 깨졌거나, 매치를 못 찾았는데 파싱 실패한 파일이 있었습니다. 실패 경로를
  진단에 남깁니다.
- `overflow` — 이번 실행이 다음에 넘길 목록 자체가 상한에 걸려 잘렸습니다. 로드가 정상이었어도 이
  값이 이깁니다.

파싱 실패를 `invalid`로 올리는 이유가 있습니다. 조용히 `not_applicable`로 흘려보내면, 실행 흔적조차
없는 주에서는 실제 원천이 손상된 경우가 영영 묻힙니다.

## 수집 후보 1차 선별 (candidate triage)

[candidate-triage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/candidate-triage.js)는 최종 후보의 수와 출처별 상한을 함께 지킵니다. 체인 안의 위치와 폴백 규칙은
[[collector]]에 있습니다.

- 판단 풀은 `MAX_TRIAGE_POOL`(400)건까지입니다. 프롬프트에는 후보마다 제목·출처·날짜와 요약 앞
  280자 외에도 날짜 근거, URL, 분류와 동작 변경, 개발 도구 사용 근거 등을 넣습니다.
- 응답에서 풀에 없는 id는 버립니다.
- 모드는 `llm`·`all_fit`·`keyword_fallback` 셋입니다(`TRIAGE_MODES`).

## 폴백 억제 계약

followed-resolver가 등록된 소스에서 큐레이션 추출이 비었다면, 그건 실패가 아니라 **"이번 window에
신호 없음"**이라는 뜻입니다. 그러므로 `shouldSuppressGenericFallback`가 제너릭
`parseRss`/`parseHtmlPage` 폴백을 막습니다
([followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js)).

막는 조건은 셋입니다.

- followed-resolver가 등록된 소스입니다. 인덱스에 후보가 없으니 추출이 빈 것은 실패가 아닙니다.
- 등록부가 참고 자료로 표기한 소스입니다(`sourceRole`이 `official_documentation_reference`이거나
  `mainArticlePolicy`가 `reference_only`).
- 등록부에 `suppressGenericCandidateFallback: true` 표식이 붙은 소스입니다. 참고 자료는 아니지만
  지금 이 인덱스 페이지에서 쓸 만한 후보를 못 뽑는다고 실측으로 확인된 소스입니다. 역할 표기를
  바꾸면 릴리스 소스를 참고 자료라 부르게 되므로 표기는 두고 폴백만 끕니다. 근거와 재개 조건은
  그 등록부 항목의 `sourceQualityNotes`에 적습니다.

이 계약은 인덱스 나비링크(pipermail 아카이브 목록, bulletin 목차 같은 것)를 후보로 만들던 origin을
제거합니다.

**단 "0건은 정상"이 모든 소스에 참은 아닙니다.** 레지스트리에 `expectsItemsEveryRun: true` 표식이
붙은 소스가 예외이고, 지금은 `aosp-site-updates` 하나입니다. 그 인덱스는 사이트 업데이트 누적
기록이라 카메라 행이 늘 남아 있습니다(실측 5건). 그래서 이 소스의 0건은 조용한 주가 아니라 표
마크업이 바뀌었다는 뜻이고, 수집 CLI가 그때 `followed_resolver_yielded_nothing` 사건을 냅니다
(#1086). 폴백은 그래도 켜지 않습니다 — 참고 인덱스에 폴백을 걸면 날짜 없는 후보가 매주 한 건씩
생겨 파서 고장 신호를 상시로 켜 놓기 때문입니다. 폴백 대신 사건만 남깁니다.

창으로 거르는 리졸버들은 이 표식을 달지 않습니다. 월간 게시판이나 릴리스 감시는 아무 일도 없던
주에 0건이 정상이라, 거기에 사건을 붙이면 매주 울려 진짜 신호를 묻습니다.

## 구성 파일

- [ai-coding-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/ai-coding-releases.js)
- [aosp-release-camera-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/aosp-release-camera-changes.js)
- [aosp-site-update-dates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/aosp-site-update-dates.js)
- [bounded-fetch-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/bounded-fetch-client.js)
- [camera-its-release-note-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/camera-its-release-note-evidence.js)
- [candidate-triage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/candidate-triage.js)
- [carry-forward.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/carry-forward.js)
- [collection-intent.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/collection-intent.js)
- [dated-article-card-parsing.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-card-parsing.js)
- [dated-article-index-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-index-resolver.js)
- [dated-article-page-parsing.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/dated-article-page-parsing.js)
- [devsite-feature-page-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/devsite-feature-page-evidence.js)
- [document-section-extractors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/document-section-extractors.js)
- [document-section-parsing.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/document-section-parsing.js)
- [followed-source-item-resolvers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/followed-source-item-resolvers.js)
- [gerrit-camera-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/gerrit-camera-changes.js)
- [google-json.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/google-json.js)
- [libcamera-release-announcements.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/libcamera-release-announcements.js)
- [linked-release-note-evidence.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/linked-release-note-evidence.js)
- [mediatek-security-bulletin.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/mediatek-security-bulletin.js)
- [news-source-section-resolver.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/news-source-section-resolver.js)
- [outgoing-links.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/outgoing-links.js)
- [patchwork-libcamera-patches.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/patchwork-libcamera-patches.js)
- [qualcomm-security-bulletin.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/qualcomm-security-bulletin.js)
- [raspberrypi-libcamera-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/raspberrypi-libcamera-releases.js)
- [roundup-child-topic-extractor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/roundup-child-topic-extractor.js)
- [security-bulletin-cve.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-cve.js)
- [security-bulletin-shared.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/security-bulletin-shared.js)
- [source-intelligence-utils.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-intelligence-utils.js)
- [source-item-parsers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-item-parsers.js)
- [source-monitor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-monitor.js)
- [source-quality-classifier.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/source-quality-classifier.js)
- [versioned-release-row.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/versioned-release-row.js)

- [android-developer-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/android-developer-articles.js) — Android Developers 블로그 기사는 RSS 소개문 대신 공식 상세 페이지의 머리글·본문만 근거로 읽습니다. 날짜·canonical 주소·본문 경계가 맞지 않거나 fetch가 실패하면 RSS 소개문으로 대체하지 않습니다(#1331).
- [androidx-quirk-gerrit-changes.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/androidx-quirk-gerrit-changes.js) — 장부용으로 AndroidX Gerrit에서 쿼크 변경 목록과 쿼크 파일 diff를 직접 읽습니다. 후보 풀은 주당 상한 때문에 쿼크 변경 대부분이 빠지므로 수집 단계를 거치지 않습니다.
- [compatibility-releases.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/compatibility-releases.js) — CTS·VTS의 태그와 카메라 모듈을 확인하고 같은 버전을 연결합니다.
- [reader-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/reader-review.js) — 검토 후보를 상한 안에서 보존하고 버전별 중복과 탈락 단계를 추적합니다.

---
**출처(repo 원본):** [src/shared/collect/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/collect/) · [src/shared/cli/collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)  
*마지막 갱신: 2026-12-15*
