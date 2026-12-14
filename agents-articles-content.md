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
- `articles/newsletters/YYYY-Wnn/` — 한국어 주간호입니다. `issue.json`은 렌더링과 번역의 원본입니다.
- `articles/en/newsletters/YYYY-Wnn/` — 한국어 호와 별도 PR로 검토하는 영문판입니다.

원문의 Artifact 역할 절에 적힌 `YYYY-MM-DD` 공개 경로는 이전 호의 보존 경로입니다.
새 호는 [워크플로 지침](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)의 발행 주 기준을 따릅니다.
[생성 코드](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)도 주간 출력 모듈만 호출합니다.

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

원문은 날짜별 공개 파일과 인덱스, 홈 헤드라인, 노출 이력의 보존을 요구합니다.
영문판의 `translation.en.json`과 렌더한 HTML·Markdown도 보존합니다. 원본과 번역의 해시가
달라진 경우 어떤 파일을 함께 정리하는지는 [[generator-translate]]에 있습니다.

### `review_required_compact` (커밋)

검토에 필요한 파일입니다. 각종 report/diagnostics와 manifest, 그리고 **워크플로 핸드오프 입력 파일**이
여기 속합니다. 핸드오프 입력 파일이란 앞 워크플로가 만들어 뒤 워크플로에 넘기는 파일입니다.
collected-news의 candidates/merged/seed 계열과 workflow 02 Gemini source discovery 산출물이 그렇습니다.

생성한 인계 자료를 빠뜨리지 않아야 합니다. `seed_used`나 발굴 모드 등에 따라
필요한 파일이 달라지며 `validateMergedManifestSchema`가 해시와 필드를 확인합니다.
번역 비용 보고서도 주간호의 `issue.json` 옆에 커밋합니다.

### `debug_heavy` / `transient_attempt` (미커밋)

- `debug_heavy` — shortlisted-candidates·article-capsules·editor-draft·recovery-prompt 같은 무거운 dump.
- `transient_attempt` — `*-attempt-*` 패턴 파일.

이 둘은 Git에 남지 않습니다. 대신 GitHub Actions artifact `newsroom-final-debug-<run_id>`와
manifest로만 추적합니다.

## 핵심 취급 규칙

- **generated artifact를 `src/shared/test/fixtures/**/good`나 golden fixture로 복사하지 마세요.**
- **명시 요청 없이 `articles/content/newsroom/**`·`articles/content/collected-news/**`를
  대량 수정하지 마세요.** 확정된 스키마 변경도 대상 줄만 고치고 JSON 동등성을 확인합니다.
- 과거 매니페스트의 경로는 일괄 변환하지 않습니다. 날짜 폴더에 따라 경로 규약이 다릅니다.
  적힌 경로가 없으면 `articles/`를 붙여 확인합니다. `schema_version`만으로 판별할 수 없습니다.
  자세한 경계와 이력은 [매니페스트 경로 규약](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md)을 보세요. (#942, #949, #951, #952)

## 예외와 최소 보장

- **RAW/source-discovery PR은 candidate JSON을 의도적으로 커밋합니다.**
  `newsletters-01-source-collect-pr.yml`과 `newsletters-02-source-discovery-pr.yml` 워크플로가 그렇습니다.
  이 PR들은 candidate JSON 자체가 리뷰 대상이라서 `add-paths` 허용목록 제한을 적용하지 않습니다.
- **실패한 run이라도 최소 증거는 반드시 커밋합니다.**
  생성 상태, 선정 진단과 선정 보고서, 품질·사실 확인·HAL 신호 품질 보고서, 매니페스트입니다.
  `recovery-prompt.md`는 커밋하지 않습니다. 실행 자료에서 내려받거나
  매니페스트의 `retained_heavy_artifacts`에서 경로와 SHA-256을 확인합니다.

관련: [[agents-root]] · [[agents-workflows]] · [[agents-state]] · [[generator-publish]] · [[pipeline]] · [[publish-safety-contract]]

---
**출처(repo 원본):** [articles/content/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md) · [articles/content/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/articles/content/) · [articles/newsletters/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/articles/newsletters/) · [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)  
*마지막 갱신: 2026-12-15*
