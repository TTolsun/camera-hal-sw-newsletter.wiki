# 용어 사전

이 wiki의 다른 페이지들은 아래 용어를 설명 없이 씁니다. 처음 보는 말이 나오면 여기서 찾으세요.

> 이 페이지는 **처음부터 읽는 글이 아닙니다.** 찾는 단어로 바로 뛰어가세요.
> 전체 그림은 [[overview]], 단계 순서는 [[pipeline]]에 있습니다.

## 먼저, 문장 하나

**뉴스를 모아서 → 코드가 기사감을 고르고 → LLM이 글을 쓰고 → 코드가 안전한지 검사한 뒤 →
사람이 PR을 merge해야 발행됩니다.**

아래 용어 대부분은 이 다섯 단계 중 하나에 붙어 있습니다.
어떤 말이 나오면 "이게 다섯 중 어디 얘기지?"부터 짚으면 훨씬 빨리 잡힙니다.

## 자주 나오는 기본 용어

- **newsroom(뉴스룸)** — 기사를 만들어 내는 자동화 전체를 사람 편집국에 빗대 부르는 이름입니다.
  아래 "LLM이 맡는 역할"의 이름들(reporter·editor 등)도 같은 비유에서 왔습니다.
- **candidate(후보)** — 수집한 뉴스 항목 하나입니다. 아직 기사가 아니라 기사가 될 수도 있는 재료입니다.
- **source(출처)** — 뉴스를 긁어오는 곳입니다. [출처 목록](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)에서 활성화된 항목을 읽습니다. ([[collector]])
- **artifact(산출물)** — 각 단계가 남기는 파일입니다. **사람이 검토하라고** 남기는 것이 핵심입니다.
  기사 본문뿐 아니라 "왜 이렇게 골랐는지" 같은 리포트도 포함합니다.
- **결정론적(deterministic)** — 같은 입력이면 늘 같은 결과가 나온다는 뜻입니다.
  이 저장소에서는 사실상 **"LLM이 끼지 않고 코드가 정한다"**는 뜻으로 씁니다.
  코드가 자격과 안전 조건을 강제하고, 사실 검토자가 내린 판정도 입력으로 받습니다. ([[deterministic-selection-vs-llm]])
- **fail-closed** — 확실하지 않으면 통과시키지 않고 막는다는 뜻입니다. 안전을 기본값으로 둡니다.
- **gate(게이트·관문)** — 통과해야 다음으로 넘어가는 검사입니다. 못 넘으면 발행이 멈춥니다.
- **blocker(차단 사유)** — 발행을 막는 이유입니다. **hard blocker**는 그중 협상 불가능한 것입니다
  (예: 출처가 없는 기사).
- **drift(어긋남)** — 문서에 적힌 내용이 실제 코드와 달라진 상태입니다. 이 wiki가 늘 경계하는 문제입니다.

## 고르는 단계 (selection)

- **selection(선정)** — 후보 중에서 무엇을 기사로 낼지 코드가 고르는 단계입니다.
- **shortlist** — 후보를 점수순으로 추린 1차 목록입니다(최대 12개).
- **bucket** — 후보의 주제 분류입니다. 카메라 본류인 `direct_aosp_camera`,
  `camera_driver_image_pipeline`, `android`가 있고, `android_supporting`은
  supporting bucket(한 호에 최대 1개만 main), `cpp_ai_tooling_fallback`은
  독립 main bucket(카메라 기사 수에도 보조 상한에도 세지 않음)이며,
  `generic_tech_watchlist`는 **forbidden bucket**이라 main 기사가 될 수 없습니다.
- **근접 패턴** — 두 단어가 한 문장 안에서 가까이 나오는지 보는 분류 패턴입니다. 후보 필드는 줄바꿈으로
  이어 붙이므로 필드 경계를 넘지 않습니다. ([[shared-domain]])
- **coverage 등급** — [편집 계획의 두 제안](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)은
  `main_article`(본문으로 제안), `exclude`(본문에서 제외)입니다. 참고자료는 별도로 고릅니다.
  폐기된 `reference_only`와 `short_mention`의 배경은 [[coverage-authority]]에서 확인하세요.
