# src/shared/llm

`src/shared/llm`은 model-policy와 LLM provider 공통 로직을 담는 하위 디렉터리다.

- model 정책: [model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)가 stage group(reporter/editor/factcheck/repair/judge/editorialPlan/sourceDiscovery), Gemini Pro 차단, fallback model 정규화를 정의한다.
- client·진단: [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)가 runtime config로 provider를 선택해 JSON 호출을 수행하고, `llm-cost.js`·`llm-diagnostics.js`·`llm-errors.js`가 비용 리포트·진단·재시도/스키마 오류 판별을 담당한다.
- provider: `providers/` 하위의 `gemini-provider.js`·`openapi-provider.js`와 `provider-registry.js`가 provider 구현과 등록을 가둔다.
- 상위 layer 개요는 [[shared]], provider 운영 세부는 [[llm-provider-operation]] 참고.

## 구성 파일

- [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)
- [llm-cost.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-cost.js)
- [llm-diagnostics.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-diagnostics.js)
- [llm-errors.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-errors.js)
- [model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)
- [gemini-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js)
- [openapi-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/openapi-provider.js)
- [provider-registry.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/provider-registry.js)

---
**출처(repo 원본):** [src/shared/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/)  
*마지막 갱신: 2026-06-28*
