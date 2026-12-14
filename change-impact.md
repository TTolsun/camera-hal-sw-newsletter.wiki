# 변경 전에 확인할 결정과 회귀 테스트

기사 한 건을 참고자료에 보내고 싶을 때 편집 모델에 새 등급을 가르치면 될까요?
이 저장소에는 이미 그런 등급이 있었습니다. 실제 참고자료를 만드는 코드가 읽지 않아 폐기했습니다.
기능을 바꿀 때는 먼저 **누가 그 값을 쓰고, 어느 단계가 결과를 확정하는지** 확인하세요.

## 선정 규칙을 바꿀 때

[PR #1092의 결정 기록](https://github.com/TTolsun/camera-hal-sw-newsletter/commit/87c5f287f6ff325b6116d2eda8d8e6bd2384dedc)은 `reference_only`와 `exclude`의 결과를 비교했습니다.
두 값으로 달라진 것은 진단 문자열이었습니다. [참고자료 선정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js)은 별도로 이루어집니다.
과거 계획을 다시 입력으로 읽는 경로도 없어서 파서에 예전 등급을 남기는 대안은 채택하지 않았습니다.

[재조정기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)에서 `main_article`과 `exclude`를 처리하는 경계,
예비 후보의 자격과 상한, 빈자리 보충을 [계약 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/coverage-reconciliation.test.js)와 대조하세요.
[[generator-select]]의 실험 결과를 볼 때는 [[generator-diagnostics]]의 비교 실행과 실제 발행 설정을 구분합니다.

## 모델을 교체할 때

[이슈 #1403](https://github.com/TTolsun/camera-hal-sw-newsletter/issues/1403)은 공급자의 예정된 전환에 앞서 어느 단계가 영향을 받는지 조사했습니다.
[PR #1410](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1410)은 작성·번역과 계획·선별에 다른 기본 모델을 배정했습니다.
공용 대체 순서도 바뀌었으므로 주 모델이 정상일 때의 원고만 비교하면 장애 시 동작을 놓칩니다.

- [[llm-provider-operation]]에서 기본값과 실행별 재정의를 분리합니다. [설정 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/runtime-config.test.js)로 두 경로를 확인합니다.
- 대체 호출이 응답한 뒤에는 [[editor-retry-investigation]]의 방법으로 기사 그룹과 원문 근거를 확인합니다.
- 영문판은 [제목 ID 계약](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-schema.js)과 [사실 검사 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/translation-facts.test.js)를 함께 봅니다.
  출처 URL은 맞아도 기술 조건이 달라질 수 있습니다. [PR #1439](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1439)는 한영 대조를 추가하고
  통과한 부분을 유지하도록 재시도 범위를 좁혔습니다. 오류별 처리 기준은 [[generator-translate]]에 있습니다.

## 공개 경로를 바꿀 때

[PR #1342](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1342)는 같은 주에 다시 발행하다 실패해도 먼저 공개한 기사를 지키기 위해
[쓰기 전 상태를 보관](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/weekly-publication-transaction.js)합니다.
그 주를 통째로 지우면 이전 기사와 대응하는 영문판까지 잃을 수 있습니다.
[PR #1349](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1349)는 주간 검증이 준비된 뒤 새 날짜별 공개 파일 생성을 중단했습니다.

[복원 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-publication-transaction.test.js)에서 첫 발행 실패와 같은 주 재실행 실패를 따로 확인하세요.
이전 호가 보인다는 사실은 이번 실행이 [공개 조건](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)을 충족했다는 증거가 아닙니다.
판정 순서는 [[reason-codes-and-failure-modes]]와 [[weekly-newsletter-model]]에 있습니다.

## 장부 데이터를 독자에게 보여 줄 때

[이슈 #1387](https://github.com/TTolsun/camera-hal-sw-newsletter/issues/1387)에는 제조사별 요약을 검토한 흔적이 있습니다.
실제 [PR #1430](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1430)은 주석에 등장하는 기기가 오히려 적용 대상에서 제외된 예를 고려했습니다.
[공개 필터](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js)는 코드 변경에 직접 나온 `diff_code` 식별자만 표시합니다.
제조사나 SoC를 추정하지 않고, 최근 4주 중 조회한 적 없는 주가 있으면 누적 요약을 생략합니다.

[표 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/unit/render/device-workarounds.test.js)로 확인할 것은
장부에 데이터가 많아졌을 때도 독자에게 단정할 수 있는 사실만 표에 남는지입니다.

---
**출처(repo 원본):** [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/render/reference-articles.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/reference-articles.js) · [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js) · [src/generator/render/device-workarounds.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js) · [src/generator/translate/translation-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-schema.js) · [src/generator/translate/translate-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translate-newsletter.js) · [src/generator/publish/weekly-publication-transaction.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/weekly-publication-transaction.js) · [src/generator/test/contract/coverage-reconciliation.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/coverage-reconciliation.test.js) · [src/generator/test/workflow/weekly-publication-transaction.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/workflow/weekly-publication-transaction.test.js) · [src/shared/test/unit/common/runtime-config.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/unit/common/runtime-config.test.js) · [src/generator/test/contract/translation-facts.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/contract/translation-facts.test.js)  
*마지막 갱신: 2026-12-15*
