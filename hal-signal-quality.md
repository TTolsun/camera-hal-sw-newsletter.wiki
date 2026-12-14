# HAL 신호 품질

기사가 사실이고 문장이 매끄러워도, 읽는 사람에게는 아무 쓸모가 없을 수 있습니다.

"어떤 회사가 새 카메라 기능을 발표했다."

틀린 데가 없는 문장입니다.
그런데 카메라 HAL을 만지는 엔지니어가 이걸 읽고 나서 할 일이 생기지는 않습니다.

이 뉴스레터가 겪은 문제가 정확히 그것이었습니다.
품질 검사는 통과하는데, 정작 독자에게는 읽을 이유가 없는 기사가 섞였습니다.

**HAL 신호 품질**은 그 간극을 재려고 만든 기준입니다.

묻는 것은 하나입니다.
이 기사가 HAL 엔지니어에게 실제로 검토할 가치가 있는가.

## 무엇을 재는가

기사마다 다음을 적게 합니다. 사람이 나중에 판단하는 게 아니라 기사에 딸린 값으로 남깁니다.

- `hal_impact_axes` — HAL의 어느 축에 영향을 주는가. 허용 어휘의 정본은
  `hal-signal-quality.js`의 `HAL_IMPACT_AXES` 하나이며, editor 응답 스키마(`newsletter-schema.js`)의
  `impact_axes`·`hal_impact_axes`가 이 목록의 enum으로 잠겨 있고 article section contract 프롬프트도
  같은 목록을 말합니다(PR #1177). 그 전에는 자유 문자열이어서 모델이 `camera_framework_behavior`처럼
  비슷한 말을 지어내면 결정론 repair가 옮기지 못해 editor 시도 전체가 실패했습니다.
- `reader_owners` — 이 소식을 실제로 받아야 할 담당자가 누구인가(HAL·framework·driver·test).
- `actionability_level` — 읽고 나서 할 수 있는 일이 얼마나 구체적인가.
  `none`부터 `owner_metric_log`까지 다섯 단계입니다.
- `signal_quality_status` — 신호로서 얼마나 쓸 만한가.
  [상태 목록](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/hal-signal-quality.js)은 `strong_signal`·`usable_signal`·`weak_signal`·`watchlist_only`·`blocked_source_gap`과 미상 값 `unknown`을 허용합니다.
- `do_not_overstate` — 이 기사에서 과장하면 안 되는 지점.

여기에 **capsule**이 하나 더 붙습니다. `hal_signal_capsule`은 독자가 바로 읽는 요약으로,
왜 지금인지(`why_now`), 누가 봐야 하는지, 2주 안에 무엇을 확인해야 하는지를 담습니다.

## 가장 중요한 것은 경계입니다

이 점수들을 보면 발행을 막는 관문처럼 보입니다. **아닙니다.**

HAL 신호 검사 자체는 **관측 전용**입니다. 품질 검사는 결과(`hal_signal_quality_summary`,
`main_article_signal_checks`)를 리포트에 기록만 하고, 품질 상태를 정할 때는 쓰지 않습니다.
신호가 약하다는 이유로 발행이 멈추지는 않습니다.

실제로 막는 층은 따로 있고, 둘입니다.

- **capsule 누락** — `hal_signal_capsule`은 editor가 직접 채워야 합니다. renderer가 대신
  만들어 주지 않습니다. 비어 있거나 필수 키가 빠지면 editor 출력 검증
  (`validateHalSignalCapsules`)이 실패합니다.
- **품질 상태** — 품질 상태가 `PASS`가 아니면 발행 관문이 최종 발행을 막습니다. 이건 HAL 신호
  점수와 무관하게 원래 있던 관문입니다.

이 경계가 왜 중요할까요. 섞으면 둘 다 못 쓰게 되기 때문입니다.

관측 지표가 발행을 막기 시작하면, 지표를 낮게 주는 것이 손해가 됩니다.
그러면 지표는 실제를 반영하지 않게 됩니다.

반대로 정말 필요한 강제(capsule)를 관측에 맡기면 아무도 채우지 않습니다.

그래서 재는 층과 막는 층을 일부러 떼어 놓았습니다.

## 어디에 흩어져 있는가

한 파일에 모여 있지 않습니다. 단계마다 역할이 다르기 때문입니다.

- 어휘와 판정 로직 — [[generator-reporter]]의 `hal-signal-quality.js`.
- 리포트 만들기 — [[generator-diagnostics]]의 `hal-signal-quality-report.js`.
- 언제 만들지 — [[generator-publish]]. 리포트는 생성 도중, 리뷰 패키지 목록을 훑기 **전에**
  만듭니다. 워크플로에 있는 사후 단계는 빠진 것만 채우는 용도입니다.
- capsule 강제 — [[generator-editor]]의 출력 계약.
- 기록만 하기 — [[generator-quality]].
- 기준선 만들기 — [[shared-tooling]]의 `build-hal-signal-quality-scorecard.js`.
  이건 사람이 손으로 돌리는 참고 도구입니다. 검증이 따르는 정본은 어디까지나 생성 단계가
  남긴 `hal-signal-quality-report.json/md`입니다.

리포트에 필요한 입력이 없으면 그 부분을 `input_unavailable`로 적습니다.
선택 입력만 있는 부분 리포트는 `WARN`과 `partial`로 표시합니다.

없는 것을 없다고 적는 쪽을 택한 것입니다.

## 바뀌어 온 과정

- capsule을 editor 응답 스키마의 필수 항목으로 올렸습니다. 그전에는 스키마가 선택으로 두어
  누락이 뒤늦게 발견됐습니다. (#811)
- 품질 쪽에 남아 있던 HAL 신호 감점 코드가 실제로는 동작하지 않는 죽은 코드였고, 지웠습니다. (#813)
- 문서의 관문 경계 서술을 실제 강제 지점에 맞췄습니다. (#817, #818)
- 리포트를 리뷰 패키지 목록 스캔보다 먼저 만들도록 순서를 바꿨습니다. (#820)

## 한 줄로

HAL 신호 품질은 **점수가 아니라 질문**입니다. 재는 일과 막는 일을 갈라 놓았기 때문에,
숫자가 나빠도 발행은 되고 대신 그 사실이 리포트에 남습니다.

---
**출처(repo 원본):** [docs/editorial/HAL_SIGNAL_QUALITY_SCORECARD.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/editorial/HAL_SIGNAL_QUALITY_SCORECARD.md) · [src/generator/reporter/hal-signal-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/hal-signal-quality.js) · [src/generator/diagnostics/hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js) · [src/generator/publish/build-hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/build-hal-signal-quality-report.js) · [src/generator/editor/editor-output-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-output-contract.js) · [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js) · [src/shared/tooling/cli/build-hal-signal-quality-scorecard.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/build-hal-signal-quality-scorecard.js)  
*마지막 갱신: 2026-12-15*
