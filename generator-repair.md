# src/generator/repair

## 무엇을 하는 곳인가

LLM이 기사를 고칠 때 **선을 넘지 못하게 막는 곳**입니다.

지적받은 곳을 고치라고 LLM에게 시키면, 고치라고 한 것 이상을 건드릴 수 있습니다.
그래서 이 layer는 repair 결과를 **기사 정체성(article identity)을 그대로 두는 텍스트 편집으로만**
제한하는 계약을 겁니다. 여기서 말하는 정체성은 "이 기사가 어느 후보에서 나온 어떤 기사인가"입니다.

디렉터리에는 파일이 둘 있습니다.
[repair-patch-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/repair-patch-contract.js)가 계약의 본체이고,
[body-markdown-block-patch.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/body-markdown-block-patch.js)는
Story Contract v2 본문의 블록 단위 수리를 위한 가상 포인터 리졸버입니다(T6, #1152).
둘 다 파일 읽기·쓰기도, LLM 호출도, 공유 상태도 없는 순수 변환 코드입니다.

## 핵심 동작 세 가지

### 1. 위반 잡아내기

`checkRepairPatchContract(baseEditor, repairedEditor)`가 합니다.
마지막으로 유효했던 editor와 repair된 editor를 비교해 위반을 모두 보고합니다.

잡아내는 것은 다음과 같습니다.

- section 개수 변경
- section 추가·삭제(stable key 기준)
- section 순서 변경
- 보호 필드 변경 — `source_candidate_hash`, source binding의 title과 url, `coverage_type`,
  `published_date`, `candidate_id`

반대로 headline, category, body, `verified_facts` 같은 독자가 읽는 글은 **일부러 보호하지 않습니다.**
이런 것은 고쳐도 되는 텍스트이기 때문입니다.

### 2. 허용된 패치만 적용하기

`applyRepairPatches(baseEditor, patches)`가 합니다. field 단위 `replace` 패치를 적용합니다.
단 패치 경로의 최상위가 `article_sections`나 `public_article`일 때만 허용합니다(`PATCHABLE_SECTION_ROOTS`).

적용 방식이 중요합니다. **패치를 모두 먼저 검증하고, 하나라도 규칙에 어긋나면 base를 그대로 돌려줍니다.**
바꾸기 전에 실패하는 구조입니다. 그래서 계약을 어긴 패치가 결과물을 오염시킬 수 없습니다.

### 3. v2 본문의 블록 단위 수리 (body-markdown-block-patch.js)

repair LLM은 v2 본문을 `/public_article/body_markdown/blocks/{i}` **가상 포인터**로 블록 단위
수리할 수 있습니다. 이 포인터는 실제 JSON 경로가 아니므로, `applyRepairPatches`에 넘기기 전에
이 모듈이 해석합니다: 정본 파서 `parseBodyBlocks`로 본문을 블록 배열화하고 i번째 블록을 patch
값으로 교체한 뒤, `/public_article/body_markdown` 전체 교체 patch로 변환합니다.

실패 정책이 핵심입니다. 블록 patch가 해석에 실패하면(인덱스 범위 밖, 타입 불일치, 본문 부재)
그 patch는 fail이고 **배치 전체가 거부됩니다.** 전체 필드 교체로 자동 폴백하지 않습니다 —
자동 폴백은 targeted repair가 금지한 identity-drift 형상(전체 재작성)의 재진입이기 때문입니다.
전체 필드 교체 후에는 lint 재실행(regression guard)이 새 위반을 만들면 전체 실패합니다.

## 왜 이렇게 만들었나

예전에는 orchestrator가 repair 모델이 다시 쓴 editor-JSON 전체를 그대로 받았습니다.
그리고 기사 정체성이 어긋난 것(identity drift)을 나중에 **탐지**만 했습니다. 불난 뒤 쓰는 화재 보고서였습니다.

이 모듈은 그것을 미리 막는 **방화벽(firewall)**으로 바꾼 것입니다.
위반은 `repair_patch_contract_violation` reason code로 드러납니다([[reason-codes-and-failure-modes]] 참고).

## 다른 layer와의 관계

이 layer는 [[generator-editor]]의 산출물을 입력으로 받고 출처 연결(source binding)을 지킵니다.
그 점에서 [[publish-safety-contract]]와 [[deterministic-selection-vs-llm]]의 코드 방어선과 같은 계열입니다.

> 주의: CLAUDE.md는 repair를 layer로만 짧게 언급합니다. 실제 코드를 기준으로 보면 repair layer의
> 구현 책임은 patch-contract와 v2 블록 리졸버 두 모듈에 한정됩니다.

## 구성 파일

- [repair-patch-contract.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/repair-patch-contract.js)
- [body-markdown-block-patch.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/body-markdown-block-patch.js)

---
**출처(repo 원본):** [src/generator/repair/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/repair/)  
*마지막 갱신: 2026-09-21*
