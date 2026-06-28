# articles/content/AGENTS.md

[articles/content/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md)는 generated/review artifact를 두는 폴더의 보존 계약을 정한다. 일반 리팩토링에서 대량 수정 금지가 기본 원칙이다.

Artifact 역할 구분: `articles/content/collected-news/YYYY-MM-DD/`는 raw candidate evidence, `articles/content/newsroom/YYYY-MM-DD/`는 reporter·editor·fact-check·quality·retry·QA review artifact, 공개 출력은 `articles/newsletters/YYYY-MM-DD/`이다.

보존 등급은 4단계이며 `artifact-manifest.json`의 `retention_grade` 필드에 기록된다.
- `public_source_of_truth`(커밋): newsletter.md, index.html, newsletters.json, homepage-headline.json, article-exposure-history.json.
- `review_required_compact`(커밋): 각종 report/diagnostics, manifest, 그리고 워크플로 핸드오프 입력 파일(collected-news의 candidates/merged/seed 계열, workflow 02 Gemini source discovery 산출물). 이들은 `validateMergedManifestSchema`가 hash/필드를 strict-check하므로 반드시 커밋된다.
- `debug_heavy`/`transient_attempt`(미커밋): shortlisted-candidates·article-capsules·editor-draft·recovery-prompt 등 무거운 dump와 `*-attempt-*` 패턴 파일은 GitHub Actions artifact `newsroom-final-debug-<run_id>` + manifest로만 추적한다.

핵심 취급 규칙: generated artifact를 `src/shared/test/fixtures/**/good`나 golden fixture로 복사하지 말 것, 명시 요청 없이 `articles/content/newsroom/**`·`articles/content/collected-news/**`를 대량 수정하지 말 것. RAW/source-discovery PR(`newsletters-01-source-collect-pr.yml`, `newsletters-02-source-discovery-pr.yml` 워크플로)은 candidate JSON 자체가 리뷰 대상이라 의도적으로 커밋하며 `add-paths` 허용목록 제한을 적용하지 않는다. 실패 run이라도 generation-status·selection·quality·fact-check report와 manifest 같은 최소 증거는 반드시 커밋한다.

관련: [[agents-root]] · [[agents-workflows]] · [[agents-state]] · [[generator-publish]] · [[pipeline]] · [[publish-safety-contract]]

---
**출처(repo 원본):** [articles/content/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md) · [articles/content/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/) · [articles/newsletters/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/newsletters/)  
*마지막 갱신: 2026-06-28*
