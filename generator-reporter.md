# src/generator/reporter

## 무엇을 하는 곳인가

**기사의 재료를 채워 본문을 만드는 곳**입니다. LLM reporter가 일하는 layer입니다.

[[generator-select]]가 만든 압축본에 원문을 읽은 결과를 연결하고 기사 작성에 쓸 자료와 제약을 준비합니다.
최종 초안은 [[generator-publish]]의 편집 단계가 요청하고 [[generator-editor]]가 계약을 검사합니다.

## 핵심 파일

### article section의 key 계약

[article-section-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-section-contract.js)가 article section의
canonical key 계약을 정합니다. 즉 어떤 항목이 반드시 있어야 하는지 정하는 곳입니다.

- 필수 key — `verified_facts`, `background_context`, `hal_driver_impact`, `action_items`, `team_share_points`
- 선택 key — `known_limitations`, `watch_items`, `do_not_claim`

예전에 쓰던 평면 prose 필드는 제거됐습니다([[generator-editor]] 참고).

### 출처 연결 정책

[source-binding-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/source-binding-policy.js)가 출처 연결 규칙을 정의합니다.
담고 있는 것은 다음과 같습니다.

- claim type(주장의 종류) — `fact`, `inference`, `recommendation`, `risk_note`, `limitation`
- HAL impact level enum
- overclaim risk — 근거보다 세게 말할 위험도
- direct-HAL 표현을 거르는 가드레일 정규식
- `blocked`, `failed`, `skipped`, `unsupported` 상태인 linked evidence는 사실의 근거로 쓰지 못하게 막는 규칙

### 원문을 어디까지 읽었나

[원문 읽기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-source-reader.js)는 [후속 조사](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/event-research.js)에서 정한
호환성 시험 태그·모듈, 플랫폼 API 변경 자료 등 허용된 링크를 후보당 최대 다섯 개까지 추가로 확인합니다.
읽은 문서는 근거 ID와 역할, 리비전, 발췌 여부를 기록하고 실패한 요청은 별도로 남깁니다.
[원문 확인 기록](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/primary-reading-provenance.js)으로 확인한 버전과 출처를 추적합니다.
접근하지 못한 연결 문서나 실행하지 않은 테스트 결과를 확인된 사실로 쓸 수 없습니다.

### 배경 설명과 기사 field 조립

[article-field-builder.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-field-builder.js)와
[background-context.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/background-context.js)가 함께 일합니다.
capsule의 메타데이터에서 고정된 background context를 코드로 만들고, 기사 field를 조립합니다.
LLM 없이 하는 일이라 결과가 늘 같습니다.
그리고 HTML 조각이나 version table dump 같은 원자료 찌꺼기를 본문에서 걸러냅니다.

### LLM 프롬프트 가드레일

[newsletter-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/newsletter-prompts.js)는 LLM에게 넘기는 프롬프트 안의
제약 문구를 담습니다. linked-evidence, source-extraction, section 계약이 여기에 들어갑니다.
출처가 뒷받침하는 사실과 추론을 반드시 나눠 쓰게 강제합니다.

patch 시리즈 규칙(`seriesContextPrompt`)도 여기 있습니다. capsule에 `series_context`가 있으면 그 후보는
시리즈의 조각 하나이니, 확인된 범위는 그 조각으로 두고 어느 시리즈에 속했는지만 밝히라는 규칙입니다.
시리즈 이름은 제출자가 붙인 문자열일 뿐이라 확인된 사실로 쓰지 못하게 합니다. 조각 하나를 시리즈
전체로 소개한 기사가 실제로 발행된 적이 있어서 생겼습니다([[shared-collect]]).

이 규칙은 네 단계의 system prompt에만 들어갑니다
([orchestrator-stage-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-stage-prompts.js)).

- editorial plan
- reporter
- editor
- editor completion(빠진 기사를 채우는 단계)

repair patch 프롬프트와 주간 병합(weekly-merge)에는 없습니다. Story Contract v2에서는 repair가 본문
블록을 다시 쓸 수 있으므로, 조각을 시리즈 전체로 서술하는 증상이 다시 나오면 그 기사가 repair나 주간
병합을 거쳤는지부터 확인합니다.

public-article judge 프롬프트에는 desk-review 축 4개가 들어 있습니다.

- `desk_target_explanation` — 대상 기술을 설명했는가
- `desk_layer_distinction` — 레이어를 구분했는가(HAL/framework/kernel/V4L2/sensor/ISP/toolchain/trend)
- `desk_source_limitations` — 출처의 한계를 보존했는가
- `desk_subject_attribution` — 주체를 제대로 귀속했는가

