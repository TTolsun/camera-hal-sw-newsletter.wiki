# 위클리 뉴스레터 모델

데일리에서 위클리로 전환되면서(#485) 발행 단위가 ISO 주(`YYYY-Www`)가 되었다. [src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js)는 날짜에서 ISO 주 키·주 시작/끝일(월~일)·공개 경로(`newsletters/<weeklyKey>/index.html`, `newsletter.md`)를 도출하는 순수 함수만 제공한다.

위클리 이슈는 **자체 포함(self-contained)** 이다. [src/generator/render/weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js)는 daily editor draft의 섹션을 그대로 그 주 이슈 안에 렌더링하며, daily 뉴스레터로 나가는 링크를 만들지 않는다. 같은 주 안에서 동일 토픽은 `dedupeWeeklySections`가 제거하고, 히어로 부제·제목 아래 목록은 실제 기사 헤드라인에서 생성해 본문과 항상 일치시킨다.

같은 주로 들어오는 새 기사는 [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js)가 기존 이슈에 upsert한다. 중복 판정은 결정론적이고(exact는 reject, near-duplicate는 append) LLM merge resolver가 주입되면 [src/generator/editor/weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)가 append/merge/reject를 결정한다. merge 결과는 주입된 validator가 통과할 때만 교체되고, source evidence를 유지한다(자세한 LLM 운용은 [[generator-editor]], 결정론 vs LLM 경계는 [[deterministic-selection-vs-llm]] 참고). daily 출력과 `data/newsletters.json`은 건드리지 않는다.

이미지에 관해 코드에서 실제로 하는 일은 "브라우저 안전성" 검증과 동기화다(CLAUDE.md의 "이미지 load 검증" 서술과는 다르므로 코드를 신뢰): `weeklyArticleImages`는 `https://`로 시작하는 이미지만 방출하고 없으면 `assets/images/fallback/` 자산 경로 하나로 대체한다(임의 URL 금지 — [[publish-safety-contract]]). 생성 이후의 image repair는 위클리에 재반영되지 않으므로 `syncWeeklyArticleImages`가 동일 identity 섹션의 이미지 필드만 daily 상태로 수렴시킨다. 렌더링 세부는 [[generator-render]] 참고.

---
**출처(repo 원본):** [src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js) · [src/generator/editor/weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js) · [src/generator/render/weekly-newsletter-page.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-page.js) · [src/generator/render/weekly-newsletter-output.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/weekly-newsletter-output.js) · [src/generator/reporter/weekly-duplicate-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-duplicate-merge.js)  
*마지막 갱신: 2026-06-19*
