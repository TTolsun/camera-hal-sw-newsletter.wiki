# LLM provider 운영

원래 이 파이프라인은 분류 작업에 글쓰기용 비싼 모델을 쓰고 있었습니다.

아무도 그렇게 정한 적이 없습니다.

단계 이름이 "editorial-plan"이었고, 라우팅 코드가 `/editor/`라는 부분 문자열을 보고 있었을
뿐입니다. 이름이 겹쳤다는 이유로, editorial-plan은 editor의 `gemini-3.5-flash`를
물려받았습니다.

이 페이지는 그런 일이 왜 생겼고, 지금은 무엇이 그걸 막고 있는지에 대한 이야기입니다.
**어떤 LLM을 어느 단계에 쓰고, 실패하면 어떻게 하는가**의 규칙이죠.

기본 provider는 `gemini`입니다
([src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)의
`DEFAULT_LLM_PROVIDER = 'gemini'`).

## 단계마다 쓰는 모델이 다릅니다

[runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)의 기본값입니다.
같은 모델을 여러 단계가 쓰더라도 각 단계의 환경변수는 별개입니다.

| 단계 | 기본 모델 |
| --- | --- |
| reporter | `gemini-3.8-flash` |
| editor | `gemini-3.8-flash` |
| factcheck | `gemini-3.8-flash` |
| repair | `gemini-3.8-flash` |
| editorialPlan | `gemini-3.5-flash-lite` |
| judge | `gemini-2.5-flash-lite` |
| sourceDiscovery | `gemini-2.5-flash-lite` |
| translate | `gemini-3.8-flash` |
| fallback | `gemini-3.5-flash-lite` → `gemini-2.5-flash-lite` |

