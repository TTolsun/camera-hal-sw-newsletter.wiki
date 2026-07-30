# AGENTS.md (root)

[AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md)는 저장소 전체에 적용되는 작업 지침입니다. 이 저장소에서 무엇을 하든
바탕에 깔리는 규칙이라고 보면 됩니다.

폴더별로 따로 있는 `AGENTS.md`는 이 지침을 **상속**합니다. 즉 그 폴더에 필요한 제약을 더할 뿐,
저장소 전체 규칙을 대체하지 않습니다.

서두의 한국어 작성 원칙은 [[claude-md]]와 같습니다. 코드 식별자·명령어·JSON key·enum·URL·
외부 제품명·공식 출처명은 원문을 유지합니다.

## 저장소 전체 원칙

발행 안전성이 가장 앞섭니다. 그래서 다음을 지킵니다.

- 검증이나 quality threshold를 낮춰서 통과시키지 않습니다.
- 발행은 PR 기반입니다. 생성 workflow가 `main`에 직접 발행하거나 자동으로 merge하지 않습니다.
- 다음 셋은 발행하지 않습니다.
  - 출처 없는 main article.
  - dated evidence, 즉 날짜 근거가 없는 watch/reference page.
  - source gap, 즉 출처가 빠진 곳이 남아 있는 article.
- 외부 기사 이미지를 임의 URL로 대체하지 않습니다. 기존 image resolver와
  `assets/images/fallback/` 계약을 따릅니다.
- 과거 생성 산출물은 명시 요청 없이 대량 수정하지 않습니다. 대상은
  `articles/content/newsroom/**`, `articles/content/collected-news/**`,
  기존 `articles/newsletters/**`입니다.

이 조항들은 [[publish-safety-contract]]의 정본입니다.

## Encoding / Shell 규칙

- repository text file은 명시 예외가 없는 한 UTF-8 without BOM으로 저장합니다.
- 한글이나 non-ASCII가 포함될 수 있는 파일을 PowerShell `Set-Content`/`Out-File`/`>`
  redirection으로 rewrite하지 않습니다. 이렇게 다시 쓰면 한글이 깨지기 때문입니다.
- 대신 patch 기반 편집을 쓰거나, UTF-8을 보존하는 Node 도구를 씁니다.
- commit 전에 `npm.cmd run check:encoding`을 실행합니다.
- 줄바꿈 문자를 저장소 전체에서 통일하는 작업은 별도 작업으로만 합니다. 일반 기능·수정 PR에서
  `git add --renormalize .`를 실행하지 않습니다.

## PR scope

- 변경은 좁게 유지하고 관련 파일만 stage합니다.
- commit 제목은 간결한 명령형 영어로 씁니다.
- unrelated cleanup, large directory reorg, workflow 동작 변경은 요청 없이 묶지 않습니다.
- 계획·worklog·임시 보고서 같은 local scratch는 `.gitignore`로 보호되는 경로에 둡니다.
- PR에는 product code, tests, official docs만 담습니다.

## Fixture trust

fixture는 test에 쓰는 표본 데이터입니다.

- 파이프라인이 만들어 낸 generated artifact를 good/golden fixture로 자동 신뢰하지 않습니다.
- `src/shared/test/fixtures/**/good`에는 사람이 검수한 non-generated PASS sample만 둡니다.

상세한 fixture 신뢰 계약의 정본은 [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)이며,
[[agents-src]]가 이를 다룹니다.

## Scoped AGENTS 정책

폴더별 `AGENTS.md`는 그 폴더가 safety-critical 규칙을 가질 때만 추가합니다.
대상은 [[agents-src]], [[agents-state]], [[agents-workflows]], [[agents-docs]],
[[agents-articles-content]]입니다.

---
**출처(repo 원본):** [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) · [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md)  
*마지막 갱신: 2026-07-31*
