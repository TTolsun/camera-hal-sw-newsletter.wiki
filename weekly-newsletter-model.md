# 위클리 뉴스레터 모델

**뉴스레터를 하루 단위가 아니라 주 단위로 낸다**는 이야기입니다.
발행 단위는 ISO 주(`YYYY-Www`)입니다. 예를 들면 `2026-W29`입니다.

[src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js)가
날짜 하나에서 다음을 뽑아냅니다. 순수 함수만 있습니다.

- ISO 주 키
- 그 주의 시작일과 끝일(월요일~일요일)
- 공개 경로(`newsletters/<weeklyKey>/index.html`, `newsletter.md`)

## 주간호는 그 자체로 완결이다

주간호는 **자체 포함(self-contained)**입니다. 읽는 사람이 다른 페이지로 건너갈 필요가 없다는 뜻입니다.

[weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js)는
daily editor draft의 섹션을 **그 주 이슈 안에 그대로 렌더링**합니다.
daily 뉴스레터로 나가는 링크는 만들지 않습니다.

두 가지를 더 합니다.

- 같은 주 안에서 같은 주제가 겹치면 `dedupeWeeklySections`가 제거합니다.
- 히어로 부제와 제목 아래 목록은 **실제 기사 헤드라인에서 만듭니다.**
  그래야 목록과 본문이 항상 일치합니다.

## 같은 주에 새 기사가 들어오면

[weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)가
기존 이슈에 upsert합니다(있으면 갱신, 없으면 추가).

중복 판정 방식은 두 겹입니다.

- **기본은 결정론적입니다.** 완전히 같으면 reject, 비슷하면 append.
- **LLM merge resolver가 주입되면** [weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)가
  append/merge/reject를 결정합니다. merge 결과는 주입된 validator를 통과할 때만 교체되고,
  출처 근거는 유지됩니다.

LLM 운용 세부는 [[generator-editor]], 코드와 LLM의 경계는 [[deterministic-selection-vs-llm]]을 보세요.

이 과정에서 daily 출력과 `data/newsletters.json`은 건드리지 않습니다.

## 이미지 처리 (문서와 코드가 다름)

> **코드를 믿으세요.** CLAUDE.md는 "이미지 load 검증"이라고 적지만, 코드가 실제로 하는 일은
> **브라우저에서 안전한지 확인하는 것과 동기화**입니다.

- `weeklyArticleImages`는 `https://`로 시작하는 이미지만 내보냅니다.
  없으면 `assets/images/fallback/` 자산 경로 하나로 대체합니다.
  아무 URL로나 바꾸지 않습니다([[publish-safety-contract]]).
- 생성이 끝난 뒤에 이미지를 고쳐도 주간호에는 다시 반영되지 않습니다.
  그래서 `syncWeeklyArticleImages`가 **같은 identity 섹션의 이미지 필드만** daily 상태에
  맞춰 수렴시킵니다.

렌더링 세부는 [[generator-render]]를 보세요.

## 바뀌어 온 과정

데일리에서 위클리로 전환하면서 이 모델이 생겼습니다(#485).

---
**출처(repo 원본):** [src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js) · [src/generator/editor/weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js) · [src/generator/render/weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js) · [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js) · [src/generator/reporter/weekly-duplicate-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-duplicate-merge.js)  
*마지막 갱신: 2026-07-16*
