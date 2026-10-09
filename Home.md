# LLM Wiki 색인

`camera-hal-sw-newsletter` 시스템의 지식베이스입니다. 뭔가 찾을 때 여기서 관련 페이지를 고른 뒤
들어가세요. 이 vault를 어떻게 유지하는지는 [[AGENTS]]에 있습니다.

## 처음이라면 이 순서로

1. [[overview]] — 이 저장소가 뭘 하는 곳인지 전체 그림.
2. [[glossary]] — 다른 페이지들이 설명 없이 쓰는 용어 풀이.
3. [[pipeline]] — 뉴스 하나가 뉴스레터에 실리기까지의 단계.

## Overview

- [[overview]] — 카메라 소프트웨어 뉴스레터 사이트와 그것을 자동으로 만드는 프로그램이 함께 있는 저장소의 전체 개요. 발행 파이프라인, 코드와 LLM의 역할 분담, 안전 원칙, `src/` 구성.

## Entities (무엇이 존재하는가)

### 전체 흐름

- [[pipeline]] — 출처 목록에서 시작해 사람이 merge하기까지, 단계마다 검토용 파일을 남기는 발행 흐름.

### 뉴스를 모으는 쪽

- [[collector]] — 후보 수집. 출처 목록을 읽어 후보를 모으고, LLM 1차 선별로 50건을 넘긴다. main 선정은 하지 않는다.
- [[discovery]] — 후보 보강. 수동 후보에 붙은 링크를 Gemini가 골라 파생 후보를 만들고, seed 근거를 확장한다.
- [[shared-collect]] — 출처 페이지·RSS 파싱과 수집 공통 로직.
- [[state-stores]] — 파이프라인이 "무엇을 봤고 무엇을 내보냈는지" 기억하는 운영 상태 저장소.

### 뉴스레터를 만드는 쪽

- [[generator-select]] — 후보 점수화·추리기·최종 선정을 코드가 결정론적으로 하는 곳. LLM에 넘길 압축본도 여기서 만든다.
- [[generator-reporter]] — LLM이 기사 재료를 채우는 곳. 출처 연결 정책과 기사 섹션 계약도 여기 있다.
- [[generator-editor]] — LLM이 쓴 초안을 검사하고 고치는 곳. 주간호 병합도 담당.
- [[generator-quality]] — 발행해도 되는지 판정하는 결정론 안전 관문.
- [[generator-repair]] — LLM의 수선을 "기사 정체성을 건드리지 않는 텍스트 편집"으로만 제한하는 계약.
- [[generator-render]] — 한국어·영문 뉴스레터 렌더링, 번역 문구 적용, 이미지 fallback 계약, SEO·sitemap.
- [[generator-validate]] — 발행 직전 산출물을 검사하는 최종 방어선(validator 10개).
- [[generator-publish]] — 파이프라인 실행 진입점(orchestrator). PR 본문·상태·복구까지 만든다.
- [[generator-diagnostics]] — 출처와 신호의 품질을 들여다보는 진단 리포트.

### 공통 기반

- [[shared]] — 여러 곳에서 함께 쓰는 런타임·도메인 기반 layer 전체.
- [[shared-common]] — 실행 설정, 산출물 경로, 정책 loader, 공통 헬퍼.
- [[shared-domain]] — 도메인 모델과 "이게 카메라 뉴스인가" 분류 규칙.
- [[shared-evidence]] — 근거(linked evidence) 뽑기·확인하기·진단.
- [[shared-llm]] — 단계별 model 정책과 LLM 호출 공통 로직.
- [[shared-tooling]] — 저장소 구조·인코딩·테스트를 검사하는 도구들.

### 바깥으로 보이는 것

- [[public-site-surface]] — GitHub Pages의 홈·아카이브·이슈 페이지, 한국어·영어 선택, 공유 CSS·클라이언트 JS와 프레젠테이션 계약.
- [[github-workflows]] — GitHub Actions 워크플로. 예약 실행, secret 처리, PR 기반 발행, 상태 label.

### 테스트

- [[generator-test]] — generator layer 테스트(contract/newsroom/unit/workflow/hygiene).
- [[shared-test]] — shared layer 테스트와 공용 fixture.

## Concepts (아이디어·계약·정책)

- [[glossary]] — 이 wiki에 나오는 용어 풀이. 처음 보는 말이 있으면 여기부터.
- [[publish-safety-contract]] — 절대 약화하면 안 되는 발행 안전 규칙 다섯 가지.
- [[deterministic-selection-vs-llm]] — 코드가 정하는 일과 LLM이 정하는 일의 경계. 이 저장소 설계의 핵심.
- [[coverage-authority]] — LLM에게 "얼마나 크게 다룰지" 제안 권한을 주되, 코드가 규칙을 강제하는 방식(#724).
- [[quality-gate-llm-handoff]] — 글의 품질 판정을 코드에서 fact-checker(LLM)로 넘긴 이야기. 관문은 점수가 아니라 참/거짓.
- [[hal-signal-quality]] — 기사가 HAL 엔지니어에게 읽을 가치가 있는지 재는 기준. 재는 층과 막는 층을 갈라 놓았다.
- [[weekly-newsletter-model]] — 주 단위 발행. 주간호는 그 자체로 완결이다.
- [[config-driven-policy]] — 정책 값은 코드가 아니라 설정 파일 하나가 정본이다.
- [[llm-provider-operation]] — 어떤 LLM을 어느 단계에 쓰고, 실패하면 어떻게 하는가.
- [[review-pr-publish-flow]] — 자동화는 PR까지만. 발행 버튼은 사람이 누른다.
- [[reason-codes-and-failure-modes]] — 발행이 막혔을 때 원인을 분류하고 공개 상태를 정리하는 방식.

## Sources (읽은 원본 요약)

이 저장소의 실제 문서·설정 파일을 읽고 요약한 페이지들입니다. 원본이 정본입니다.

- [[claude-md]] — CLAUDE.md: 발행 원칙, AGENTS.md 정본 체계, 명령어, 아키텍처, 정책 설정, LLM 운영, 컨벤션.
- [[agents-root]] — AGENTS.md(root): 저장소 전체 안전 원칙, 인코딩·shell 규칙, PR 범위, fixture 신뢰.
- [[agents-src]] — src/AGENTS.md: layer 구성과 한 방향 의존, 안전 검사를 prompt로 대체 금지, fixture 신뢰 정본.
- [[agents-workflows]] — .github/workflows/AGENTS.md: secret 처리, PR 기반 발행, 상태 label.
- [[agents-state]] — state/AGENTS.md: 운영 상태 저장소 계약과 검증 규칙.
- [[agents-docs]] — docs/AGENTS.md: 한국어로 쓰기, 중간 산출물 배제, 정본 문서로 통합.
- [[agents-articles-content]] — articles/content/AGENTS.md: 생성 산출물 보존 등급 4단계와 대량 수정 금지.
- [[newsroom-workflow]] — docs/NEWSROOM_WORKFLOW.md: 역할 기반 운영, 단계별 model routing, thinking budget, 비용 리포트. **원본 일부가 코드와 어긋나 있으니 주의.**
- [[newsletter-policy-json]] — newsletter-policy.json: 기사 개수, bucket, 선정 기간, quality 기준값, hard-fail 조건.

---
*마지막 갱신: 2026-10-09*
