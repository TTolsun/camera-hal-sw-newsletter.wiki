# docs/AGENTS.md

[docs/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/AGENTS.md)는 `docs/**` 영역의 작업 지침으로, 문서 작성 규칙과 검증 절차를 담는다.

- 사용자-facing 문서는 한국어로 작성하되, 코드 식별자, JSON 키, enum 값, 파일 이름, 명령어, URL, 제품 이름은 원문을 그대로 둔다.
- 운영 지침과 작업 중간 산출물을 섞지 않는다. 과거 handoff, 날짜 박힌 baseline, 일회성 audit, 리팩터링 worklog, memory/notes/checkpoint/TODO/임시 보고서 같은 중간 Markdown은 `docs/**`에 남기지 않는다.
- README에는 긴 내용을 중복하지 말고 정본 문서(canonical docs)로 연결하며, 문서를 옮기거나 이름을 바꾸면 `README.md`, `docs/START_HERE.md`, 관련 docs의 링크도 함께 갱신한다.
- 영구 문서가 필요하면 임시 분석 메모를 따로 두지 말고 현재 운영 계약을 설명하는 정본 문서에 합친다. 코드 동작·운영 절차 설명은 `docs/NEWSROOM_WORKFLOW.md`, `docs/operations/**`, `docs/config/**`, `docs/evidence/**` 같은 정본 문서에 현재형으로 통합한다.
- 문서를 바꾼 뒤에는 `npm.cmd run validate:localization`과 `npm.cmd run validate`를 실행한다.

참고: CLAUDE.md 요약은 이 파일을 "문서 한글화, generated-artifact 보존"으로 묶지만, 실제 파일에는 generated-artifact 보존 규칙이 없다. 그 규칙은 별도로 [[agents-articles-content]]에 있고, 이 파일은 문서 한글화와 중간 산출물 배제에 집중한다. 관련 문서로는 [[newsroom-workflow]], [[agents-root]]를 참고하라.

---
**출처(repo 원본):** [docs/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/AGENTS.md)  
*마지막 갱신: 2026-06-19*
