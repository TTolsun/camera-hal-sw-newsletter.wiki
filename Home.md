# LLM Wiki 색인

`camera-hal-sw-newsletter` 시스템 지식베이스. query 시 이 색인에서 관련 페이지를 먼저 찾고
드릴다운한다. 스키마는 [[AGENTS]], 진입점은 [[overview]].

## Overview

- [[overview]] — AOSP Camera HAL 뉴스레터 정적 사이트와 Node newsroom 자동화 저장소의 전체 개요(발행 파이프라인, 결정론적 선정 vs LLM, 발행 안전 원칙, src/ layer).

## Entities (무엇이 존재하는가)

- [[pipeline]] — source registry부터 사람 merge·GitHub Pages까지, 각 단계가 검토용 artifact를 남기는 발행 파이프라인의 단계별 흐름.
- [[shared]] — cross-cutting 런타임/도메인 기반 layer(common·collect·domain·evidence·sources·llm·adapters·cli·tooling·config·data).
- [[collector]] — candidate 수집 layer. news-sources.json 기반 후보 수집 → collected-news/ artifact와 raw candidate PR body.
- [[discovery]] — Gemini source discovery layer: proposal 기반 source 승격, 중복/품질 점수화, source fact 추출, seed evidence, usage budget, fail-closed evidence 검증.
- [[generator-select]] — candidate 점수화·shortlist·composition gate·publish mode를 코드로 판정하고 LLM용 article-capsule을 만드는 결정론적 선정 layer.
- [[generator-reporter]] — LLM reporter layer: article building, source-binding 정책, article section 계약, background context, weekly 빌드.
- [[generator-editor]] — editor layer: LLM editor 초안 출력 계약 검증·결정론 수선·weekly 병합·section 조립(LLM 변동성·schema 호환성에 민감).
- [[generator-quality]] — 발행 가능 여부를 판정하는 결정론 quality 게이트(claim matching·section binding·stale claim·composition).
- [[generator-repair]] — LLM repair를 기사 정체성 보존 텍스트 편집으로만 제한하는 repair-patch contract layer.
- [[generator-render]] — 정적 newsletter 렌더링, article image resolver·fallback 계약, weekly 페이지·SEO·sitemap·image audit.
- [[generator-validate]] — 발행 직전 산출물을 결정론적으로 검사하는 post-generation validator layer.
- [[generator-publish]] — 파이프라인 실행 진입점과 PR body·status·artifact manifest·public-state reconciliation·실패 분류를 만드는 발행 CLI orchestrator.
- [[state-stores]] — 파이프라인 운영 state 저장소(source-monitor-registry, source-snapshots, article-exposure-history).
- [[github-workflows]] — newsroom PR 워크플로 00~03, validate-site, pages-deploy의 secret 처리·PR 기반 발행·publication-state label.
- [[public-site-surface]] — GitHub Pages가 서빙하는 정적 표면(손수 관리 index.html·archive.html + 생성 이슈 페이지)과 공유 styles.css·클라이언트 JS·assemble-site 조립, 그리고 homepage-archive.test.js/validate-site.js가 고정하는 프레젠테이션 계약.
- [[shared-common]] — shared layer의 runtime config·artifact path·policy loader 하위 디렉터리.
- [[shared-tooling]] — check-*/validate/test entrypoint를 담는 tooling 하위 디렉터리.
- [[shared-evidence]] — linked-evidence 추출·해소·resolver 하위 디렉터리.
- [[shared-collect]] — source parsing·candidate collection 공통 로직 하위 디렉터리.
- [[shared-llm]] — model-policy·LLM provider 공통 로직 하위 디렉터리.
- [[shared-domain]] — 도메인 모델·분류 규칙 하위 디렉터리.
- [[generator-diagnostics]] — source·HAL 신호 품질을 분석해 진단 리포트를 만드는 하위 디렉터리.
- [[generator-test]] — generator layer 테스트(contract/newsroom/unit) 디렉터리.
- [[shared-test]] — shared layer 테스트·fixture 디렉터리.

## Concepts (아이디어·계약·정책)

- [[publish-safety-contract]] — quality gate 비하향, 출처/날짜 근거 없는 main 발행 금지, 임의 이미지 URL·main 직접 push·Secrets 외부 키 금지 등 비협상 발행 안전 규칙.
- [[deterministic-selection-vs-llm]] — main 선정은 (기본) 결정론적 코드, 보강은 LLM, hard blocker 최종 방어선은 결정론적 validator.
- [[coverage-authority]] — #724 게이트된 기능(`NEWSROOM_LLM_COVERAGE_AUTHORITY`, default OFF): LLM coverage_decision을 결정론 reconciler로 main-set에 반영. 자격은 결정론·등급 재배치만 LLM. 코드는 merge(PR #766), 잔여=A/B→flip ON(재개 가능 롤아웃 상태 기록).
- [[quality-gate-llm-handoff]] — 편집 품질 판정은 fact-checker(LLM)로, 결정론 코드는 안전 검사만. 발행 후 validate-llm-publication-quality.js가 LLM judge로 P1/P2만 PR 차단.
- [[weekly-newsletter-model]] — 데일리→ISO 주 단위 위클리 전환: 주 키·경로 도출, daily 자체 포함, 결정론+LLM 중복 병합, https 이미지 동기화.
- [[config-driven-policy]] — 발행 정책 단일 출처 newsletter-policy.json + source registry news-sources.json, docs 동기화 규칙.
- [[llm-provider-operation]] — default gemini, scheduled run은 code default·repo variable override 무시, Pro 모델 runtime 차단, provider 차이 adapters/llm/ 격리.
- [[review-pr-publish-flow]] — 파이프라인은 리뷰용 PR artifact만 생성, 사람 merge 시에만 발행(자동 발행 없음, PR 생성 ≠ 발행 준비).
- [[reason-codes-and-failure-modes]] — 생성 에러를 failure_stage/failure_class로 분류, diagnostics-only 발행차단 원인, public-state 정합화 복구.

## Sources (읽은 원본 요약)

- [[claude-md]] — CLAUDE.md: 발행 원칙·AGENTS.md 정본 체계·명령어·아키텍처·config 정책·LLM 운영·컨벤션.
- [[agents-root]] — AGENTS.md(root): 발행 안전성·encoding/shell·PR scope·fixture trust·scoped AGENTS 정책 정본.
- [[agents-src]] — src/AGENTS.md: layer 구성·한 방향 의존·safety deterministic validation·review-publication guardrail·fixture trust.
- [[agents-workflows]] — .github/workflows/AGENTS.md: secret 처리·PR 기반 발행·publication-state label.
- [[agents-state]] — state/AGENTS.md: 운영 state 계약과 검증 규칙.
- [[agents-docs]] — docs/AGENTS.md: 한국어 작성·중간 산출물 배제·정본 문서 통합 규칙.
- [[agents-articles-content]] — articles/content/AGENTS.md: generated/review artifact 4단계 retention과 대량 수정 금지.
- [[newsroom-workflow]] — docs/NEWSROOM_WORKFLOW.md: role 기반 파이프라인 운영·stage별 model routing·thinking budget·cost report·3-stage 발행 흐름.
- [[newsletter-policy-json]] — newsletter-policy.json: article count·bucket·selection window·quality threshold·hard-fail 조건.

---
*마지막 갱신: 2026-07-04*
