# src/shared layer

`src/shared/**`는 cross-cutting 런타임과 도메인 기반을 담는 layer입니다. layer 의존은 한 방향이며(`shared ← collector ← discovery ← generator`), `shared/`는 다른 layer를 import하지 않습니다. 자세한 규칙은 [agents-src]와 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)를 참고하세요.

실제 디렉터리를 나열해 확인한 하위 책임 요약:

- `common/` — shared runtime config·artifact path·policy loader. (`runtime-config.js`, `artifact-paths.js`, 그리고 policy loader인 `newsletter-policy.js`·`quality-gate-policy.js` 등.)
- `collect/` — source page/RSS parsing과 candidate collection 공통 로직.
- `domain/` — 도메인 모델과 분류 규칙(`newsletter-domain-schema.js`, `aosp-camera-scope.js` 등).
- `evidence/` — linked-evidence 추출·해소·진단과 resolver(`resolvers/` 하위에 github/cve/gerrit 등).
- `sources/` — source registry와 source별 parser adapter.
- `llm/model-policy` — model policy(`llm/model-policy.js`)와 LLM provider 공통 로직.
- `adapters/llm/` — raw provider(Gemini/Internal) response shape이 허용되는 유일한 위치(`gemini-newsletter-response-adapter.js` 등).
- `cli/collect-news-candidates.js` — candidate collection 등 core command entrypoint.
- `tooling/` — `check-*`/`validate`/`test` entrypoint(`check-circular-dependencies.js`, `check-domain-model-boundary.js`, `tooling/cli/run-node-tests.js`, `tooling/cli/validate-config.js` 등).
- `config/newsletter-policy.json` — 런타임 정책 config([newsletter-policy-json], [config-driven-policy]).
- `data/news-sources.json` — machine-readable source registry(이 layer가 소유).

참고: CLAUDE.md/AGENTS.md는 `common/`을 "runtime config·artifact path·scope helper"로 서술하지만, 실제 코드에는 policy loader(`newsletter-policy.js`, `quality-gate-policy.js`)도 `common/`에 함께 들어 있어 코드 기준으로 명시합니다.

테스트는 `src/shared/test/**`에, fixture는 `src/shared/test/fixtures/**`에 둡니다. 관련 페이지: [[shared-common]], [[shared-tooling]], [[shared-evidence]], [[shared-collect]], [[shared-llm]], [[shared-domain]], [[shared-test]], [[pipeline]].

## 구성 파일

- [gemini-newsletter-response-adapter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/gemini-newsletter-response-adapter.js)
- [llm-response-adapter-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/llm-response-adapter-contract.js)
- [openapi-newsletter-response-adapter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/openapi-newsletter-response-adapter.js)
- [collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)
- [image-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/render/image-candidates.js)
- [android-developers-jetpack-release.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/sources/adapters/android-developers-jetpack-release.js)
- [registry.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/sources/registry.js)
- [source-monitor-registry-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/validate/source-monitor-registry-validator.js)

---
**출처(repo 원본):** [src/shared/adapters/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/) · [src/shared/cli/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/) · [src/shared/render/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/render/) · [src/shared/sources/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/sources/) · [src/shared/validate/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/validate/) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)  
*마지막 갱신: 2026-06-28*
