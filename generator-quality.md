# src/generator/quality

## 무엇을 하는 곳인가

편집 초안과 후보, 사실 확인 결과를 대조해 발행 가능한지 판단합니다.
원문을 대조하는 과정에서는 LLM도 호출합니다. 그 결과를 모아 품질 상태를 정하는 함수는 같은 입력에 항상 같은 답을 냅니다.

진입점은 [newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js)의
`buildNewsletterQualityReport`입니다. 섹션별 deduction(감점)을 모아 리포트를 만듭니다.
리포트에는 `status`(`PASS` 또는 `NEEDS_FIX`)와 metrics가 담깁니다.

## 글의 품질은 코드가 매기지 않는다

이 layer에서 가장 중요한 점입니다. [[quality-gate-llm-handoff]]에 따라 **편집 품질과 깊이 점수는
더 이상 코드가 매기지 않습니다.**

기사별 판정은 `factCheck.article_quality[].publishable`에 기록합니다.
[기사별 원문 검토](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js)는 해당 기사의 공개 문단과 읽은 원문만 대조합니다.
조건과 동작, 확인 방법, 제품 반영 범위, 효과의 한계를 따로 봅니다.
확인 방법이 적용되고 충족됐다는 응답은 조건·관찰 대상·결과 해석을 뒷받침하는 공개 문단 ID를 제시해야 합니다.
답이 불완전하거나 이전 검토 근거가 사라지면 해당 판정을 실패로 바꿉니다.
원문 대조가 있는 기사는 기존 판정과 추가 판정이 모두 통과해야 합니다.

코드가 보는 것은 안전 조건뿐입니다. source gap, must_fix, blocking deduction, unpublishable 기사
이 네 가지만 boolean AND로 검사합니다.

`score`(100에서 deduction을 뺀 값)는 아직 남아 있습니다. 하지만 **게이트는 이 점수를 기준값과 비교하지
않습니다.** 참/거짓 판정입니다.

## 주장을 출처에 묶기

텍스트를 다루기 좋게 다듬는 기본 함수는 [quality-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-text.js)에
모여 있습니다(`text`, `sectionText`). binding, deduction, markdown 모듈이 이것을 함께 씁니다.

claim(주장)을 후보에 맞추고 섹션을 출처에 묶는 일은 두 파일이 나눠 맡습니다.

- [candidate-claim-matching.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/candidate-claim-matching.js) —
  URL key, candidate identity, binding index를 다룹니다.
- [quality-section-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-section-binding.js) —
  섹션을 source candidate에 묶는 발행 게이트입니다. 후보가 여럿이라 애매하면
  title, date, version, api의 유사도로 우열을 가립니다.

바인딩이 실패하거나, 모호하거나, 증거가 안 맞으면 hard blocker가 됩니다. 곧 발행이 막힙니다.

### 공유 URL 판정

한 URL을 여러 후보가 함께 쓰면 URL만으로는 어느 후보인지 알 수 없습니다. 그래서 `isSharedWatchOrReleaseNoteUrl`이
"공유 URL"로 판정하면, 본문에 그 후보의 버전이나 날짜가 있어야 바인딩합니다. 없으면 `evidence_mismatch`입니다.

공유 URL로 보는 경우는 둘입니다.

- 같은 URL에 **서로 다른 후보**가 둘 이상 있습니다. 후보는 (`source_id`, `title`, `published_date`) 조합으로 셉니다.
- 후보의 수집 모드가 release-note·watch·문서 페이지 성격입니다.

후보를 entry 수로 세던 때가 있었습니다. 같은 후보가 shortlist와 reporter 두 경로로 색인되므로, 선정 기사가 늘
공유 URL로 오판됐습니다. 본문에 버전·날짜가 없는 패치 기사는 근거를 모두 거부당해 강등됐습니다(#1263, 회귀 테스트
[quality-shared-url-binding.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/quality-shared-url-binding.test.js)).

`evidence_mismatch`가 나면 claim 검증은 빈 후보로 돕니다. 확실하지 않으면 막는 방향이라, 그 기사의 근거가 연쇄로
거부됩니다. 이 동작은 그대로 두었습니다.

## 낡은 주장 걷어내기

