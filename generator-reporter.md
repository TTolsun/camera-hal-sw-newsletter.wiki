# src/generator/reporter

## 무엇을 하는 곳인가

**기사의 재료를 채워 본문을 만드는 곳**입니다. LLM reporter가 일하는 layer입니다.

앞 단계인 [select](deterministic-selection-vs-llm)가 고른 후보를 압축본(article capsule) 형태로 받습니다.
그것을 바탕으로 기사 본문을 빌드합니다. LLM이 채우지 못한 자리는 코드가 결정론적으로(같은 입력이면
늘 같은 결과가 나오게) 대신 채웁니다([[glossary]]).

맡은 책임은 다섯 가지입니다. 기사 빌드, 출처 연결(source binding) 정책, article section 계약,
background context, weekly newsletter 빌드입니다.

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
실제 개행이 있는 본문에서는 `C:\new`처럼 산문일 수 있어 건드리지 않습니다. 같은 요구를 프롬프트도
`BODY_MARKDOWN_LINE_BREAK_RULE` 상수 하나로 말합니다(editor 본문 규칙과 주간 병합 규칙이 공유).

이 모듈은 지금 배선돼 있습니다. 두 곳이 씁니다.

- 계약 검증 [public-article-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/public-article-contract.js)가
  `normalizeBodyMarkdown`으로 본문을 정본 값으로 정규화하고, `lintBodyMarkdown`이 낸 문제를 그대로
  계약 위반 목록에 올립니다. 다만 editor 계약 검증은 그중 텍스트 수정으로 고칠 수 있는 위반 때문에
  초안 전체를 실패시키지 않습니다. 그런 위반은 품질 리포트가 감점으로 바꿔 repair로 넘깁니다
  ([[generator-quality]]).
- 렌더 [newsletter-renderer.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/newsletter-renderer.js)가 `parseBodyBlocks`로
  본문을 소제목 블록과 문단 블록으로 갈라 HTML을 찍습니다([[generator-render]]).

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

## 주의: CLAUDE.md 서술과 다른 점

CLAUDE.md는 LLM client와 provider가 reporter 아래에 있다고 적습니다.
하지만 **실제 코드에는 `src/generator/reporter/providers/`가 없습니다.**
그것들은 [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)와 `src/shared/llm/providers/`에 있습니다
([[shared]], [[llm-provider-operation]]). reporter는 이 client를 가져다 쓰는 쪽입니다.

관련: [[pipeline]], [[generator-select]], [[generator-editor]], [[generator-quality]], [[config-driven-policy]].

## 구성 파일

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

---
**출처(repo 원본):** [src/generator/reporter/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/) · [src/generator/publish/orchestrator-stage-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-stage-prompts.js) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)  
*마지막 갱신: 2026-10-26*
