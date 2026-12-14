# docs/NEWSROOM_WORKFLOW.md

## 이 문서는 무엇인가

[docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)는 **뉴스레터가 만들어지는 전 과정을 적어 둔 운영 설명서**입니다.
뉴스 후보를 모으는 일부터 검토용 PR을 내는 일까지, 각 단계를 누가 맡는지 정리합니다.

단계 순서는 이렇습니다. 후보 수집 → 코드가 기사감 선정 → LLM reporter/editor/fact-checker → 산출물 작성 → 검토용 PR.

정책 블록 외의 운영 설명은 수동으로 관리합니다. 과거에 어긋났던 fact-checker 기본값은
현재 문서의 모델 조합 표와 본문에서 모두 코드와 일치합니다. 모델 설정을 바꿀 때는
[runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)와 함께 확인하세요.

용어가 낯설면 [[glossary]]를 보세요. 단계별 자세한 흐름은 [[pipeline]], provider 운영 세부는
[[llm-provider-operation]]을 함께 봅니다.

## 누가 무엇을 맡는가

문서는 각 단계를 사람 편집국의 역할(role)에 빗대어 나눕니다.

- **collector** — `src/shared/data/news-sources.json`을 읽어 candidate를 모읍니다.
- **deterministic selector** — main article 후보를 정합니다. **이 결정은 LLM이 아니라 코드가 합니다.**
  ([[deterministic-selection-vs-llm]])
- **reporter / editor / fact-checker** — 글을 쓰고 사실을 확인합니다. 기본은 Gemini입니다.
- **artifact writer** — 결과 파일을 씁니다.
- **validator** — 안전한지 검사합니다.

**어떤 단계도 `main`에 자동 발행하지 않습니다.** 사람이 merge하는 것이 곧 발행입니다.
([[review-pr-publish-flow]])

## 품질 게이트

판정을 둘로 나눠 맡깁니다.

- **안전 검사만 코드가 결정론적으로 합니다**(같은 입력이면 늘 같은 결과).
- **글이 쓸 만한지에 대한 품질 판정은 fact-checker(LLM)에게 맡깁니다.** ([[quality-gate-llm-handoff]])

발행을 막는 방식도 두 가지입니다.

- **hard fail(즉시 차단)** — 점수가 높아도 publish-ready를 막습니다. 해당하는 경우는
  source 없음, source_gap, must_fix, duplicate URL, dated evidence 누락 등입니다.
- **soft deduction(감점)** — 막지 않고 개선 권고로 보고만 합니다.

게이트를 못 넘으면 재시도합니다. 단 뉴스레터 전체를 다시 만들지 않고, **실패한 section만 repair 또는
replace**합니다. 횟수는 `NEWSROOM_MAX_QUALITY_RETRIES`와 `NEWSROOM_MAX_SECTION_REPAIRS`로 제한합니다.

## 모델과 추론 예산

단계별 기본 모델, 대체 순서, 오류별 대응, 추론 예산의 변환 규칙은 [[llm-provider-operation]]에 모았습니다.
[워크플로 03](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)은 예약 실행 때도 일부 단계의
모델과 추론 예산을 저장소 변수로 전달합니다. 전역 모델은 수동 입력이 있을 때 우선합니다.

비용을 조사할 때는 요청한 예산과 실제로 적용된 설정을 구분합니다.
[Gemini 요청 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js)는 3.x 모델에서
추론 예산을 `thinkingLevel`로 변환합니다. 요청 예산 0도 실제 호출에서는 `LOW`입니다.

## 비용 리포트

cost report는 특정 provider에 매이지 않습니다(provider-neutral).
`.tmp/newsroom-cost-report.json`과 `cost-report.md`에 남기는 내용은 다음과 같습니다.

- stage/model/attempt별 토큰과 estimated cost.
- `pro_model` audit marker. 정상 run에서는 **항상 `false`**입니다.

`NEWSROOM_WARN_COST_USD`와 `NEWSROOM_MAX_COST_USD`는 **warning 기준일 뿐**입니다.
넘어도 workflow를 실패시키지 않고, publish 판정도 바꾸지 않습니다.

기본값은 warn `0.5` / max `0.7`이고, 정본은 코드 한 곳(`DEFAULT_RUNTIME_CONFIG`,
[runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js))입니다. 워크플로는 이 값을 하드코딩하지 않습니다 —
repository variable이 없으면 빈 문자열을 넘겨 코드 기본값이 그대로 적용됩니다.

## GitHub Actions 구성

예약 시각과 단계별 실행 조건은 [[github-workflows]]에서 관리합니다.
00이 01 수집, 02 출처 보강, 03 한국어 검토 PR 생성을 순서대로 호출합니다.
01에는 자체 예약이 없습니다. 한국어 호가 병합되면 04가 영문판 검토 PR을 따로 만듭니다.