[stale-claims.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/stale-claims.js)의 `scrubStaleClaims`가 처리합니다.
근거가 사라졌는데 남아 있는 주장을 summary, briefing, action_items에서 제거합니다.
대상은 두 가지입니다. 드롭된 섹션의 claim, 그리고 출처가 뒷받침하지 않는 release claim입니다.
단 살아남은 final 섹션이 같은 claim을 다시 쓰고 있으면 낡은 고아로 보지 않습니다.

claim 이슈를 분류할 때는 [claim-source-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-source-binding.js)와
[claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)의 reason-code 매핑 테이블을 씁니다.

## 근거를 찾지 못한 ID를 어떻게 처리하나

claim과 출처를 묶는 일은 fail-closed가 원칙입니다. 확실하지 않으면 막습니다.

[주장별 근거 검사](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-source-binding.js)는 다음 조건을 함께 확인합니다.

- 해당 주장을 뒷받침하는 허용된 근거를 하나 이상 찾았습니다.
- 남은 차단 사유가 모두 `unknown_evidence_id`입니다.

두 조건을 충족하면 해석하지 못한 ID가 여러 개여도 모두 참고용으로만 기록합니다.
이를 통해 유효한 근거를 가진 기사가 불필요한 ID 때문에 통째로 빠지는 일을 막습니다(#651).

반대로 지원 evidence가 아예 없거나, 다른 차단 사유가 있으면 그대로 막습니다.
다른 차단 사유란 source mismatch, blocked evidence, 뒷받침 없는 fact, overclaim(과장된 주장)입니다.

### Gerrit 1차 변경의 병합 상태는 linked evidence 확정 주장이 아니다

`linked-evidence-overclaim`(8점 차단)은 "Gerrit … merged" 같은 문장을 확인하지 못한 링크 근거(버그 트래커
등)를 확정 사실처럼 쓴 것으로 봅니다. 다만 기사가 읽은 Gerrit 메타데이터(변경 번호·제출일 UTC·프로젝트·
브랜치·MERGED)로만 이루어진 구절은 1차 변경 자신의 상태이므로 지웁니다(`gerritMergedStatePattern`).

- 예전에는 고정 문구 5개만 인정해, `Gerrit Change`처럼 대소문자·조사만 달라도 기사가 차단됐습니다
  (2026-10-26 기사 3건, PR #1357). LLM 문구에 따라 매주 통과 여부가 갈리던 구조입니다.
- 같은 문장(앞뒤 모두)에 IssueTracker·GitHub·CVE·linked evidence 주어가 있으면 지우지 않습니다. 문장
  경계는 공백·끝이 뒤따르는 `.!?`와 줄바꿈입니다(v1.2·URL 마침표는 경계가 아님).
- 필드 경계: 뒤 필드는 별개의 진술, 문장부호 없이 끝난 앞 필드(제목·라벨)는 같은 문장으로 봅니다.

## 서사형 본문 위반을 감점으로 바꾸기

Story Contract v2 기사 본문(`body_markdown`)이 lint에 걸려도, 텍스트 수정으로 고칠 수 있는 위반은
발행을 곧바로 막지 않고 **감점**이 됩니다. repair가 그 감점을 보고 본문을 고칩니다. 고치지 못하면 그
기사만 강등됩니다. lint 자체는 [[generator-reporter]]의 본문 검사기가 합니다.

[quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js)의
`storyBodyDeductions`가 이 변환을 맡습니다.

- **판정을 새로 하지 않습니다.** 발행 직전 검사와 같은 `validatePublicArticle`의 결과를 그대로 씁니다.
  판정을 두 벌 두면 한쪽만 통과하는 기사가 생기기 때문입니다.
- **고칠 수 있는 위반만 옮깁니다.** 어떤 위반이 그런지는
  [public-article-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-article-contract.js)의
  `REPAIRABLE_STORY_BODY_ISSUE_TYPES` 목록 하나가 정합니다. editor 계약 검증과 repair 정책도 같은 목록을
  봅니다. 본문이 아예 없는 것 같은 구조 실패는 이 목록에 없습니다.
- **감점 모양은** category `story-body`, 8점, 발행 차단(blocking)입니다. `reason_code`에는 위반 종류
  (예: `body_markdown_duplicate_block`)가 들어갑니다. repair 정책은 이 코드를 보고 기사 교체가 아니라
  본문 수리를 고릅니다. 사유 문장만으로 분류하면 중복 블록이 "중복 출처"로 잘못 읽히기 때문에 코드를
  반드시 싣습니다.

repair 모델은 감점의 사유 문장(reason)을 그대로 읽습니다. 그래서 사유에는 위치와 함께, 금지 구문
위반이면 **어떤 구문에 걸렸는지**도 들어갑니다.

```
Story Contract v2 body check failed: body_markdown_forbidden_construct (markdown_active_character) at body block 1.
```

`body_markdown_forbidden_construct` 하나가 인용문, 표, 링크, markdown 활성 문자 같은 구문 16가지를
묶습니다. 고치는 법이 구문마다 다른데, 모델에게 구문 이름이 전달되는 통로는 이 사유 문장뿐입니다.
구문 이름은 사유에만 붙습니다. `reason_code`와 `dedupe_key`는 위반 종류와 위치만 담아 바뀌지 않습니다.

한계가 하나 있습니다. 블록이나 줄마다 **처음 걸린 구문 하나**만 사유에 실립니다. 그래서 repair가 그
구문만 고치고 같은 블록의 다른 활성 문자로 다시 걸릴 수 있습니다.

## 문체와 편집 근거를 확인하는 방법

[생성 단계](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js)가 품질 보고서의
`metrics.prose_style.stages`에 시도·단계별 문장 길이와 도입부 문장 수를 기록합니다.
한 실행에서는 같은 주 출처 URL에 같은 기사 번호를 붙입니다.
주 출처가 없거나 중복된 기사, 측정할 문장이 없는 기사는 뺍니다.
`editorial_evidence`에는 [[generator-diagnostics]]의 기사별 독자 검토 단서와 출처별 탈락 내역이 들어갑니다.
두 기록 모두 검토용이며 품질 점수나 발행 허가를 바꾸지 않습니다.

## 조용한 주에 살릴 수 있는 것만 살리기

newsletter-quality 모듈은 thin-week salvage(`salvagePublishableSubset`)도 제공합니다.
전체 라인업이 `NEEDS_FIX`여도 그중 fact-check 흔적이 깨끗한 `PASS` 부분집합이 있을 수 있습니다.
그 부분집합이 최소 기사 수를 채우면, 그것만 발행하도록 다시 게이트를 겁니다.

## 나머지 검증 파일

- [public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/public-newsletter.js) — 공개 산출물 검증
- [rendered-issue-structure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/rendered-issue-structure.js) — 렌더된 issue 구조 검증
- [historical-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/historical-archive.js) — 과거 archive 상태 점검

composition, bucket, primary camera stack 정책 값은 [[config-driven-policy]]의 newsletter-policy에서 읽습니다.

## 구성 파일

- [prose-style-trace.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/prose-style-trace.js) — 주 출처로 같은 기사를 식별해 단계별 문체 변화를 기록합니다.

- [candidate-claim-matching.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/candidate-claim-matching.js)
- [claim-issue-category.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-issue-category.js)
- [claim-source-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/claim-source-binding.js)
- [historical-archive.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/historical-archive.js)
- [newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js)
- [public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/public-newsletter.js)
- [quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js)
- [quality-markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-markdown.js)
- [quality-section-binding.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-section-binding.js)
- [quality-text.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-text.js)
- [rendered-issue-structure.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/rendered-issue-structure.js)
- [section-scope-fallback-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/section-scope-fallback-rules.js)
- [stale-claims.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/stale-claims.js)

- [article-source-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js) — 내부 요약을 제외한 공개 본문·원문 대조 후 기존 품질 판정을 하향만 합니다.
- [prose-style-metrics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/prose-style-metrics.js) — 공개 기사 문체의 참고 지표(평균 문장 길이, 120자 초과 비율, 목적절로 시작한 lead 수, 번역투 후보 수)를 계산합니다. quality report에 싣기만 하고 점수·판정·관문에는 연결하지 않습니다(#1380).

---
**출처(repo 원본):** [src/generator/quality/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/quality/) · [src/generator/reporter/public-article-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-article-contract.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js)  
*마지막 갱신: 2026-12-15*
