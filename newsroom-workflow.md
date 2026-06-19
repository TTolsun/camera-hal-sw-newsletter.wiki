# docs/NEWSROOM_WORKFLOW.md

[docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)는 후보 수집 → deterministic 선정 → LLM reporter/editor/fact-checker → artifact writer → 검토용 PR로 이어지는 role 기반 newsroom 운영 계약을 정리한다. 자세한 단계별 흐름은 [[pipeline]], provider 운영 세부는 [[llm-provider-operation]]을 함께 본다.

- Role 분담: collector(`src/shared/data/news-sources.json` 읽어 candidate 수집) → deterministic selector(LLM 아닌 코드가 main article 후보 결정, [[deterministic-selection-vs-llm]]) → reporter/editor/fact-checker(default Gemini) → artifact writer → validator. 어떤 단계도 `main`에 자동 발행하지 않으며 사람 merge가 발행이다([[review-pr-publish-flow]]).
- 품질 게이트: deterministic safety 검사만 결정론으로 두고 품질 판정은 fact-checker(LLM)에 맡긴다([[quality-gate-llm-handoff]]). hard fail(source 없음·source_gap·must_fix·duplicate URL·dated evidence 누락 등)은 점수가 높아도 publish-ready를 막고, soft deduction은 개선 권고로 보고만 한다. retry는 실패 section repair/replace로 제한(`NEWSROOM_MAX_QUALITY_RETRIES`/`NEWSROOM_MAX_SECTION_REPAIRS`).
- model routing 우선순위: `LLM_MODEL`/`GEMINI_MODEL`이 모든 stage primary를 일괄 override → 없으면 stage별 `NEWSROOM_*_MODEL` → 비면 code default. stage별 default는 reporter/fact-check `gemini-2.5-flash`, editor/repair `gemini-3.5-flash`, judge/source-discovery `gemini-2.5-flash-lite`, fallback `gemini-2.5-flash-lite`. Gemini Pro 계열 모델명은 모든 public override 경로에서 validation으로 차단한다.
- scheduled run은 `runtime-config.js`의 `DEFAULT_RUNTIME_CONFIG`를 따르며 `LLM_PROVIDER`/`LLM_MODEL`/`LLM_FALLBACK_MODELS` repo variable을 읽지 않는다. 이 input들이 runtime env로 전달되는 경우는 `workflow_dispatch` 수동 실행뿐이다.
- thinking budget·temperature는 stage별 default를 가지며 `GEMINI_THINKING_BUDGET_*`/`GEMINI_TEMPERATURE_*` 환경변수로 코드 변경 없이 조정한다. Gemini 3.x(editor)는 budget을 thinkingLevel(LOW/MEDIUM/HIGH)로 번역하고, flash-lite는 512~24576으로 클램프, 2.5/2.0-flash는 thinkingBudget을 그대로 쓴다.
- cost report는 provider-neutral하며 `.tmp/newsroom-cost-report.json`·`cost-report.md`에 stage/model/attempt별 토큰과 estimated cost, `pro_model` audit marker(정상 run에서 항상 `false`)를 남긴다. `NEWSROOM_WARN_COST_USD`/`NEWSROOM_MAX_COST_USD`는 warning 기준일 뿐 workflow를 실패시키거나 publish 판정을 바꾸지 않는다.
- GitHub Actions는 3-stage(01 source collect / 02 source discovery / 03 editor PR) 구조다. Stage 1만 매일 09:00 KST schedule로 돌고 final generation은 승인된 candidate artifact를 입력으로 받는 수동 workflow다. `GEMINI_API_KEY`는 Secrets에서만 읽고 log/artifact/PR body에 출력하지 않는다([[github-workflows]]).

참고: 문서 본문의 "Safe Scheduled Defaults" 예시 블록에는 `NEWSROOM_REPAIR_MODEL=gemini-2.5-flash`로 적혀 있으나, 같은 문서의 model routing 표와 절(`Cost Report`)은 repair default를 `gemini-3.5-flash`로 명시한다(2.5-flash는 nested section schema를 serving 단계에서 HTTP 400으로 거부하므로 repair에 쓸 수 없다). 코드 정본(runtime-config.js) 기준 repair default는 `gemini-3.5-flash`다. 정책 수치(article count, bucket, window, hard-fail)는 `src/shared/config/newsletter-policy.json`이 정본이며 문서 정책 블록은 생성물이다([[config-driven-policy]], [[newsletter-policy-json]]).

---
**출처(repo 원본):** [docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)  
*마지막 갱신: 2026-06-19*
