# LLM provider 운영

default provider는 `gemini`다([src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)의 `DEFAULT_LLM_PROVIDER = 'gemini'`). scheduled run(예약 자동 실행)은 `DEFAULT_RUNTIME_CONFIG`에 박힌 provider/model/fallback model code default를 그대로 쓰고, `LLM_PROVIDER`/`LLM_MODEL`/`LLM_FALLBACK_MODELS` 같은 repo variable override는 읽지 않는다. 이 값들이 runtime env로 전달되는 경로는 수동 `workflow_dispatch`뿐이다([newsroom-workflow](newsroom-workflow) 참고).

stage별 default model은 code에 고정돼 있다(reporter `gemini-2.5-flash`, editor `gemini-3.5-flash`, factcheck `gemini-2.5-flash`, repair `gemini-3.5-flash`, judge·sourceDiscovery `gemini-2.5-flash-lite`). 공용 fallback은 `['gemini-2.5-flash', 'gemini-2.5-flash-lite']`다.

Gemini Pro급 model 이름은 runtime validation이 차단한다. `validateRuntimeConfig`가 설정된 모든 model을 `isGeminiProModel`([src/shared/llm/model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js), 정규식 `/^gemini-[\w.-]*pro\b/`)로 검사해 하나라도 걸리면 에러를 던지므로, scheduled든 manual override든 Pro 계열은 들어올 수 없다. 과거 Pro 승격용 env key들도 deprecated로 거부된다.

코드와 CLAUDE.md 서술이 다른 점: CLAUDE.md는 두 번째 provider를 "internal-provider"로 일반화하지만, 실제 enum 값은 `gemini`와 `openapi` 두 개뿐이다(`LLM_PROVIDER_VALUES`). 그리고 `openapi` adapter는 아직 구현체가 없어 호출 시 `provider_not_implemented`로 fail-fast한다([src/shared/adapters/llm/openapi-newsletter-response-adapter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/openapi-newsletter-response-adapter.js)).

provider별 raw request/response shape 차이는 [src/shared/adapters/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/) provider client(adapter) 안에만 격리된다. 각 adapter는 raw 응답을 공용 도메인 모델로 정규화해 `llm-response-adapter-contract.js`의 `adapterOutput` 형태로 돌려주므로, 파이프라인 상위 layer는 provider별 응답 모양을 직접 다루지 않는다. 비용·model routing 세부는 [newsroom-workflow](newsroom-workflow)를, 설정 기반 정책은 [config-driven-policy](config-driven-policy)를 본다.

호출 실패는 [src/shared/llm/llm-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-errors.js)가 종류별로 구분해 무익한 재시도를 막는다. wall-clock 상한(`geminiCallTimeoutMs`, 기본 480000ms=8분)을 넘기면 `LlmCallTimeoutError`를 던져 `timeout`으로 잡고, 멈춘 같은 모델을 재시도하지 않고 다음 fallback으로 넘어간다. 너무 복잡한 response schema를 모델이 거부하는 Gemini constrained-decoding "too many states"는 `isSchemaComplexityError`가 `schema_incompatible`로 감지해, 더 약한 fallback에 같은 schema를 낭비하지 않고 'schema가 모델 한계를 넘었다'는 schema drift로 즉시 fail-fast 보고한다(#652). 영구 오류(schema drift)와 일시 오류(429/5xx·timeout)를 구분하는 것이 핵심이다.

---
**출처(repo 원본):** [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js) · [src/shared/llm/model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js) · [src/shared/llm/llm-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-errors.js) · [src/shared/adapters/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/) · [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)  
*마지막 갱신: 2026-06-21*