`GEMINI_API_KEY`는 Secrets에서만 읽고 log/artifact/PR body 어디에도 출력하지 않습니다. ([[github-workflows]])

이 구조는 daily에서 weekly로 바뀌면서(#574), 파일명이 domain-first numbering으로 바뀌면서(#669) 지금 모습이 됐습니다.

## 정책 수치는 이 문서가 정본이 아니다

article count, bucket, selection window, hard-fail 같은 **정책 수치의 정본은
`src/shared/config/newsletter-policy.json`**입니다. 이 문서 안의 정책 블록은 그 JSON에서 만들어 낸
생성물입니다. ([[config-driven-policy]], [[newsletter-policy-json]])

## 코드가 정본이다

값이 문서와 코드에서 다르면 **코드가 정본**입니다. 정본은
`src/shared/common/runtime-config.js`의 `DEFAULT_RUNTIME_CONFIG`입니다.

이 규칙은 계속 유효합니다. 이 문서는 정책 블록(`<!-- NEWSLETTER_POLICY:BEGIN -->` ~ `END`)만
`newsletter-policy.json`에서 자동 생성되고, **나머지 값은 손으로 적은 사본**이기 때문입니다.
코드가 바뀌면 사본은 다시 어긋날 수 있습니다.

### 2026-07-16에 정정된 어긋남 (이력)

아래 표는 정정 당시의 값입니다. 현행 설정은 [[llm-provider-operation]]에서 확인하세요.

이 문서는 #574(weekly 전환, 2026-06-20) 이후 오래 어긋나 있었고, 더 나쁘게는 **문서가 자기 자신과도
모순**이었습니다. 같은 값을 두 곳에서 다르게 적었고, "값은 코드 기본값과 동일합니다"라고 보증하는
주석 아래에 틀린 값이 있었습니다.

원본을 코드에 맞춰 정정했습니다(값 6종 + 스케줄 구조). 정정된 내용은 다음과 같습니다.

| 항목 | 정정 전 문서 | 코드의 값 (정정 후) |
| --- | --- | --- |
| thinking budget reporter | `0` | `512` |
| thinking budget repair | 산문 `0` / 블록 `1024` | `1024` |
| thinking budget factcheck | 산문 `1024` / 블록 `2048` | `2048` |
| thinking budget judge | 산문 `1024` / 블록 `512` | `1024` |
| editor temperature | `0.55` | `0.4` |
| `NEWSROOM_WARN_COST_USD` | `0.15` | `0.2` |
| `NEWSROOM_MAX_COST_USD` | `0.25` | `0.35` |
| 기본 fallback | `gemini-2.5-flash-lite` 하나 | `gemini-2.5-flash` → `gemini-2.5-flash-lite` |
| `NEWSROOM_REPAIR_MODEL` 예시 | `gemini-2.5-flash` | `gemini-3.5-flash` |
| schedule entrypoint | Stage 1(01) | **00 orchestrator**(cron은 00에만 존재) |

> **이후 변경(2026-07-31):** 위 표의 비용 두 줄은 그 뒤 다시 바뀌었습니다. 임계값은
> warn `0.5` / max `0.7`로 재보정됐고, 워크플로가 하드코딩 폴백 대신 빈 문자열을 넘기게
> 되면서 **코드 기본값이 유일한 정본**이 됐습니다. 그 전까지는 워크플로의 daily 시절
> 폴백 리터럴(`0.15`/`0.25`)이 코드 기본값을 항상 이겨, 표의 "코드의 값" 정정이
> 프로덕션에 적용되지 못하고 있었습니다. 현재 값은 언제나 `runtime-config.js`의
> `DEFAULT_RUNTIME_CONFIG`를 보세요(PR #829).

특히 `NEWSROOM_REPAIR_MODEL` 예시는 위험했습니다. 그대로 붙여 쓰면 repair가 깨집니다.
`gemini-2.5-flash`는 nested section schema를 serving 단계에서 HTTP 400으로 거부하기 때문입니다.
같은 문서의 model routing 표와 `Cost Report` 절은 이미 `gemini-3.5-flash`라고 적고 있었습니다.

> 원본 표의 `NEWSROOM_EDITOR_MODEL=gemini-2.5-flash` 행은 설정 우선순위를 보여 주는 예시입니다.
> 그 모델이 현재 편집 스키마를 수용한다는 뜻은 아닙니다.

---
**출처(repo 원본):** [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [.github/workflows/newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml) · [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml) · [src/shared/llm/providers/gemini-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js) · [src/shared/llm/model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)  
*마지막 갱신: 2026-12-15*
