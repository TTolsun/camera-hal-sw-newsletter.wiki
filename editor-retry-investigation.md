# 대체 모델은 응답했는데 기사가 사라졌을 때

W48의 기사 다섯 건으로 장애를 재현했을 때 대체 모델은 응답했습니다.
그런데 마지막에 남은 기사는 두 건이었습니다. 다른 세 건을 보류하거나 차단한 기록도 없었습니다.
첫 시도에서 부분 수리를 마친 점수는 87점이었지만 판정은 `NEEDS_FIX`였습니다.

[이슈 #1411](https://github.com/TTolsun/camera-hal-sw-newsletter/issues/1411)의 기록입니다. 이미 발행된 W48을 격리해서 주 편집 모델에만 503 오류를 주입한 실험이었습니다.
실제 독자에게 세 기사가 빠진 뉴스레터가 전달된 사건으로 해석하면 안 됩니다.

## 가장 먼저 사라진 지점을 찾습니다

같은 실행일의 `articles/content/newsroom/YYYY-MM-DD/`에서 시작합니다.
공개 주차만 같아도 실행일이 다르면 비교할 입력이 달라집니다.

1. `shortlisted-candidates.json`의 최초 선정과 재조정 후 선정을 구분합니다.
   `editorial-plan.json`과 `coverage-reconciliation.json`에서 후보 키와 그룹을 따라가세요.
   정식 강등 사유가 있으면 [[coverage-authority]]의 선정 규칙을 확인합니다.
2. 남아야 하는 그룹을 시도별 `editor-draft-attempt-*.json` 및 `retry-history.json`과 대조합니다.
   이미 통과해 잠근 기사와 다시 써야 하는 기사를 따로 셉니다.
   본문 배열의 위치는 바뀔 수 있으므로 같은 위치의 기사라고 단정하지 않습니다.
3. `sections.group_coverage`가 보이면 누락된 그룹마다 차단·강등 기록이 있는지 봅니다.
   실패한 초안은 시도별 파일까지 도달하지 못할 수 있습니다.
   `repair-failure.json`과 `generation-status.json`으로 마지막 검증 지점을 좁힙니다.

[편집 단계](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-stage.js)에서 `EditorSemanticValidationError`가 발생하면
마지막 유효 초안이 있는지 확인합니다. 있다면 [실패 기록 작성기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-repair-failure-artifacts.js)가
초안을 다시 검증하고 `FAILED_REPAIR_REVIEWABLE` 검토 자료를 준비합니다.
유효 초안이 없거나 다른 예외라면 오류를 다시 던집니다. 검토용 초안을 공개 승인으로 취급하지 않습니다.

## 왜 모델을 바꾸는 것만으로 해결되지 않았나

[수정 PR #1429](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1429)에서 확인한 문제는 재시도 때 편집 계획을 새로 만들면서
이미 승인한 그룹이 작성 대상에서 빠질 수 있다는 점이었습니다.
[실행 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js)는 같은 실행에서 승인한 계획을 재사용합니다.
[재시도 계약](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-retry-contract.js)은 잠근 기사와 남은 작성 대상을 구분합니다.

같은 PR의 격리 재검증에서 첫 작성은 다섯 건, 다음 시도는 두 건 유지와 세 건 교정이었습니다.
다섯 건 모두 원문 검토를 통과했고 한영 기사와 URL도 대응했습니다.
이는 해당 입력과 모델 조합에서 관찰한 결과입니다. 다른 주차의 성공률을 뜻하지 않습니다.

## 이미 통과한 기사까지 바뀌었다면

[이슈 #1435](https://github.com/TTolsun/camera-hal-sw-newsletter/issues/1435)는 수리 요청에 실패한 기사만 넣어도 응답이 다른 기사를 수정할 수 있음을 보여 줍니다.
[PR #1436](https://github.com/TTolsun/camera-hal-sw-newsletter/pull/1436)은 적용 시점에도 허용한 기사 번호를 대조하도록 바꿨습니다.
[수리 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-targeted-repair.js)에서 `section_outside_repair_scope`가 나오면
범위 밖 수정이 섞인 묶음 전체를 거절합니다. 유효해 보이는 일부만 적용하지도 않습니다.

회귀 확인에는 [편집 단계 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-editor-stage.test.js)와
[수리 완료 테스트](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-repair-completion.test.js)를 함께 사용합니다.
모델 호출 성공 여부와 원래 기사 그룹이 끝까지 보존됐는지는 서로 다른 검사입니다.

---
**출처(repo 원본):** [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [src/generator/publish/orchestrator-editor-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-stage.js) · [src/generator/publish/orchestrator-editor-retry-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-retry-contract.js) · [src/generator/publish/orchestrator-repair-failure-artifacts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-repair-failure-artifacts.js) · [src/generator/publish/orchestrator-targeted-repair.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-targeted-repair.js) · [src/generator/test/newsroom/orchestrator-editor-stage.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-editor-stage.test.js) · [src/generator/test/newsroom/orchestrator-repair-completion.test.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/newsroom/orchestrator-repair-completion.test.js)  
*마지막 갱신: 2026-12-15*
