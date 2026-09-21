# CLAUDE.md

[CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)는 Claude Code가 이 저장소에서 작업할 때 참고하는 지침서입니다.
2026-09-21 재구성으로 이 파일은 **참조 전용의 얇은 파일**이 되었습니다. 에이전트 공통 지침은
전부 root [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md)([[agents-root]])로 옮겼고, CLAUDE.md에는 AGENTS.md에서
유도되지 않는 Claude 전용 사항만 남습니다.

추적 상태도 알아 둘 필요가 있습니다. CLAUDE.md는 2026-09-02(PR #1053)부터 **git이 추적하는
공유 파일**입니다. worktree 세션에도 함께 실리도록 추적 대상으로 두었습니다. 이 페이지의 과거
판본에 있던 "gitignored 로컬 파일" 서술은 그 이전 상태를 가리킵니다.

## 남아 있는 내용

- **정본 안내.** 공통 지침(저장소 개요, 발행 안전 원칙, 발행 주기와 정책, encoding/shell 규칙,
  디렉터리 구조, llm-wiki 활용, 명령어, 구현 컨벤션, 검증, local scratch, fixture 신뢰,
  PR scope)의 정본은 [[agents-root]]와 scoped `AGENTS.md` 계층([[agents-src]],
  [[agents-workflows]], [[agents-state]], [[agents-docs]], [[agents-articles-content]])임을
  알리고, 작업 전에 먼저 읽게 합니다.
- **작업 원칙 (Karpathy Guidelines).** 코드를 작성·리뷰·리팩터링할 때
  `andrej-karpathy-skills:karpathy-guidelines` skill을 호출해 따릅니다. 요지는 넷입니다:
  구현 전에 생각, 단순함 우선, 수술적 변경, 검증 가능한 성공 기준. 이 원칙이 `AGENTS.md`의
  발행 안전 규칙과 충돌하면 **언제나 `AGENTS.md`가 이깁니다.**
- **secrets.** `GEMINI_API_KEY`/`INTERNAL_LLM_API_KEY`는 GitHub Secrets 이외의 경로에서 읽지
  않습니다. 정본은 [[agents-workflows]]입니다.

## 옮겨 간 내용은 어디서 보나

이 파일에 있던 발행 원칙 요약·명령어·컨벤션·아키텍처 포인터는 이제 CLAUDE.md에 없습니다.
대신 다음을 보세요.

- 발행 안전 원칙과 비협상 규칙 — [[agents-root]], [[publish-safety-contract]]
- 명령어·구현 컨벤션·llm-wiki 활용 — [[agents-root]]
- 파이프라인 구조 — [[pipeline]], [[deterministic-selection-vs-llm]]
- 정책 값 — [[config-driven-policy]], [[newsletter-policy-json]]
- LLM provider 운영 — [[llm-provider-operation]]

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)  
*마지막 갱신: 2026-09-21*
