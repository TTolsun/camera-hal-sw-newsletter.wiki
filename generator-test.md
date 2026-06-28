# src/generator/test

`src/generator/test`는 generator layer(선택·작성·편집·품질·복구·렌더·발행)의 계약·단위·워크플로·위생 테스트를 담는다.

- 하위 구성: `contract/`(article-section·editor-claim-binding·public-newsletter-validator·selection-bucket·quality-claim-binding 등 산출물 계약 테스트), `newsroom/`(orchestrator-*·editorial-plan-stage·publish-decision·public-state-reconciliation 등 뉴스룸 orchestrator 단계 테스트), `unit/`(cli·common·domain·generate·llm·publish·render·validate 모듈별 단위 테스트), `workflow/`(targeted-retry·source-effectiveness·newsletter-image-audit 등 운영 워크플로 테스트), `hygiene/`(pr-template 위생 테스트).
- 대상 코드: 발행 orchestrator [[generator-publish]], 결정론적 선택 [[generator-select]], 작성·편집 [[generator-reporter]]·[[generator-editor]], 품질·복구·렌더·검증 [[generator-quality]]·[[generator-repair]]·[[generator-render]]·[[generator-validate]].
- 전체 파이프라인 맥락은 [[pipeline]] 참고.

---
**출처(repo 원본):** [src/generator/test/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/test/)  
*마지막 갱신: 2026-06-28*