이 네 축은 **참고용(advisory)이라 발행을 막지 않습니다**(severity P3). 판단할 근거가 부족하면 보수적으로
통과시킵니다(#725). judge와 repair를 어디서 불러 쓰는지는 [[generator-publish]]를 보세요.

### 서사형 본문(body_markdown) 검사기

[public-body-markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-body-markdown.js)는 기사 본문을
문단 배열이 아니라 **markdown 문자열 하나**로 받는 방식을 담당하는 모듈입니다. 파싱·정규화·lint를
한곳에 모아 둡니다.

허용하는 문법이 아주 좁습니다. `### `로 시작하는 소제목 줄과 평문 문단 줄만 통과합니다.
금지 패턴에 안 걸려도 markdown 활성 문자 7개(백틱, `*`, `[`, `]`, `<`, `~`, `|`)가 남아 있으면
거부합니다. 이 마감 규칙이 있어야 미리 열거하지 못한 문법까지 자동으로 막힙니다.
`>`는 이 7개에 들어 있지 않습니다. 줄 맨 앞의 `>`는 인용문(blockquote) 규칙이 따로 막고, 줄 중간의
`>`는 `10->8` 같은 카메라 산문 표기라서 허용합니다. 7개 목록의 정본은 `BODY_MARKDOWN_ACTIVE_CHARACTERS`
상수 하나이고, 프롬프트도 이 상수로 만든 규칙 문장을 그대로 인용합니다.
`_`만은 허용합니다 — `__u32`, `v4l2_subdev_format` 같은 커널 uAPI 식별자에 쓰이기 때문입니다.

정규화는 기존 경로(`compactText`/`normalizeStringArray`)를 절대 쓰지 않습니다. `compactText`는
개행을 지워 문단 경계를 부수고, `normalizeStringArray`는 대소문자만 다른 같은 소제목을 조용히
버립니다. 둘 다 이 방식에서는 내용을 왜곡합니다.

정규화가 한 가지 모델 습성을 흡수합니다. JSON 모드의 editor 모델이 문자열 안의 줄바꿈을 역슬래시와
`n` 두 글자로 이중 이스케이프해 돌려준 적이 있습니다(2026-09-26 첫 v2 실전 실행, PR #1176). 그러면
본문 전체가 문단 하나로 세어져 `insufficient_public_body_paragraphs`로 발행이 막힙니다.
`normalizeBodyMarkdown`은 **실제 개행이 하나도 없는 본문에서만** 그 두 글자 표기를 줄바꿈으로 읽습니다.
실제 개행이 있는 본문에서는 `dir\new`처럼 산문일 수 있어 건드리지 않습니다. 같은 요구를 프롬프트도
`BODY_MARKDOWN_LINE_BREAK_RULE` 상수 하나로 말합니다(editor 본문 규칙과 주간 병합 규칙이 공유).

본문 검증과 렌더링의 역할은 다음과 같습니다.

- 계약 검증 [public-article-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-article-contract.js)가
  `normalizeBodyMarkdown`으로 본문을 정본 값으로 정규화하고, `lintBodyMarkdown`이 낸 문제를 그대로
  계약 위반 목록에 올립니다. 다만 editor 계약 검증은 그중 텍스트 수정으로 고칠 수 있는 위반 때문에
  초안 전체를 실패시키지 않습니다. 그런 위반은 품질 리포트가 감점으로 바꿔 repair로 넘깁니다
  ([[generator-quality]]).
- 렌더 [newsletter-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-renderer.js)가 `parseBodyBlocks`로
  본문을 소제목과 문단으로 나눕니다([[generator-render]]).
  [reader-guides.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/reader-guides.js)는 검사를 거친 평문 문단 중
  `버전 비교`와 `실무 체크리스트` 또는 영문 대응 소제목 아래의 내용을 묶습니다.
  비교 표는 열 이름 한 줄과 데이터 두 줄 이상이 필요합니다. 가운데점으로 나눈 열이 2~4개로 일정해야 하며
  빈 칸을 허용하지 않습니다. 체크리스트에는 적어도 한 항목이 필요합니다.

본문 게이트의 정본이 어디인지는 기사마다 story contract 버전이 정합니다. 계약 검증이
`usesBodyMarkdown`(버전 2 이상)으로 갈라지기 때문입니다. 버전 2 기사는 `lintBodyMarkdown`이 막고,
버전 1 기사는 기존 `body_paragraphs` 개수 검사가 막습니다. 두 경로는 지금도 공존합니다.
(#845, #848)

새 기사 생산자는 `story-v2`와 숫자 버전 `2`를 사용합니다. v1 분기는 과거 발행본의
재검증과 렌더링을 위해 유지합니다. 운영 계약은
[NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)의 Story Contract v2 절에 있습니다.

### weekly 정체성

[weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js)는 ISO-week identity, week 경계,
public route, weekly metadata shape을 유도하는 순수 모듈입니다. [[weekly-newsletter-model]] 참고.

LLM 클라이언트는 [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)와 `src/shared/llm/providers/`에 있습니다
([[shared]], [[llm-provider-operation]]).

관련: [[pipeline]], [[generator-select]], [[generator-editor]], [[generator-quality]], [[config-driven-policy]].

## 구성 파일

- [event-research.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/event-research.js) — 후속 조사 대상과 읽은 근거·누락된 문서의 목록을 만듭니다.
- [reader-guides.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/reader-guides.js) — 버전 비교와 실무 체크리스트의 문단 형식을 정합니다.

- [archive-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/archive-policy.js)
- [article-anchor.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-anchor.js)
- [article-exposure-history.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-exposure-history.js)
- [published-article-urls.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/published-article-urls.js)
- [article-field-builder.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-field-builder.js)
- [article-section-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-section-contract.js)
- [article-structure-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-structure-summary.js)
- [background-context.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/background-context.js)
- [decision-metadata.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/decision-metadata.js)
- [editor-publication-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/editor-publication-policy.js)
- [editorial-decision-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/editorial-decision-summary.js)
- [fact-check-repair.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/fact-check-repair.js)
- [hal-impact-classifier.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/hal-impact-classifier.js)
- [hal-signal-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/hal-signal-quality.js)
- [headline-render-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/headline-render-reconciliation.js)
- [homepage-headline.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/homepage-headline.js)
- [news-summary-cache.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/news-summary-cache.js)
- [newsletter-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/newsletter-prompts.js)
- [public-article-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-article-contract.js)
- [public-body-markdown.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-body-markdown.js)
- [public-prose-leakage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-prose-leakage.js)
- [source-binding-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/source-binding-policy.js)
- [source-fact-bundle.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/source-fact-bundle.js)
- [validation-targets.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/validation-targets.js)
- [weekly-article-limits.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-article-limits.js)
- [weekly-duplicate-merge.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-duplicate-merge.js)
- [weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js)

- [article-source-reader.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-source-reader.js) — 선정 후 원문 본문과 연결된 패치 근거를 제한된 범위로 읽어 작성·검증 입력에 전달합니다. AOSP·ChromeOS Gerrit 변경 주소는 HTML 대신 아래 `gerrit-source-reader.js`로 읽습니다. seed 출처가 붙은 후보는 다시 읽지 않지만(#1246), `gerrit_commit_sha`로 리비전이 고정된 Gerrit 변경은 예외로 patch를 읽습니다. 같은 공식 REST의 같은 리비전이라 seed provenance가 바뀌지 않고, 막으면 seed로 들어온 변경만 diff 없이 기사가 쓰입니다(PR #1357).
- [primary-reading-provenance.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/primary-reading-provenance.js) — 기사의 `source_verification_notes`에 적힌 1차 원문 참조를 실제로 끝까지 읽은 문서(`article_source_reading`)와 대조해, 같은 URL·evidence id일 때만 `Source URL`·`Evidence ID` 표기를 붙입니다. linked evidence는 여기서 확정하지 않습니다. reporter 정규화(`orchestrator-reporter-normalize.js`)가 씁니다.
- [technical-briefing-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/technical-briefing-contract.js) — 버그 수정·설계 제안 기사의 공개 기술 브리핑 기준(발생 조건, 수정 원리, 적용 범위, 관찰 대상, 반영 상태)을 프롬프트 문단으로 제공합니다. 키워드 개수가 아니라 의미로 판정한다는 기준이며, 작성 프롬프트(`newsletter-prompts.js`)와 원문 검수가 같은 문단을 씁니다.
- [gerrit-source-reader.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/gerrit-source-reader.js) — Gerrit 변경의 공식 REST metadata와 revision별 patch를 읽습니다. change 번호·project·수집 당시 commit sha가 맞지 않으면 읽지 않고 `unavailable`로 남깁니다. metadata와 patch 합계가 64,000자를 넘을 때도 `unavailable`이며, 일부만 잘라 근거로 쓰지 않습니다.

- [readable-prose-prompt.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/readable-prose-prompt.js) — 한국어 작성·수선과 영어 번역 프롬프트가 함께 쓰는 가독성 지침 문단입니다. 핵심 변경을 앞에 두고, 짧은 문단과 첫 등장 용어 풀이를 요구합니다(#1332).
- [korean-prose-style-prompt.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/korean-prose-style-prompt.js) — 한국어 공개 기사의 말투 지침과 문체 예시를 쓰기 단계(reporter·editor·completion·repair) 프롬프트에만 넣습니다. 판정·fact-check 프롬프트와 영어 번역에는 넣지 않습니다(#1380).
- [translated-technical-terms.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/translated-technical-terms.js) — 영어 번역문에서 누출 검사가 걸린 용어가 한국어 원문 대응어(예: 폴백 → fallback)를 옮긴 카메라 기술 용어인지 판정합니다. 번역 검사와 `validate:public`이 같은 판정을 씁니다.

---
**출처(repo 원본):** [src/generator/reporter/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/reporter/) · [src/generator/publish/orchestrator-stage-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-stage-prompts.js) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/shared/llm/llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js) · [src/generator/render/newsletter-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-renderer.js)  
*마지막 갱신: 2026-12-15*
