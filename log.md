# LLM Wiki 로그

시간순 append-only 기록. 항목 접두사는 `## [YYYY-MM-DD] ingest|query|lint | 대상`.

## [2026-06-19] ingest | 초기 시드: repo 전체 구조

- 골격 생성: `AGENTS.md`(스키마), `overview.md`, `index.md`, `log.md`.
- entities/ 14개, concepts/ 8개, sources/ 9개 작성(총 페이지 32개, 0 실패).
- 각 페이지는 실제 코드/문서를 읽어 작성하고 frontmatter `derived_from`에 출처 경로를 명시.
- 출처: `CLAUDE.md`, 6× `AGENTS.md`(root/src/workflows/state/docs/articles-content),
  `docs/NEWSROOM_WORKFLOW.md`, `src/` 전체 layer(shared/collector/discovery/generator),
  `state/`, `.github/workflows/`, `src/shared/config/newsletter-policy.json`.
- 위치: `llm-wiki/`(`.git/info/exclude`로 로컬 무시, 커밋하지 않음).

## [2026-06-20] lint | 전체 wiki(35페이지) drift/모순/교차참조 점검

- 기계 검사 통과: frontmatter·`derived_from` 경로 존재·BOM 없음, 끊긴 위키링크 0·orphan 0·index 누락 0·repo 상대링크 0(`.tmp/llm-wiki-verify.js`, `.tmp/llm-wiki-lint.js`).
- 의미 검사(페이지별 코드 대조, 32 content 페이지): 24 clean / 9 drift. 지배적 원인은 **#574 weekly 전환**(2026-06-20 merge, wiki 작성 2026-06-19 직후) 한 건이 5개 페이지에 같은 stale을 누출.
- 수정한 drift:
  - 정책 수치: `referenceContextDays` 90→35, `dailyNewArticleLimit` 3→5 ([[config-driven-policy]], [[newsletter-policy-json]]).
  - cadence: cron `0 0 * * *`(daily)→`0 0 * * 1`(weekly Mon), 스케줄 entrypoint를 00 orchestrator(collect→discover→generate 자동)로 정정 ([[github-workflows]], [[review-pr-publish-flow]], [[newsroom-workflow]]).
  - secret: `NEWSROOM_PR_TOKEN` 규칙 추가 ([[github-workflows]], [[agents-workflows]]).
  - discovery: `index.js` re-export 8개(누락된 link-classifier 추가), canonicalRank 순서 manual-seed·reliability, dated-evidence 없는 URL도 watchlist/reference_only로 승격됨 명시 ([[discovery]]).
  - 저위험 정정: [[generator-editor]] 검증 순서(public_article→article_sections), [[generator-select]] 게이트 출력 키 위치, [[generator-validate]] CLAUDE.md 오귀속, [[quality-gate-llm-handoff]] image-fallback은 비차단 soft, [[overview]] fallback 실제 경로(`articles/` 접두).
- repo-level follow-up(wiki는 원본 미수정): `docs/NEWSROOM_WORKFLOW.md` 본문이 thinking budget(reporter 512/repair 1024/factcheck 2048/judge 1024)·editor temperature 0.4·cost 0.2/0.35·weekly cadence에서 코드(runtime-config.js)와 어긋남 → [[newsroom-workflow]] note에 코드 정본 명시. CLAUDE.md/AGENTS.md의 fallback 경로 약식 표기도 동일.
- 다음 ingest 제안: ① `runtime-config.js` DEFAULT_RUNTIME_CONFIG 재인용(budget/temperature/cost), ② #574 weekly 운영 결과(비용 ~$1.25/run 등) 반영, ③ `docs/NEWSROOM_WORKFLOW.md` 본문 갱신 추적.

## [2026-06-21] lint | 전체 wiki(35페이지) — 2026-06-20 lint 이후 변경분 점검

- 기계 검사 통과: frontmatter·`derived_from` 경로 존재·BOM 없음(`verify.js`), 끊긴 위키링크·orphan·index 누락·repo 상대링크 0(`lint.js`, 35페이지 0 findings).
- 의미 검사(직전 lint 이후 merge분 대조 — #661 LLM wall-clock timeout · #648 aosp shim 제거 · #662 neural ISP 소스 +3): 1 drift 수정, 나머지 clean.
- 수정한 drift:
  - 소스 수: `news-sources.json` 약 62→65개(#662로 MicroISP/PyNET/MAI Learned ISP seed 3개 추가) ([[config-driven-policy]]).
- 거짓 양성 회피(수정 안 함): #648은 `common/aosp-camera-scope.js` re-export shim만 삭제했고 [[shared]]가 나열하는 `domain/aosp-camera-scope.js` 정본 모듈(26KB)은 그대로 존재 → clean. #661 timeout(`callWithTimeout`/`geminiCallTimeoutMs`)은 [[llm-provider-operation]]·[[shared]]가 retry 루프를 서술하지 않아 stale claim 아님 → 미수록(다음 ingest 대상).
- repo-level follow-up: 없음.
- 다음 ingest 제안: ① #661 LLM 호출 wall-clock timeout(`callWithTimeout`, `geminiCallTimeoutMs` 기본 480000ms=8분, timeout 시 같은 모델 재시도 없이 다음 fallback) → [[llm-provider-operation]]에 retry/timeout 섹션 추가, ② #574 weekly 비용 실측(평소 ~$0.17, 간헐 outlier ~$1.25=runaway 출력토큰) 반영.