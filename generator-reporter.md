# src/generator/reporter

LLM reporter layer. [select](deterministic-selection-vs-llm)가 만든 article capsule을 받아 기사 본문을 빌드하고, LLM이 채울 수 없는 곳에는 deterministic fallback을 넣는 계층이다. 핵심 책임은 article building, source-binding 정책, article section 계약, background context, weekly newsletter 빌드다.

핵심 파일.

- [src/generator/reporter/article-section-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-section-contract.js) — article section의 canonical key 계약. 필수 key는 `verified_facts`, `background_context`, `hal_driver_impact`, `action_items`, `team_share_points`이고 선택 key는 `known_limitations`, `watch_items`, `do_not_claim`이다(레거시 평면 prose 필드는 제거됨, [[generator-editor]] 참고).
- [src/generator/reporter/source-binding-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/source-binding-policy.js) — source-binding 정책. claim type(`fact`/`inference`/`recommendation`/`risk_note`/`limitation`), HAL impact level enum, overclaim risk, direct-HAL 표현 가드레일 정규식, 그리고 `blocked`/`failed`/`skipped`/`unsupported` linked evidence를 factual support로 못 쓰게 막는 규칙을 정의한다.
- [src/generator/reporter/article-field-builder.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/article-field-builder.js) / [src/generator/reporter/background-context.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/background-context.js) — capsule 메타데이터에서 deterministic static background context를 만들고 article field를 조립한다. raw artifact(HTML 조각, version table dump 등)를 본문에서 걸러낸다.
- [src/generator/reporter/newsletter-prompts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/newsletter-prompts.js) — LLM에 넘기는 prompt 가드레일 문자열(linked-evidence, source-extraction, section 계약). source-backed fact와 추론을 분리하도록 강제한다.
- [src/generator/reporter/weekly-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/weekly-newsletter.js) — ISO-week identity, week 경계, public route, weekly metadata shape을 유도하는 순수 모듈. [[weekly-newsletter-model]] 참고.

CLAUDE.md는 LLM client와 provider를 reporter 하위에 둔다고 적지만, 실제 코드에서는 `src/generator/reporter/providers/`가 없고 [src/shared/llm/llm-client.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/llm/llm-client.js)와 `src/shared/llm/providers/`에 있다([[shared]], [[llm-provider-operation]]). reporter는 이 client를 사용하는 쪽이다.

관련: [[pipeline]], [[generator-select]], [[generator-editor]], [[generator-quality]], [[config-driven-policy]].

---
**출처(repo 원본):** [src/generator/reporter/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/reporter/)  
*마지막 갱신: 2026-06-28*