- **이벤트(event)** — 관련 후보를 하나의 사건으로 묶는 단위입니다. 실험 설정은 [[generator-select]]에서 확인하세요.
- **비교 실행(shadow)** — 같은 입력으로 두 선정 결과를 비교합니다. 이번 발행 목록을 바꾸지 않습니다. ([[generator-diagnostics]])
- **selection window(선정 기간)** — 후보가 얼마나 최근이어야 하는지입니다.
  단계별 기간은 [[newsletter-policy-json]]에서 확인하세요.
- **catch-up(뒤늦게 채우기)** — 신선도 창을 벗어난 지난 후보 중 아직 한 번도 내보내지 않은 것을
  뒤늦게 main 기사로 올리는 단계입니다. **레인(lane)**은 그 승급이 어떤 자격으로 일어났는지입니다.
  기사 수가 모자란 주에만 열리는 `fill_open_slots`와, 릴리스 채널 후보만 쓰는 `release_class`
  둘이 있습니다. ([[generator-select]])
- **cap(상한) / floor(하한)** — 기사 수에 적용하는 최대·최소 기준입니다. ([[newsletter-policy-json]])
- **capsule** — 후보를 LLM에게 넘기려고 압축한 요약본입니다(`article-capsules.json`).
  본문 전체 대신 이것만 넘겨서 비용을 줄이고, 동시에 "이건 주장하면 안 된다"는
  제약(`do_not_claim`)도 같이 실어 보냅니다.
- **reconcile(재조정)** — LLM이 낸 coverage 등급 제안을 코드 규칙에 맞춰 다시 맞추는 일입니다.
  LLM의 제안은 제안일 뿐이고, 코드가 규칙을 강제합니다. ([[coverage-authority]])

## 글과 근거

- **claim(주장)** — 기사에 담긴 사실 주장 하나입니다.
- **evidence(근거)** — 주장을 뒷받침하는 자료입니다.
  **dated evidence**는 날짜가 확인되는 근거로, 이게 없으면 main으로 올릴 수 없습니다.
  **linked evidence**는 본문에 링크된 다른 자료(커밋·CVE·버그 등)까지 따라가 확인한 근거입니다.
- **source binding(출처 연결)** — 기사의 각 부분이 어느 후보(출처)에서 나왔는지 묶어두는 것입니다.
  이게 끊어지면 "출처 없는 기사"가 되므로 발행이 막힙니다.
- **overclaim(과장된 주장)** — 근거가 뒷받침하는 것보다 세게 말하는 것입니다.
- **stale claim** — 근거가 사라졌는데도 남아 있는 낡은 주장입니다.
- **lint(형식 검사)** — 글이 허용된 형식을 지켰는지 코드가 기계적으로 검사하는 것입니다. 이 저장소에서는
  주로 기사 본문(`body_markdown`)에 금지된 markdown 문법이 섞였는지를 봅니다. ([[generator-reporter]])
- **강등(demote)** — 고치지 못한 기사 하나만 이번 호에서 빼고 나머지는 그대로 발행하는 것입니다.
  근거 없는 내용을 지어내 채우는 대신 뺍니다. ([[generator-quality]])

## LLM이 맡는 역할

여러 역할이 같은 모델을 쓸 수 있습니다. 단계별 기본값과 예외를 확인하세요 ([[llm-provider-operation]]).

- **reporter** — capsule을 받아 기사 재료를 채웁니다.
- **editorial-plan** — 후보마다 어떻게 다룰지 계획과 coverage 등급을 **제안**합니다.
- **editor** — 한국어 초안을 씁니다.
- **fact-checker** — 사실 확인을 하고, **기사가 쓸 만한지(`publishable`) 판정**합니다.
  글의 품질 판정은 코드가 아니라 이쪽 몫입니다. ([[quality-gate-llm-handoff]])
- **judge** — 발행 직전 최종 결과물을 다시 검사합니다.
- **repair** — 지적받은 부분을 고칩니다. 단 기사의 정체성(출처·제목 연결)은 못 바꿉니다. ([[generator-repair]])
- **candidate triage(1차 선별)** — 수집 후보 가운데 다음 단계로 넘길 후보를 추립니다. main 자격은 정하지 않습니다. ([[collector]])
- **source discovery** — 수동 후보에 붙은 링크 가운데 기사 가치가 있는 것을 고릅니다. 새 출처 URL을 직접 제안하던 단계는 없어졌습니다. ([[discovery]])

## 발행 상태

