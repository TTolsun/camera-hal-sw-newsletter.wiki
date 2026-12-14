# src/AGENTS.md

[src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)는 `src/` 아래에서 작업할 때 따르는 규칙의 정본입니다.
newsroom 구현, tooling, 그리고 layer별 test가 그 대상입니다.

규칙이 많지만 크게 두 갈래입니다. 코드 구조를 무너뜨리지 않는 규칙과, 잘못된 뉴스레터가
발행되지 않게 막는 규칙입니다. 용어가 낯설면 [[glossary]]를 보세요.

## Layer 구성과 책임 분리

구현은 네 layer로 나뉩니다.

- `src/shared/**` — 여러 곳에서 함께 쓰는 cross-cutting 런타임과 도메인 기반입니다.
  하위는 `common/`, `collect/`, `domain/`, `evidence/`, `sources/`, `llm/`, `adapters/llm/`,
  `cli/`, `config/`·`data/`, `tooling/`입니다. ([[shared]])
- `src/collector/**` ([[collector]])
- `src/discovery/**` ([[discovery]])
- `src/generator/**` — 하위는 `select/`, `reporter/`, `editor/`·`quality/`·`repair/`,
  `diagnostics/`, `render/`, `validate/`, `publish/`입니다. 자세한 층은 generator 페이지들을 보세요.

파일을 두는 자리도 정해져 있습니다.

- test는 각 layer 옆 `src/<layer>/test/**`에 둡니다.
- fixture는 `src/shared/test/fixtures/**`에 둡니다.

## 모듈 의존 규칙

- 모듈끼리 서로를 물고 도는 **순환 의존**을 만들지 않습니다. `check:circular-dependencies`가
  검사하며, 현재 baseline은 0개입니다.
- layer 의존은 한 방향입니다: `shared ← collector ← discovery ← generator`.
- 실행 흐름도 한 방향입니다: collect -> generate -> render/llm -> validate.
- provider raw response shape, 즉 LLM이 돌려준 원본 응답 구조는 `src/shared/llm/`과
  `src/shared/adapters/llm/` 밖에서 참조하지 않습니다. `*/test/**/llm-response/` fixture도
  참조가 허용되는 곳입니다. `check:domain-model-boundary`가 이 경계를 강제합니다.

## 구현 규칙

- CommonJS, 2칸 들여쓰기, 세미콜론, Node 24 compatibility를 지킵니다.
- **prompt-only logic으로 safety deterministic validation을 대체하지 않습니다.** 즉 프롬프트로
  시켰다는 이유로 코드 검사를 빼면 안 됩니다. 대상은 source binding, must_fix,
  claim evidence_id, required fields, composition, stale claim, duplicate URL입니다.
- 단, editorial 품질과 깊이 판정은 다릅니다. 이것은 fact-checker(LLM)의 `article_quality[]`
  verdict가 담당하고, deterministic topic/depth heuristic으로 gate하지 않습니다.
  ([[quality-gate-llm-handoff]])
- publish gate는 점수로 자르지 않습니다. numeric threshold가 아니라
  (안전 검사 통과) AND (모든 기사 publishable)의 boolean, 즉 참/거짓 판정입니다.
  - **읽을 때 주의.** 이 조항은 **품질 관문의 PASS 판정**을 말합니다.
    그보다 위층인 발행 준비(`final_publish_ready`)는 `score >= qualityGatePolicy.threshold`도
    조건으로 요구합니다([publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js)).
    층별 구분은 [[quality-gate-llm-handoff]], 기준값은 [[newsletter-policy-json]]에 있습니다.
- generated artifact의 경로를 바꿀 때는 workflow·docs·test를 함께 갱신합니다.

## coverage 권한 경계 (#724)

`src/AGENTS.md`가 코드와 LLM의 경계를 못박는 조항입니다. 개념 설명은 [[coverage-authority]]에
있습니다.

- 발행 가능한 main *자격*은 **결정론적 코드가 결정합니다.**
  기준은 source-binding, evidence, freshness, cap, floor, forbidden bucket입니다.
- `src/AGENTS.md`에는 예전 분류가 남아 있습니다. 실제 편집 계획이 제안할 수 있는 값은
  `main_article`과 `exclude`입니다. 참고자료는 별도로 선정합니다. ([[coverage-authority]])
- 제안은 결정론 reconciler(`select/coverage-reconciliation.js`)가 강제합니다.
  승급 자격 가드(main-eligibility), cap clamp, 발행 floor backfill,
  `publish_ready` 단조 하향을 적용합니다.
- 이 권한은 **flag 없이 항상 켜져 있습니다**(toggle 없음).
- reconciler는 hard blocker를 우회하지 않습니다. 그리고 **LLM은 뉴스레터를 발행 불가로
  만들 수 없습니다.**

## Review Publication Guardrail

PR이 발행 가능한 상태인지 판정하는 방법에 대한 규칙입니다.

- PR body, report, validation 구현은 policy 설명 전체를 grep하지 않습니다. 대신
  `Diagnostics-only Status`, `발행 상태 요약`, `Public Newsletter Readiness` 같은
  concrete state section을 기준으로 `diagnostics_only`와 `review_publication_ready`를 판정합니다.
