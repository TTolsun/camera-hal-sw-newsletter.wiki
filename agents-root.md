# AGENTS.md (root)

root [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md)는 저장소 전체에 적용되는 작업 지침이며, 폴더별 scoped `AGENTS.md`는 이 지침을 상속해 제약을 더할 뿐 대체하지 않습니다.

핵심 조항:

- **저장소 전체 원칙:** 발행 안전성이 최우선이라 검증·quality threshold를 낮춰 통과시키지 않습니다. 발행은 PR 기반이며 생성 workflow가 `main`에 직접 발행하거나 자동 merge하지 않습니다. 출처 없는 main article, dated evidence 없는 watch/reference page, source gap이 남은 article은 발행하지 않습니다. 외부 기사 이미지는 임의 URL로 대체하지 않고 image resolver와 `assets/images/fallback/` 계약을 따릅니다. 이는 [[publish-safety-contract]]의 정본 조항들입니다.
- **Encoding / Shell 규칙:** repository text file은 UTF-8 without BOM으로 저장하고, 한글·non-ASCII가 포함될 수 있는 파일을 PowerShell `Set-Content`/`Out-File`/`>` redirection으로 rewrite하지 않습니다. patch 기반 편집이나 UTF-8 보존 Node 도구를 쓰고 commit 전에 `npm.cmd run check:encoding`을 실행합니다.
- **PR scope:** 변경은 좁게 유지하고 관련 파일만 stage하며, commit 제목은 간결한 명령형 영어로 씁니다. unrelated cleanup, large directory reorg, workflow 동작 변경은 요청 없이 묶지 않습니다. 계획·worklog·임시 보고서 같은 local scratch는 `.gitignore` 보호 경로에 두고 PR에는 product code, tests, official docs만 담습니다.
- **Fixture trust:** generated artifact를 good/golden fixture로 자동 신뢰하지 않으며, `src/shared/test/fixtures/**/good`에는 사람이 검수한 non-generated PASS sample만 둡니다. 상세 fixture 신뢰 계약의 정본은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)이며, [[agents-src]]가 이를 다룹니다.
- **Scoped AGENTS 정책:** scoped `AGENTS.md`는 해당 폴더가 safety-critical 규칙을 가질 때만 추가합니다. 대상은 [[agents-src]], [[agents-state]], [[agents-workflows]], [[agents-docs]], [[agents-articles-content]]입니다.

서두의 한국어 작성 원칙은 [[claude-md]]와 동일합니다. 코드 식별자·명령어·JSON key·enum·URL·외부 제품명·공식 출처명은 원문을 유지합니다.

---
**출처(repo 원본):** [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)  
*마지막 갱신: 2026-06-19*
