# src/generator/editor

## 무엇을 하는 곳인가

LLM이 쓴 **초안을 검사하고 고치는 곳**입니다. [[generator-reporter]]가 만든 editor 초안을 받아
출력 계약(정해진 모양대로 나왔는지)을 검증하고, 어긋난 곳을 수선하고, weekly 중복 기사를 병합하고,
section을 조립합니다.

이름과 달리 **이 디렉터리에는 editor 초안을 생성하는 LLM 호출 진입점이 없습니다.**
초안이 만들어진 *뒤*를 검증·수선하는 코드만 모여 있습니다.

> 주의: CLAUDE.md의 "editor stage" 서술과 달리, LLM 클라이언트 호출은 reporter/orchestrator 쪽에 있습니다.
> 여기서는 그 결과물을 받아 처리할 뿐입니다.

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
2. 그래도 안 되면 LLM `repairFn`에게 넘깁니다.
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

입력을 최종 기사의 headline과 lead로만 제한하는 것이 핵심입니다. 그래서 레터가 본문에 없는
사실을 새로 만들 여지가 줄어듭니다.

`lintIntroLetter`는 결정론 게이트입니다. 길이와 문장 수 범위, 기사 누락(`uncovered_article`),
허용 어휘 밖 token(`ghost_token`), 내부 산문 누출(`prose_leakage`)을 검사하고
`{ ok, issues }`를 돌려줍니다. 게이트가 막으면 기존 결정론 문장(`weeklySummaryText`)으로
떨어지므로, 게이트 판정이 발행을 막지는 않습니다. 다만 LLM 호출 실패만 try/catch로 감싸여
있어서, lint 자체가 예외를 던지면 그 예외는 주간 산출물을 쓰기 전에 전파됩니다.

## 공유 helper

[editor-contract-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-contract-helpers.js)에 공용 도구가 모여 있습니다.
`EditorSemanticValidationError`, `semanticError`, 후보 인덱싱(`buildCandidateIndex`, `candidateForSection`),
`sectionPolicyMetadata` 등입니다.

## 이 layer가 왜 이렇게 방어적인가

editor는 LLM의 변덕과 schema 호환성 문제에 민감합니다. 그 사실이 코드 모양에 드러나 있습니다.

- 출력 검증이 다수의 hard blocker를 fail-closed로 둡니다.
- 코드 수선이 막히면 곧장 LLM 재수선에 의존합니다.
- 그 재수선조차 patch 계약으로 제약합니다.

editor schema가 특정 모델만 수용하는 호환성 문제는 [[reason-codes-and-failure-modes]]와
[[quality-gate-llm-handoff]]에 정리돼 있습니다.
결정과 발행 흐름의 전체 맥락은 [[pipeline]], [[deterministic-selection-vs-llm]],
[[publish-safety-contract]]를 보세요.

## 구성 파일

- [editor-contract-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-contract-helpers.js)
- [editor-output-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-output-contract.js)
- [editor-section-builders.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/editor-section-builders.js)
- [intro-letter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/intro-letter.js)
- [identifier-notation-validation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/identifier-notation-validation.js)
- [weekly-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/weekly-merge.js)

---
**출처(repo 원본):** [src/generator/editor/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/editor/)  
*마지막 갱신: 2026-10-06*