- **quality gate** — 발행해도 되는지 판정하는 관문입니다. **층이 둘이라 헷갈리기 쉽습니다.**
  - **발행 판정**(quality report의 `status`)은 점수로 자르지 않습니다. `hardFailConditions`를
    하나라도 건드리면 막는 **참/거짓 판정**입니다(출처 없는 기사, source binding 실패,
    dated evidence 누락 등). 글이 쓸 만한지는 fact-checker가 판정하고 숫자 임계를 쓰지 않습니다.
    ([[quality-gate-llm-handoff]])
  - **발행된 결과를 다시 검사하는 `validate:quality`는 점수도 봅니다.**
    현재 엄격 검증에서 보고서 기준 미달 또는 `PASS` 이외의 상태는 실패입니다. 과거 호의 예외는 [[publish-safety-contract]]에 있습니다.
    "점수를 안 쓴다"는 말은 앞의 층에만 해당합니다.
- **publish_ready / final_publish_ready** — 선정 단계의 발행 가능 여부와 [최종 판정](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)입니다.
  최종 판정 하나로 홈 노출을 판단할 수 없습니다. `review_publication_ready`와 실제 주간 파일을 함께 봅니다.
- **기기 우회 장부(quirk ledger)** — 특정 기기에서 문제를 피하는 코드 변경을 모은 기록입니다.
  [표에 넣는 조건](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js)은 장부에 기록하는 조건보다 좁습니다.
- **PUBLISH_READY / REVIEW_ONLY_PUBLIC_CREATED / DIAGNOSTICS_ONLY /
  DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC** — 공개 상태 분류값입니다.
- **diagnostics-only** — **발행이 막힌 상태**입니다. 왜 막혔는지 알려주는 진단 자료만 남습니다.
- **review-only** — 자동 발행 기준에는 못 미치지만 사람이 검토할 만한 상태입니다.
- **PR 기반 발행** — 파이프라인은 PR만 만들고, **사람이 merge해야 실제로 발행**됩니다.
  PR이 만들어졌다는 것과 발행해도 된다는 것은 별개입니다. ([[review-pr-publish-flow]])
- **orchestrator** — 여러 단계를 순서대로 실행하는 진입점 코드입니다. ([[generator-publish]])
- **weekly key** — 발행 단위인 ISO 주 표기입니다(예: `2026-W29`). ([[weekly-newsletter-model]])
- **대상 주(coverage week)** — 그 이슈가 어느 주의 소식을 다루는가입니다(`coverage_week_key`).
  발행 주(weekly key)와는 다른 주일 수 있습니다. ([[weekly-newsletter-model]])
- **carry-forward(이월)** — 아직 이번 호 대상 주가 아니어서 남겨 둔 후보를
  다음 실행 수집 풀에 다시 합류시키는 것입니다. ([[collector]])

## 카메라 도메인 용어

이 뉴스레터가 다루는 분야의 말입니다. 자세한 내용은 각 기술의 공식 문서를 보세요.

- **AOSP** — Android Open Source Project. 안드로이드의 공개 소스입니다.
- **HAL** — Hardware Abstraction Layer. 안드로이드 framework와 실제 하드웨어 드라이버 사이를
  잇는 층입니다. 이 뉴스레터의 주 독자가 이 층을 다루는 엔지니어입니다.
- **V4L2** — Video4Linux2. 리눅스의 카메라·영상 장치 표준 API입니다.
- **libcamera** — 리눅스에서 카메라를 다루는 오픈소스 라이브러리입니다.
- **ISP** — Image Signal Processor. 센서가 받은 raw 데이터를 사진으로 만드는 처리 장치입니다.
- **image sensor** — 빛을 전기 신호로 바꾸는 부품입니다.
- **CSI-2** — 카메라 센서와 프로세서를 잇는 전송 규격입니다.

관련: [[overview]], [[pipeline]], [[deterministic-selection-vs-llm]], [[publish-safety-contract]], [[config-driven-policy]].

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [src/generator/reporter/public-body-markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-body-markdown.js) · [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/domain/aosp-camera-scope.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/domain/aosp-camera-scope.js) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js) · [src/generator/validate/validate-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-quality.js) · [src/generator/publish/publication-state-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publication-state-schema.js) · [src/generator/reporter/source-binding-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/source-binding-policy.js) · [src/shared/llm/model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js) · [src/generator/select/selection-policy-constants.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/selection-policy-constants.js) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js) · [src/generator/render/device-workarounds.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/device-workarounds.js) · [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)  
*마지막 갱신: 2026-12-15*
