# LLM Wiki — 스키마 / 유지 지침

이 폴더(`llm-wiki/`)는 **이 repo(`camera-hal-sw-newsletter`)가 어떻게 돌아가는가**를
누적·유지하는 LLM Wiki다. 이 파일은 wiki를 어떻게 구성·유지하는지에 대한 규약이며,
이 폴더에서 작업할 때만 적용된다.

## 3계층

- **raw source = 이 repo의 추적 파일들**(코드·문서·`AGENTS.md`·PR 이력). wiki는 이것을
  읽기만 하고 **절대 수정하지 않는다.** `llm-wiki/` 안에 복사본을 두지 않는다.
- **wiki = `llm-wiki/` 안의 LLM 생성 markdown.** 사람은 소싱·질문·방향 제시만, 작성은 LLM.
- **schema = 이 파일.**

## 폴더

- `overview.md` — 시스템 진입점.
- `index.md` — 내용 카탈로그(카테고리별, 한 줄 요약 + 링크). ingest마다 갱신.
- `log.md` — 시간순 append-only(`## [YYYY-MM-DD] ingest|query|lint | 대상`).
- `entities/` — 무엇이 존재하는가(layer·모듈·상태저장소·워크플로) 1개당 1페이지.
- `concepts/` — 어떤 아이디어·계약·정책인가 1개당 1페이지.
- `sources/` — 어떤 원본을 읽었고 핵심이 무엇인가(원본 repo 경로 인용 필수).

## 페이지 규약

- 파일명: 소문자 kebab-case.
- 최상단 YAML frontmatter: `type`, `title`, `tags`, `updated`(YYYY-MM-DD),
  `derived_from`(이 페이지가 읽은 repo 경로 목록).
- wiki 페이지 간 링크는 Obsidian 위키링크(슬러그를 이중 대괄호로 감쌈, 확장자 없음),
  repo 원본 파일 링크는 명시적 상대경로 markdown 링크. `entities/`·`concepts/`·`sources/`
  에서 repo 루트로는 `../../`, `overview.md`/`index.md`에서는 `../`.
- 사실 위주·짧게. 추측·과장 금지. 코드와 어긋날 수 있는 주장엔 출처 명시.
- 인코딩 UTF-8 without BOM. Node/Write 도구로만 작성(PowerShell `Set-Content`/`Out-File`/`>` 금지).

## 작업 흐름

- **Ingest**: 소스(파일/디렉터리/PR) 지정 → 읽기 → 핵심 논의 → `sources/` 작성 →
  영향받는 `entities/`·`concepts/` 갱신 → `index.md` 갱신 → `log.md` 추가. 소스 하나가
  여러 페이지를 건드릴 수 있다.
- **Query**: `index.md` → 관련 페이지 정독 → 출처 인용 포함 답변. 좋은 답은 새
  `concepts/`/비교 페이지로 환류한다.
- **Lint**: 모순·stale 주장(코드 드리프트)·orphan·누락 페이지·끊긴 교차참조 점검 +
  다음 ingest 제안.

## 가드레일 (비협상)

- `llm-wiki/`는 `.git/info/exclude`로 로컬 무시한다. **커밋하지 않는다.**
- repo의 추적 `CLAUDE.md`·`AGENTS.md`·`docs/**`·코드는 **수정 금지**(정본·immutable
  raw source). wiki 유지가 repo 원본을 건드리지 않는다.
- `derived_from` 경로는 실제 존재해야 한다(재lint로 검증).