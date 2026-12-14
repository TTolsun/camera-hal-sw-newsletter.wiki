# src/shared/llm

이 파이프라인은 여러 곳에서 LLM을 부릅니다. `src/shared/llm`은 **어느 단계에 어떤 model을 쓸지 정하는
규칙**과, **LLM을 실제로 호출하는 공통 코드**를 담습니다.

덕분에 기사를 만드는 쪽 코드는 provider가 무엇인지 몰라도 됩니다. provider란 LLM을 제공하는 서비스를
말합니다(기본값은 Gemini).

## model 정책

[model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)가 정하는 것은 셋입니다. 어떤 단계가 어느 group에
속하는지는 여기서 정하지 않습니다. 그건 아래 stage catalog가 선언하고, model-policy는
이미 정해진 group을 받아 model을 고릅니다.

- **stage group** — 단계별 묶음입니다. reporter/editor/factcheck/repair/judge/editorialPlan/
  sourceDiscovery/translate가 있습니다.
- **Gemini Pro 차단** — Gemini Pro급 model은 쓰지 못하게 막습니다.
- **fallback model 정규화** — 대신 쓸 model 목록의 형식을 맞춥니다.

## stage catalog

[stage-catalog.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/stage-catalog.js)는 **어떤 LLM 단계가 존재하는가**를 소유합니다.
단계마다 정적 정의(definition)가 하나씩 있고, 정의는 네 가지를 선언합니다.

- **id** — `editor.completion`처럼 단계를 가리키는 이름입니다.
- **model group** — 어느 묶음의 model을 쓸지입니다.
- **sampling profile** — temperature와 thinking을 의미로 가리킵니다. `geminiTemperatureJudge` 같은
  provider 설정 이름을 여기 적지 않습니다. 그 이름으로 옮기는 일은 provider가 합니다.
- **status role** — 진행 상황 기록에 어떤 역할로 남을지입니다.

정의와 실행은 다릅니다. 정의는 고정이고, **run**은 호출 한 번을 나타냅니다. run은 몇 번째
재시도인지, 부모 run이 무엇인지, 사람이 읽는 label이 무엇인지를 담습니다. 호출 하나당 run 하나를
만들어 진단과 산출물 조회까지 같은 것을 씁니다.

판정(public article judge) 단계는 부모별로 정의가 따로 있습니다. 같은 판정이라도 부모가 editor인지
editor repair인지 editor completion인지에 따라 산출물 범위(artifact scope)와 파일명이 달라지기 때문입니다.
status role은 부모와 무관하게 같습니다. 판정은 `judge`, 판정 뒤 수선은 `repair`입니다.
예전에는 repair 부모 아래의 판정이 `repair`로 기록돼, 판정 호출이 실패하면 실행 요약에서 Repair가
실패로 보였습니다(#979).

예전에는 이 정보가 `editor completion attempt 1/3` 같은 문자열 하나에 압축돼 있었고, 여러 곳이
그 문자열을 각자 정규식으로 다시 해석했습니다. 해석 순서가 서로 달라 같은 호출이 항목마다 다른 답을
받았습니다. 지금은 그 문자열을 해석하는 코드가 없습니다. label은 사람이 읽는 표시로만 남습니다.

### 진단이 쓰는 키

진단과 비용 아티팩트는 항목을 label이 아니라 **canonical key**로 묶습니다. 형식은
`<stage id>#<quality attempt>`이고(`editor#1`), 이 형식을 아는 곳은 catalog의 `stageRunKey`
하나입니다.

총 재시도 수는 키에 넣지 않습니다. 총량이 바뀌면 같은 회차의 키가 달라지기 때문입니다 —
예전 label `editor attempt 1/3`과 `editor attempt 1/5`는 같은 회차인데 다른 항목으로
갈렸습니다. 그래서 label은 키에서 복원할 수 없고, 항목마다 `stage_id`·`quality_attempt`·
`label`·`parent_run_key`를 구조화 필드로 함께 싣습니다. 키는 기계가 조회에 쓰고 label은
사람이 읽습니다.

아티팩트에는 `stage_key_format: "canonical-v1"` 표식이 붙습니다. 호환 계층이 아니라, label을
키로 쓰던 과거 아티팩트와 사람이 한눈에 구분하기 위한 것입니다.

"이 model을 누가 썼는가" 조회는 두 갈래입니다. run을 주면 회차별로 답하고, 정의를 주면
"이 단계가 마지막으로 쓴 model"에 답합니다. 후자가 따로 있는 이유는 그 질문에 회차가 없기
때문입니다 — editor draft를 쓰는 시점에는 어느 회차의 draft인지 특정할 수 없습니다.

## 호출과 진단

- [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js) — runtime config를 보고 provider를 고른 뒤 JSON 호출을
  수행합니다.
- `llm-cost.js` — 비용 리포트를 담당합니다. `by_stage`는 canonical key로 묶고, 사람이 읽는
  표에는 label을 씁니다.
- `llm-diagnostics.js` — 진단을 담당합니다. `model_usage`와 `model_routing`의 키가 canonical
  key이고, model별 계수는 `models` 하위 객체에 있습니다.
- `llm-errors.js` — 재시도할 오류인지, 스키마 오류인지 판별합니다.

## provider

`providers/` 하위의 `gemini-provider.js`·`openapi-provider.js`와 `provider-registry.js`가 provider 구현과
등록을 가둡니다. provider마다 다른 요청·응답 차이는 이 안에서 끝나야 합니다.

상위 layer 개요는 [[shared]], provider 운영 세부는 [[llm-provider-operation]]을 보세요.

## 구성 파일

- [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)
- [llm-cost.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-cost.js)
- [llm-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-diagnostics.js)
- [llm-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-errors.js)
- [model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)
- [stage-catalog.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/stage-catalog.js)
- [gemini-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js)
- [openapi-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/openapi-provider.js)
- [provider-registry.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/provider-registry.js)

---
**출처(repo 원본):** [src/shared/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/llm/)  
*마지막 갱신: 2026-10-09*