- `final_publish_ready=false`는 AI 자동 발행 기준에 못 미쳤다는 뜻일 뿐입니다.
- 새 실행은 `public_output_lane=weekly`, `legacy_dated_output_enabled=false`입니다.
  기존 날짜별 URL과 영문 URL은 유지하고 새 날짜별 공개 파일과 인덱스 항목은 생성하지 않습니다.
- `review_publication_ready=true`이면 발행 주의 `articles/newsletters/YYYY-Wnn/` 아래
  `index.html`, `newsletter.md`, `issue.json`과 `articles/data/newsletters-weekly.json`의 정규 경로 항목이 필요합니다.
- `homepage_visible_after_merge=true`는 해당 주간호와 홈, 두 인덱스의 계약까지 검증한 결과여야 합니다.
  이번 실행의 쓰기 실패를 과거 정상 산출물로 가리면 안 됩니다. 같은 주를 정상 재실행했을 때 모든 파일에
  변경 차이가 생길 필요는 없습니다. 과거 출력 방식은 기존 상태의 검증 계약을 따릅니다.
- `diagnostics_only=true`이면 merge해도 homepage에 표시되지 않습니다. 이 사실을 PR body에
  명시해야 합니다.

([[publish-safety-contract]], [[review-pr-publish-flow]])

## Source Registry 규칙

`src/shared/data/news-sources.json`이 이 layer가 소유하는 source registry입니다.

- 코드가 값 그대로 읽어 쓰는 계약-bearing 값은 번역하지 않습니다. `id`, `category`,
  `priority`, `reliability` 등입니다.
- source entry에 `section`을 넣지 않습니다. `section`은 `sectionMap`에서 파생합니다.
- watch/reference page는 dated evidence와 article-level change가 없으면 main으로 승격하지
  않습니다.
- `candidateOnly`, `requiresCrossCheck`, `enabled`, `priority`는 보수적으로 잡습니다.
  특히 media·community·paywall source를 cross-check 없이 최종 신뢰 출처로 표시하지 않습니다.
- registry 변경은 결정론적 선정·source binding·quality gate에까지 영향을 주므로 좁게 검토합니다.
- 변경한 뒤에는 `validate:config`, `test`, `validate`를 실행합니다.

## Fixture 신뢰 정책 (정본)

여기가 fixture 신뢰 계약의 **정본**입니다. `check:fixtures` gate가 강제하며, 그 gate는
`src/generator/test/contract/fixture-policy.test.js`입니다.

- `good/`에는 사람이 검수한 curated·non-generated·PASS-only sample만 둡니다.
- `bad/` fixture의 `expected.status`는 `PASS`가 될 수 없습니다.
- generated artifact 전체를 golden으로 복사하지 않습니다. 회귀 가치가 있으면 최소 sample만
  `bad/`나 regression fixture로 축약합니다.
- 다음 sample은 PASS golden이 될 수 없습니다.
  - `source_gap_risk=true`
  - `reference_only=true`
  - `finalSelectionEligibility=watchlist` 또는 `finalSelectionEligibility=exclude`
  - `hasDatedEvidence=false`
  - Camera HAL과 구체적으로 연결되지 않은 generic AI/IT sample

### fixture-ledger.json (schemaVersion 2)

`fixture-ledger.json`은 커밋된 fixture가 어디서 왔는지 적은 provenance 기록이고,
schemaVersion 2가 그 source of truth입니다.

- `.gitkeep`, `README.md`, ledger 자체를 뺀 **모든 커밋된 fixture는 ledger entry가 정확히
  하나**여야 합니다.
- entry의 required 필드는 `path`, `source`, `allowedUse`, `expectedStatus`,
  `protectedPolicy`, `relatedRules` 등입니다.
- provenance enum은 `curated`, `synthetic`, `minimized-generated-regression` 셋입니다.
- fixture layout은 저장소 계약입니다. `quality/good`, `selection/bad`,
  `seed-evidence/workflow-shapes` 등이 그것이며, cleanup을 명목으로 옮기지 않습니다.

## 테스트

- Node built-in test runner 기반 regression test를 씁니다.
- **production validator를 약화해서 test를 통과시키지 않습니다.**
- root에 loose `*.test.js`를 남기지 않습니다.
- 다음을 수정하면 test를 추가하거나 갱신합니다. selection, source binding, quality gate,
  image fallback, runtime config, LLM client, renderer입니다.
- one-off script는 `src/` 아래에 남기지 않습니다. `check:repo-hygiene`가 검출합니다.

## 관련 문서

상위 안전 계약은 [[agents-root]], 전체 개요는 [[overview]], 파이프라인은 [[pipeline]]을 보세요.

생성된 seed 근거는 회귀 확인이나 워크플로 입력 모양을 검증할 때만 제한적으로 사용합니다.
출처의 정확성이나 주장과 근거의 연결을 판정할 정답으로 사용하면 안 됩니다.
전체 예외와 금지 조건은 [원본 지침](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)의 Seed evidence artifact boundary에 있습니다.

2026-07-31 대조에서 원본에는 있는데 이 요약에 빠져 있던 규칙 두 가지를 채웠습니다.
source registry의 보수적 설정 규칙과, generated artifact 경로 변경 시 workflow·docs·test를
함께 갱신하라는 규칙입니다.

---
**출처(repo 원본):** [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) · [src/generator/publish/publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js)  
*마지막 갱신: 2026-12-15*
