# src/generator/editor

## 무엇을 하는 곳인가

편집에 쓸 비교 자료를 준비하고, LLM이 쓴 초안을 검사하고 수선합니다.
주간호에서 중복 기사를 병합하고 인트로 레터를 만들 때 쓰는 LLM 호출도 이곳에서 구성합니다.

초안을 요청하는 코드는 [편집 실행 단계](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-stage.js)에 있습니다.
[decision-context.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/decision-context.js)는 현재 후보와 이전 주간호 최대 네 호의 제목·도입부에서
공통 용어를 찾아 중복 검토용 단서를 건넵니다. 같은 결함이라는 판정이나 이번 기사의 사실 근거로 쓸 수 없습니다.

## 출력 계약 검증과 수선

[editor-output-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-output-contract.js)가 이 layer의 본체입니다.

`validateEditorOutputContract`가 다음 항목을 **순서대로** 강제합니다.

- issue title 보정 — 제목에 날짜가 들어 있고 한국어 표시값을 갖췄는지 봅니다. 하나라도 어긋나면
  canonical title로 되돌립니다. 제목은 LLM이 매 실행 새로 쓰는 값이라, 이렇게 하지 않으면 발행 직전
  localization 검사가 hard fail로 발행을 막습니다. (#1106)
- `summary` 누락
- briefing 3개
- section 개수([[config-driven-policy]]의 `articlePolicy` 범위)
- public_article
- 원문 식별자 표기 — 같은 기사의 사실·출처 제목에 있는 모델명·버전의 하이픈·슬래시가
  공개 산문에서 공백으로 바뀌면 `sections.identifier_notation` 오류로 제한된 LLM 수리를
  시도합니다. 원문에도 공백 표기가 있거나 산문에 원문 표기가 남으면 차단하지 않습니다.
  semantic repair와 public article judge 수리 결과는 수리 전 근거 표기로 다시 검사하며,
  기사 순서가 바뀌어도 정체성으로 근거를 연결합니다. 정규화가 보충한 사실도 포함합니다.
  공개 자막과 출처 라벨은 산문과 따로 검사하며 fact claim의 공백 표기는 예외 근거가 아닙니다.
  검사기가 공개 문장을 직접 치환하지 않습니다.
- article_sections
- HAL Signal Capsule
- field hygiene
- claim binding
- article policy(primary bucket 최소 개수, 금지 bucket)
- blocked context
- 선택 밖 group 선언 제거 — `publish_mode`와 무관하게 항상 돌아야 해서 coverage 검증보다 앞입니다. (#918)
- 선택 그룹 coverage
- sources 없는 section 차단

순서가 중요합니다. public_article 검증이 article_sections보다 먼저이고, title 보정과 `summary` 검사는
briefing보다 앞입니다.

`repairEditorOutputContract`는 `EditorSemanticValidationError`가 나면 수선을 시도합니다. 순서는 이렇습니다.

1. 먼저 field별로 코드가 결정론적으로 고쳐 봅니다
   (`deterministicallyRepairEditorSchema`, `deterministicallyBackfillFactClaims`).
2. 고칠 수 있는 오류가 남으면 LLM `repairFn`에 넘깁니다. 수선 불가 판정이나 지원하지 않는 기사 계약 표식은 여기서 중단합니다.
3. 단 LLM에게 넘길 때도 article-preserving patch 계약을 겁니다
   ([[generator-repair]]의 `checkRepairPatchContract`). 이 계약이 기사 정체성과 출처의 변경을 막습니다.

`reconcileFactClaimEvidence`는 빠졌거나 풀리지 않은 `evidence_id`를 후보 자신의 allowed evidence로
다시 묶어 줍니다. 단 strict 오라클(claim binding 검증)이 확인해 줄 때만 그렇게 합니다.
확인에 실패하면 fail-closed로 둡니다. 즉 확실하지 않으면 통과시키지 않고 막습니다([[glossary]]).

## section 조립

[editor-section-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-section-builders.js)가 canonical
`article_sections.*`와 story public article을 기존 필드에서 코드로 조립합니다.
`strictArticleSections`, `buildArticleSectionsFromSectionFields`, `completeStoryPublicArticle` 등이 그 함수들입니다.

여기서 새 사실을 만들지 않는다는 점이 중요합니다. 출처 범위 안에서만 채웁니다.

## weekly 중복 병합

[weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)는 weekly 중복 기사를 병합하는 LLM 계약입니다(#489).
`buildWeeklyMergeResolver`가 `callLlmJson`을 묶어 append, merge, reject 중 하나를 결정해 돌려줍니다.
merge할 때는 source evidence를 보존합니다. [[weekly-newsletter-model]] 참조.

## 주간 인트로 레터

[intro-letter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/intro-letter.js)가 주간호 맨 앞에 붙는 에디터 레터를
별도의 소형 LLM 호출로 받습니다(#853의 T10). `buildIntroLetterGenerator`가 호출을 묶고,
`resolveIntroLetter`가 채택 여부를 정합니다.

입력을 최종 기사의 공개 headline·lead·takeaway로만 제한하는 것이 핵심입니다. 내부 검토 필드나
원시 근거는 넘기지 않습니다. 기사들을 묶어 소개하는 연결 문장은 써도 되지만, lead·takeaway 문장을
그대로 옮기지 말라고 지시합니다. 같은 문장이 "이번 주 핵심" 상자와 본문에 이미 나오기 때문입니다.

채택은 두 단계입니다.

1. `lintIntroLetter`(결정론 게이트): 길이와 문장 수 범위, 기사 누락(`uncovered_article`),
   공개 입력에 없는 기술 식별자(`ghost_token`), 내부 산문 누출(`prose_leakage`)을 검사합니다.
   문장이 사실인지는 이 게이트가 판정하지 않습니다.
2. 사실 확인(`intro_letter_review` 단계, factcheck model group): `buildIntroLetterReviewer`가 같은 공개
   입력과 레터를 보내 문장마다 근거를 묻습니다. 기사에 없는 사실·수치, 상태를 바꾼 표현(제안을
   병합·배포로), 조건을 뺀 확정 표현, 근거 없는 공통 추세, 사내 성과가 하나라도 있으면 거부합니다.
   `supported`가 정확히 true이고 근거 없는 문장이 없을 때만 통과이고, 검토자가 없거나 오류·형식
   위반이면 통과시키지 않습니다(확인하지 못한 문장은 내보내지 않음).

생성 지시문은 게이트와 같은 상수에서 가져온 상한(2~5문장, 공백 포함 700자)을 명시하고, 기사가 많으면
성격이 같은 기사를 한 문장에 묶도록 지시합니다. 상한을 알려 주지 않던 때에는 기사 8건인 W42 재생성에서
모델이 기사마다 문장을 써 1230자·835자로 게이트를 넘었습니다(PR #1314).

둘 중 하나라도 실패하면 1회 재생성하고, 그래도 실패하면 기존 결정론 문장(`weeklySummaryText`)으로
떨어집니다. 재생성 호출에는 직전 응답이 버려진 이유(게이트 실패 항목이나 사실 확인이 거부한 문장)를
`previous_attempt_problems`로 넘깁니다. 저장 레터의 무효화 사유는 기사 세트가 바뀌어 생긴 것이라 넘기지
않습니다. 그래서 레터 판정이 발행을 막지는 않습니다. 저장된 레터는 공개 입력 지문
(`intro_letter_source_hash`)이 같으면 사실 확인을 다시 부르지 않고 재사용합니다. 예전에는 공개 문장을
글자 그대로 옮긴 문장만 허용해 소개 문장이 전부 막혔고, 레터가 거의 매주 fallback했습니다.

## 공유 helper

[editor-contract-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-contract-helpers.js)에 공용 도구가 모여 있습니다.
`EditorSemanticValidationError`, `semanticError`, 후보 인덱싱(`buildCandidateIndex`, `candidateForSection`),
`sectionPolicyMetadata` 등입니다.

## 이 layer가 왜 이렇게 방어적인가

editor는 LLM의 변덕과 schema 호환성 문제에 민감합니다. 그 사실이 코드 모양에 드러나 있습니다.

- 출력 검증이 다수의 hard blocker를 fail-closed로 둡니다.
- 수선 가능한 필드와 오류에만 제한된 재시도를 허용합니다.
- 그 재수선조차 patch 계약으로 제약합니다.

editor schema가 특정 모델만 수용하는 호환성 문제는 [[reason-codes-and-failure-modes]]와
[[quality-gate-llm-handoff]]에 정리돼 있습니다.
결정과 발행 흐름의 전체 맥락은 [[pipeline]], [[deterministic-selection-vs-llm]],
[[publish-safety-contract]]를 보세요.

## 구성 파일

- [decision-context.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/decision-context.js) — 편집 판단을 도울 이전 보도와 원문 발췌의 한계를 요약합니다.

- [editor-contract-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-contract-helpers.js)
- [editor-output-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-output-contract.js)
- [editor-section-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-section-builders.js)
- [intro-letter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/intro-letter.js)
- [identifier-notation-validation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/identifier-notation-validation.js)
- [weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)

---
**출처(repo 원본):** [src/generator/editor/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/editor/) · [src/generator/publish/orchestrator-editor-stage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-editor-stage.js)  
*마지막 갱신: 2026-12-15*
