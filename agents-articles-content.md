# articles/content/AGENTS.md

## 이 문서는 무엇인가

[articles/content/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md)는 **파이프라인이 만들어 낸 파일을
어떻게 보존할지 정하는 계약**입니다.

이 폴더의 파일은 사람이 손으로 쓴 것이 아니라 자동으로 생성된 것입니다. 그래서 기본 원칙이 하나 있습니다.
**일반 리팩토링에서 대량 수정하지 않는다.**

용어가 낯설면 [[glossary]]를 보세요.

## 어떤 폴더에 무엇이 들어가나

- `articles/content/collected-news/YYYY-MM-DD/` — 수집한 raw candidate evidence(가공 전 후보 근거).
- `articles/content/newsroom/YYYY-MM-DD/` — reporter·editor·fact-check·quality·retry·QA review artifact.
  즉 **사람이 검토하라고 남기는 파일**입니다.
- `articles/newsletters/YYYY-MM-DD/` — 공개 출력. 실제로 사람들이 보는 결과물입니다.

## 보존 등급 4단계

모든 산출물은 4등급 중 하나로 분류합니다. **등급이 곧 "Git에 커밋하느냐 마느냐"를 가릅니다.**
등급은 `artifact-manifest.json`의 `retention_grade` 필드에 기록합니다.

| 등급 | Git 커밋 | 무엇이 여기 속하나 |
| --- | --- | --- |
| `public_source_of_truth` | **커밋한다** | 공개 결과물 그 자체 |
| `review_required_compact` | **커밋한다** | 검토에 필요한 가벼운 report와 핸드오프 입력 |
| `debug_heavy` | 커밋 안 한다 | 디버그용 무거운 dump |
| `transient_attempt` | 커밋 안 한다 | 재시도 중간에 생긴 일회성 파일 |

가르는 기준을 한 문장으로 보면 이렇습니다.
**공개물이거나 검토에 필요하면 커밋하고, 디버그용으로 무겁거나 일회성이면 커밋하지 않습니다.**

### `public_source_of_truth` (커밋)

공개 결과물입니다. newsletter.md, index.html, newsletters.json, homepage-headline.json,
article-exposure-history.json이 여기 속합니다.

### `review_required_compact` (커밋)

검토에 필요한 파일입니다. 각종 report/diagnostics와 manifest, 그리고 **워크플로 핸드오프 입력 파일**이
여기 속합니다. 핸드오프 입력 파일이란 앞 워크플로가 만들어 뒤 워크플로에 넘기는 파일입니다.
collected-news의 candidates/merged/seed 계열과 workflow 02 Gemini source discovery 산출물이 그렇습니다.

이 파일들은 **반드시 커밋됩니다.** `validateMergedManifestSchema`가 hash와 필드를 strict-check하기 때문입니다.

### `debug_heavy` / `transient_attempt` (미커밋)

- `debug_heavy` — shortlisted-candidates·article-capsules·editor-draft·recovery-prompt 같은 무거운 dump.
- `transient_attempt` — `*-attempt-*` 패턴 파일.

이 둘은 Git에 남지 않습니다. 대신 GitHub Actions artifact `newsroom-final-debug-<run_id>`와
manifest로만 추적합니다.

## 핵심 취급 규칙

- **generated artifact를 `src/shared/test/fixtures/**/good`나 golden fixture로 복사하지 마세요.**
- **명시 요청 없이 `articles/content/newsroom/**`·`articles/content/collected-news/**`를
  대량 수정하지 마세요.**

## 예외와 최소 보장

- **RAW/source-discovery PR은 candidate JSON을 의도적으로 커밋합니다.**
  `newsletters-01-source-collect-pr.yml`과 `newsletters-02-source-discovery-pr.yml` 워크플로가 그렇습니다.
  이 PR들은 candidate JSON 자체가 리뷰 대상이라서 `add-paths` 허용목록 제한을 적용하지 않습니다.
- **실패한 run이라도 최소 증거는 반드시 커밋합니다.**
  generation-status·selection·quality·fact-check report와 manifest가 여기 해당합니다.

관련: [[agents-root]] · [[agents-workflows]] · [[agents-state]] · [[generator-publish]] · [[pipeline]] · [[publish-safety-contract]]

---
**출처(repo 원본):** [articles/content/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md) · [articles/content/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/) · [articles/newsletters/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/newsletters/)  
*마지막 갱신: 2026-07-16*
