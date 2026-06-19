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