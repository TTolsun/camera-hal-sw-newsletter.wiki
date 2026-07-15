# src/shared/llm

이 파이프라인은 여러 곳에서 LLM을 부릅니다. `src/shared/llm`은 **어느 단계에 어떤 model을 쓸지 정하는
규칙**과, **LLM을 실제로 호출하는 공통 코드**를 담습니다.

덕분에 기사를 만드는 쪽 코드는 provider가 무엇인지 몰라도 됩니다. provider란 LLM을 제공하는 서비스를
말합니다(기본값은 Gemini).

## model 정책

[model-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/model-policy.js)가 정하는 것은 셋입니다.

- **stage group** — 단계별 묶음입니다. reporter/editor/factcheck/repair/judge/editorialPlan/
  sourceDiscovery가 있습니다.
- **Gemini Pro 차단** — Gemini Pro급 model은 쓰지 못하게 막습니다.
- **fallback model 정규화** — 대신 쓸 model 목록의 형식을 맞춥니다.

## 호출과 진단

- [llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js) — runtime config를 보고 provider를 고른 뒤 JSON 호출을
  수행합니다.
- `llm-cost.js` — 비용 리포트를 담당합니다.
- `llm-diagnostics.js` — 진단을 담당합니다.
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
- [gemini-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/gemini-provider.js)
- [openapi-provider.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/openapi-provider.js)
- [provider-registry.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/providers/provider-registry.js)

---
**출처(repo 원본):** [src/shared/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/)  
*마지막 갱신: 2026-07-16*
