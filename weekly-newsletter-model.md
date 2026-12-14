# 위클리 뉴스레터 모델

이 뉴스레터는 하루 단위로 나왔습니다.

지금은 주 단위로 냅니다.

바뀐 건 주기만이 아니었습니다.

주간호에는 daily 뉴스레터로 나가는 링크가 하나도 없습니다.
"이번 주 요약입니다, 자세한 건 그날 기사에서"가 아닙니다.
읽는 사람이 다른 페이지로 건너갈 일이 없어야 합니다.

이걸 **자체 포함(self-contained)**이라고 부릅니다.

링크 하나를 안 만들기로 한 이 결정이, 나머지를 거의 다 정했습니다.

## 먼저 "그 주"가 언제인지부터 못 박습니다

주간호에는 주가 **두 개** 있습니다.

- **발행 주(`weekly_key`)** — 이 이슈가 언제 나왔는가입니다. ISO 주(`YYYY-Www`) 형식입니다.
  예를 들면 `2026-W29`입니다. 이슈의 파일 경로와 identity를 이 값이 정합니다.
- **대상 주(`coverage_week_key`)** — 이 이슈가 어느 주의 소식을 다루는가입니다.
  독자에게 보이는 제목과 기간 표시를 이 값이 정합니다.

둘은 보통 다릅니다. 이번 주에 내는 이슈는 지난주 소식을 다루기 때문입니다.

발행 주는 [src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js)가
날짜 하나에서 뽑아냅니다.

- ISO 주 키
- 그 주의 시작일과 끝일(월요일~일요일)
- 공개 경로(`newsletters/<weeklyKey>/index.html`, `newsletter.md`)

순수 함수만 있습니다.

대상 주 계산의 단일 정본은
[src/shared/common/coverage-week.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/coverage-week.js)입니다.
수집·선정·렌더·발행이 전부 이 모듈 하나를 씁니다. 두 계산을 섞지 마세요 —
코드 주석부터 "역할이 다르다"고 못 박고 있습니다.

## 주간호만 읽어도 내용이 이어지는 이유

[weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js)는 편집 초안과 기존 호를
합쳐 확정한 섹션을 주간호 본문으로 렌더링합니다. 같은 기사를 별도 날짜 페이지에 두고
독자가 그쪽으로 이동해야 읽을 수 있게 만들지 않습니다.

중복 판정은 저장 전에 `resolveWeeklyArticles`가 담당합니다. 빌더는 그 결과로 받은 섹션을
다시 중복 제거하지 않고 렌더링합니다. 그래야 앞 단계가 유지하기로 한 기사가 표시 단계에서 사라지지 않습니다.

히어로 부제는 검증을 통과한 에디터 레터(`intro_letter`)를 먼저 사용합니다.
레터가 없으면 실제 기사 헤드라인에서 요약을 만들고, 기사 제목도 없으면 `draft.summary`를 사용합니다.
제목 아래의 핵심 목록도 확정된 기사에서 만듭니다. 기사 한 건일 때의 표시는 [[generator-render]]를 보세요.

## 같은 주에 새 기사가 또 들어오면

같은 발행 주의 기사는 한 호에 모입니다. 이미 발행한 주를 다시 실행할 때는
[[github-workflows]]의 재발행 차단 조건을 먼저 확인합니다.

[weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)가
기존 이슈에 upsert합니다(있으면 갱신, 없으면 추가).

upsert에는 대상 주 계약이 하나 있습니다. 기존 이슈에 대상 주(`coverage_week_key`)가 없거나,
이번 실행이 계산한 대상 주와 다르면 **페이지 파일을 쓰기 전에 실패합니다(throw).**
같은 발행 주 이슈 안에 서로 다른 대상 주의 기사가 섞이는 것과,
절반만 갱신된 상태가 남는 것을 막습니다. 본문 형식의 계약 버전도 섞을 수 없습니다.

중복 판정 방식은 두 겹입니다.

- **기본은 결정론적입니다.** 완전히 같으면 reject, 비슷하면 append.
- **LLM merge resolver가 주입되면** [weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)가
  append/merge/reject를 결정합니다. merge 결과는 주입된 validator를 통과할 때만 교체되고,
  출처 근거는 유지됩니다.

LLM 운용 세부는 [[generator-editor]], 코드와 LLM의 경계는 [[deterministic-selection-vs-llm]]을 보세요.

새로 발행하는 한국어 호는 주간 경로와 주간 인덱스에 씁니다. 별도 날짜 폴더를 만들지 않습니다.
다만 원본이 바뀌어 영문판이 무효가 되면 [translation-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/translation-state.js)가
기존 날짜 인덱스의 해당 `en`까지 함께 지웁니다. ([[generator-translate]])

## 이미지와 발행 파일을 맞추는 방법
확인하는 쪽은 이렇습니다.

- `weeklyArticleImages`는 `https://`로 시작하는 이미지만 내보냅니다.
  없으면 `assets/images/fallback/` 자산 경로 하나로 대체합니다.
  아무 URL로나 바꾸지 않습니다([[publish-safety-contract]]).

동기화하는 쪽은 자체 포함의 대가입니다. 안으로 복사해 온 것은 원본을 따라오지 않거든요.

- 생성 뒤 기사 이미지가 바뀌면 `syncWeeklyArticleImages`가 같은 기사를 찾아 이미지 정보를
  주간호에 반영합니다. 이때 번역이 원본과 계속 일치하는지도 확인해야 합니다.

렌더링 세부는 [[generator-render]]를 보세요.

## 남는 것

이 페이지의 거의 모든 장치가 한 문장에서 나옵니다.

**주간호는 그 자체로 완결이다.**

링크를 안 걸기로 하면 본문을 안에 넣어야 하고,
안에 넣으면 겹친 걸 지워야 하고,
목록은 그 본문에서 뽑아야 하고,
주중에 들어온 기사는 이슈를 갱신해야 하고,
복사해 온 이미지는 원본과 맞춰줘야 합니다.

완결은 한 번 렌더하면 끝나는 상태가 아니라, 계속 지켜야 하는 약속이었습니다.

## 바뀌어 온 과정

데일리에서 위클리로 전환하면서 이 모델이 생겼습니다(#485).
발행 주와 대상 주를 나누고, upsert에 대상 주 계약을 더했습니다(#929, #933, #934).
주간호 콘텐츠 검사는 변경된 주와 이번 발행 주를 엄격히 검사합니다.
[검토 자료 판정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/resolve-reviewable-artifacts.js)에서는 구조가
`errors` 또는 `check_failed`인 경우와 이번 실행의 주간 출력이 실패한 경우를 막습니다.
`not_written`은 구조 검사를 수행할 파일이 없었다는 뜻입니다. 신규 주간 실행은
이번에 파일을 성공적으로 썼다는 증거와 정규 경로의 인덱스도 필요합니다.
이전 호의 파일이 디스크에 남아 있는 것만으로는 통과할 수 없습니다.

---
**출처(repo 원본):** [src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js) · [src/generator/editor/weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js) · [src/generator/render/weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js) · [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js) · [src/generator/reporter/weekly-duplicate-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-duplicate-merge.js) · [src/shared/common/coverage-week.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/coverage-week.js) · [src/generator/render/translation-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/translation-state.js) · [src/generator/publish/resolve-reviewable-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/resolve-reviewable-artifacts.js) · [src/generator/validate/validate-public-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-public-newsletter.js)  
*마지막 갱신: 2026-12-15*
