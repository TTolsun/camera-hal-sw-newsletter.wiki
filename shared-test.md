# src/shared/test

`src/shared/test`는 shared layer의 단위·계약·워크플로·위생 테스트와 공용 fixture·helper를 담는다.

- 하위 구성: `unit/`(cli·collect·common·config·evidence·llm·llm-response·validate 등 모듈별 단위 테스트), `contract/`(selection·quality·editor·validator 계약 테스트), `workflow/`(stage1~3 source-collect/discovery/newsroom·orchestrator·pr-body·archive 워크플로 테스트), `hygiene/`(circular-dependency·layer-direction·text-encoding·policy-docs 같은 저장소 위생 게이트).
- 공용 자원: `helpers/`(fixture-loader·*-builders 등 테스트 헬퍼)와 `fixtures/`(linked-evidence·quality·selection·source-html 등 golden fixture + fixture-ledger.json).
- 대상 코드: [[shared]] layer 및 그 하위 디렉터리. 전체 파이프라인 맥락은 [[pipeline]] 참고.

---
**출처(repo 원본):** [src/shared/test/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/test/)  
*마지막 갱신: 2026-06-28*