[model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)의 `configuredModelsForGroup`은
기본 모델 뒤에 대체 모델을 붙이고, 먼저 나온 이름만 남깁니다.
예를 들어 기본 설정의 `editorialPlan`은 첫 대체 모델과 이름이 같습니다.
첫 호출에서 시간 초과가 나면 두 번째 대체 모델로 넘어갑니다. (#1410)

단계마다 하는 일이 다르니 붙는 모델도 다릅니다.
글을 쓰는 단계가 있고, 고르고 나누는 단계가 있습니다.

editorial-plan은 후자입니다. 글을 쓰는 단계가 아니라 **분류·판단 단계**죠.

## 그래서 editorial-plan을 떼어냈습니다

지금 editorial-plan은 자체 `editorialPlan` 그룹으로 라우팅됩니다.
조절 손잡이도 따로 있습니다(`NEWSROOM_EDITORIALPLAN_MODEL`).

처음에는 `model-policy`·`temperatureForStage`·`thinkingBudgetForStage` 세 함수에서
`/editor/`보다 먼저 editorial-plan을 구분하도록 고쳤습니다. 당시에는 이름을 해석하는 자리가
세 군데라서 모두 고쳐야 했습니다. (#700)

현재는 [stage-catalog.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/stage-catalog.js)가 단계별 정책을 명시합니다.
`EDITORIAL_PLAN` 정의는 model group을 `editorialPlan`으로, temperature와 thinking profile을
`judge`로 지정합니다. `model-policy`는 이미 정해진 group에 맞는 모델을 고르고,
provider는 profile을 실제 호출 설정으로 바꿉니다. label 문자열의 정규식 순서로 단계를 추론하지 않습니다.
현재 catalog 구조는 [[shared-llm]]에서 설명합니다.

temperature 0.20과 thinking budget 1024는 judge 수준을 그대로 씁니다.
분류·판단 단계니까요.

## 단계는 그룹을 빌려 씁니다

단계와 model group이 한 쌍으로 맞지는 않습니다.
모델은 그룹에서 빌리고, sampling은 그 단계가 하는 일에 맞춥니다.

- **수집 후보 1차 선별**(`candidate_triage`)은 editorialPlan 그룹 모델을 씁니다.
  분류·판단이라 temperature는 judge 수준이고, 목록이 길어 추론 예산을 0으로 요청합니다(#1258).
- **주간 중복 병합**(`weekly_merge`)은 reporter 그룹 모델을 씁니다.
  하지만 temperature는 judge 수준입니다. 덧붙일지·합칠지·버릴지를 판정하는 단계이기 때문입니다.
- **누락 기사 보충**(`editor.completion`)은 editor 그룹 모델을 씁니다.
  빠진 기사를 처음부터 쓰는 단계라 sampling은 이미 editor 쪽이었고, 그룹만 repair에 남아 있었습니다.
  두 그룹 기본 모델이 같아 기본 실행은 그대로입니다. `NEWSROOM_REPAIR_MODEL` override만 더는 이 단계에 닿지 않습니다.

주간 병합에는 교훈이 하나 있습니다.
호출부가 `temperature: 0`을 넘기고 있었는데, provider는 temperature를 단계의 sampling profile에서만 읽습니다.
그래서 실제로는 기본값 0.35로 돌고 있었습니다.
옵션을 넘겨도 읽는 곳이 없으면 아무 일도 일어나지 않습니다.
그래서 sampling은 호출부가 아니라 catalog 정의 한 곳에서만 정합니다(#979).

[gemini-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js)는 모델별로 추론 예산을 변환합니다.
3.x는 0도 `LOW`로 보냅니다. 따라서 `disabled` 단계에서도 추론 토큰이 생길 수 있습니다.
512 이하면 `LOW`, 2048 이하면 `MEDIUM`, 그보다 크면 `HIGH`입니다.
2.5 Flash-Lite는 0일 때 설정을 생략하고, 양수는 512~24576 범위로 맞춥니다.

## Pro 모델은 아예 들어올 수 없습니다

값이 새는 걸 막는 두 번째 방식은 더 셉니다. 문을 잠가버렸습니다.

Gemini Pro급 모델 이름은 실행 시점 검증이 차단합니다.
`validateRuntimeConfig`가 설정된 모든 모델을 `isGeminiProModel`로 검사합니다
([src/shared/llm/model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js), 정규식
`/^gemini-[\w.-]*pro\b/`). 하나라도 걸리면 에러를 던집니다.

예약 실행이든 수동 override든 **Pro 계열은 통과할 수 없습니다.**
과거에 Pro를 켜던 env key들도 이제 거부됩니다.

## 예약 실행에서 예상과 다른 모델이 보인다면

전역 모델을 지정하면 모든 단계가 그 모델을 씁니다. `LLM_MODEL`이 `GEMINI_MODEL`보다 우선합니다.
전역 지정이 없으면 해당 단계의 `NEWSROOM_*_MODEL`을 적용하고, 그 값도 비어 있으면 위 표를 따릅니다.

[워크플로 03](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)은
전역 provider·모델·대체 모델을 수동 실행 입력에서만 받습니다.
**예약 실행에서도** reporter·editor·factcheck·repair·judge의 모델과 추론 예산은
워크플로가 전달한 저장소 변수에 따라 달라질 수 있습니다.
[워크플로 04](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-04-translation-pr.yml)의 번역 모델은
자동 실행에서는 코드 기본값을 쓰고 수동 실행에서는 `translate_model`을 받습니다.

원인을 찾을 때는 `llmStageModelSources`로 설정이 어디서 왔는지 먼저 확인합니다.
그다음 [[shared-llm]]의 `model_routing`과 비용 기록을 대조합니다.
처음 선택한 모델과 재시도 끝에 성공한 모델은 다를 수 있습니다.

## provider 선택 범위

런타임이 받는 이름은 `gemini`와 `openapi`입니다.
[openapi-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/openapi-provider.js)는 예약된 구현으로,
실제 요청을 실행하면 `provider_not_implemented`로 실패합니다.

## provider 차이는 한곳에 가둡니다

provider마다 요청·응답 모양이 다릅니다. 그 차이는
[src/shared/adapters/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/adapters/llm/)의 adapter 안에만 갇혀 있습니다.

각 adapter는 raw 응답을 공용 도메인 모델로 정규화해서,
`llm-response-adapter-contract.js`의 `adapterOutput` 모양으로 돌려줍니다.

덕분에 **파이프라인 상위 코드는 provider별 응답 모양을 직접 다루지 않습니다.**

비용과 model routing 세부는 [[newsroom-workflow]]를, 설정 기반 정책은 [[config-driven-policy]]를 보세요.

## 실패는 종류를 가려서 대응합니다

모델을 부르면 실패합니다. 그때 무턱대고 다시 부르면 시간만 버립니다.

핵심은 **영구 오류와 일시 오류를 구분해 헛된 재시도를 막는 것**입니다.
[src/shared/llm/llm-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-errors.js)가 담당합니다.

**시간 초과.** [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)에서 한 번의 요청 시간이 `geminiCallTimeoutMs`(기본 480000ms = 8분)를 넘으면
`LlmCallTimeoutError`를 던져 `timeout`으로 잡습니다.
멈춘 같은 모델을 다시 부르지 않고 **다음 fallback으로 넘어갑니다.**

**schema가 너무 복잡함.** 모델이 응답 schema를 감당 못 해 거부하는 Gemini의
"too many states" 오류입니다. `isSchemaComplexityError`가 `schema_incompatible`로 감지합니다.

여기서는 fallback으로 넘기지 않습니다.

생각해보면 당연합니다. 더 약한 모델에 **같은 schema**를 넘겨봐야 될 리가 없거든요.
그래서 재시도하지 않고 **"schema가 모델 한계를 넘었다"는 schema 어긋남으로 즉시
보고합니다**(#652).

이 한계는 공표된 수치가 없어서 코드를 읽어 예측할 수 없고, 모델이 업데이트되면 조용히
달라집니다. 그래서 editor 스키마를 늘릴 때는 `npm run check:editor-schema-acceptance`로
직접 재 봅니다. 이 도구는 editor 단계로 라우팅되는 모델들에 현재 스키마로 한 번씩 호출해
수용 여부를 기록하며, 판정에는 위와 **같은 `isSchemaComplexityError`를 그대로 씁니다** —
도구와 실제 발행이 다른 기준으로 판단하면 안 되기 때문입니다. 일시 장애나 잘못된 키는
"거부"가 아니라 "확인 못 함"으로 따로 셉니다. 실행 경로는 [[github-workflows]]의
schema-01 절을 보세요.

## 모델을 바꿀 때 확인할 것

단계 이름만 보고 영향을 가늠하면 `editorialPlan`을 함께 쓰는 후보 선별을 놓치기 쉽습니다.
카탈로그에서 같은 그룹을 쓰는 단계를 먼저 찾고, 실행 환경의 우선순위를 확인한 뒤
실제 요청 설정과 실패 유형을 확인하세요. 같은 모델이라도 단계별로 요청하는 추론량과 응답 형식은 다릅니다.

---
**출처(repo 원본):** [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) · [src/shared/llm/model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js) · [src/shared/llm/stage-catalog.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/stage-catalog.js) · [src/shared/llm/llm-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-errors.js) · [src/shared/adapters/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/adapters/llm/) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md) · [src/shared/llm/providers/gemini-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js) · [src/shared/llm/providers/openapi-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/openapi-provider.js) · [src/shared/llm/llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml) · [.github/workflows/newsletters-04-translation-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-04-translation-pr.yml)  
*마지막 갱신: 2026-12-15*
