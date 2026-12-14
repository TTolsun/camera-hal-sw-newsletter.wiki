# src/shared layer

여러 곳에서 **함께 쓰는 공통 기반**입니다. 설정 읽기, 도메인 모델, 근거 처리, 출처 목록,
검사 도구처럼 특정 단계에만 속하지 않는 것들이 여기 모여 있습니다.

## 의존 방향은 한 방향이다

layer끼리 참조하는 방향은 `shared ← collector ← discovery ← generator` 한 방향뿐입니다.
`shared/`는 다른 layer를 import하지 않습니다.
자세한 규칙은 [[agents-src]]와 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)를 참고하세요.

## 안에 무엇이 들어 있나

실제 디렉터리를 나열해 확인한 하위 책임 요약입니다.

- `common/` — shared runtime config·artifact path·policy loader입니다.
  `runtime-config.js`, `artifact-paths.js`, 그리고 policy loader인 `newsletter-policy.js`·`quality-gate-policy.js` 등이 있습니다.
- `collect/` — source page/RSS parsing과 candidate collection 공통 로직입니다.
- `domain/` — 도메인 모델과 분류 규칙입니다(`newsletter-domain-schema.js`, `aosp-camera-scope.js` 등).
- `evidence/` — linked-evidence 추출·해소·진단과 resolver입니다. `resolvers/` 하위에 github/cve/gerrit 등이 있습니다.
- `sources/` — source registry와 source별 parser adapter입니다.
- `llm/` — model policy(`llm/model-policy.js`)와 LLM provider 공통 로직입니다.
- `adapters/llm/` — 제공사별 응답을 공통 형식으로 변환합니다.
  [경계 검사기](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-domain-model-boundary.js)는 `llm/`, `adapters/llm/`과
  지정된 `llm-response/` 테스트 경로에서만 원본 응답을 읽는 표현을 허용합니다.
- `cli/collect-news-candidates.js` — candidate collection 등 core command entrypoint입니다.
- `tooling/` — `check-*`/`validate`/`test` entrypoint입니다
  (`check-circular-dependencies.js`, `check-domain-model-boundary.js`, `tooling/cli/run-node-tests.js`, `tooling/cli/validate-config.js` 등).
- `config/newsletter-policy.json` — 런타임 정책 config입니다([[newsletter-policy-json]], [[config-driven-policy]]).
- `data/news-sources.json` — machine-readable source registry입니다. 이 layer가 소유합니다.

- [editorial-feedback.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/editorial-feedback.json) — 검토한 편집 의견을 저장합니다.
  [[shared-domain]]이 적용 시점과 버전을 확인합니다.

## 테스트

테스트는 `src/shared/test/**`에, fixture는 `src/shared/test/fixtures/**`에 둡니다.

관련 페이지: [[shared-common]], [[shared-tooling]], [[shared-evidence]], [[shared-collect]], [[shared-llm]], [[shared-domain]], [[shared-test]], [[pipeline]].

## 구성 파일

- [gemini-newsletter-response-adapter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/gemini-newsletter-response-adapter.js)
- [llm-response-adapter-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/llm-response-adapter-contract.js)
- [openapi-newsletter-response-adapter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/adapters/llm/openapi-newsletter-response-adapter.js)
- [collect-news-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/cli/collect-news-candidates.js)
- [article-image-collection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/render/article-image-collection.js) — 현재 기사 원문만 읽어 이미지 후보를 모으는 복구 원천입니다. 이전 발행본이나 다른 기사의 이미지는 복구 원천으로 쓰지 않습니다.
- [image-candidates.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/render/image-candidates.js)
- [android-developers-jetpack-release.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/sources/adapters/android-developers-jetpack-release.js)
- [registry.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/sources/registry.js)
- [source-monitor-registry-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/validate/source-monitor-registry-validator.js)
- [quirk-ledger-state-validator.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/validate/quirk-ledger-state-validator.js) — `state/quirk-ledger.json`의 계약 검증기입니다. 쓰는 쪽(`quirk-ledger-state.js`)과 `validate:config`가 같은 스키마 버전·보존 기간 상수를 씁니다.

---
**출처(repo 원본):** [src/shared/adapters/llm/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/adapters/llm/) · [src/shared/cli/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/cli/) · [src/shared/render/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/render/) · [src/shared/sources/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/sources/) · [src/shared/validate/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/shared/validate/) · [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [src/shared/tooling/check-domain-model-boundary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/check-domain-model-boundary.js) · [src/shared/data/editorial-feedback.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/editorial-feedback.json)  
*마지막 갱신: 2026-12-15*
