# 리뷰 PR 기반 발행 흐름

이 파이프라인은 거의 전부 자동입니다.

수집도, 소스 발굴도, 기사 작성도, 검증도, PR을 만드는 것까지도.
매주 월요일 아침에 알아서 돕니다.

딱 한 걸음만 자동이 아닙니다.

**자동화는 뉴스레터를 검토용 PR까지만 만듭니다. 발행 버튼은 사람이 누릅니다.**

실제 발행(뉴스레터 공개)은 사람이 승인한 PR을 `main`에 merge할 때만 일어납니다.
**어떤 단계도 뉴스레터를 `main`에 자동 발행하지 않습니다.**

## 월요일 아침에 세 단계가 순서대로 돕니다

[00 워크플로](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml)가 하위 워크플로를 부릅니다.
예약 시각과 이미 발행한 주를 확인하는 방법은 [[github-workflows]]에 있습니다.

```
collect -> discover -> generate
```

가운데 discover는 성격이 좀 다릅니다.

**있으면 좋은 보강 단계**입니다. 실패해도 generate를 막지 않습니다
(`always() && needs.collect.result == 'success'`).

그리고 마지막 **generate**가 발행 PR을 만드는
[.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)를 부릅니다.

여기서 예외처럼 보이는 게 하나 있습니다.

**앞의 두 단계는 `main`에 바로 커밋합니다.**
자동 실행(`auto_mode: true`)일 때 수집과 소스 발굴은 후보·발굴 산출물을 PR 없이 `main`에 push합니다.
파일명의 `-pr`은 수동 실행 경로의 이름일 뿐입니다.

그래도 예외가 아닙니다.
그 산출물은 기사가 아니라 다음 단계가 읽을 입력이니까요.

사람이 검토하는 대상은 기사이고, 기사는 여전히 PR로만 들어옵니다.

## PR은 만들되, `main`은 건드리지 않습니다

editor PR workflow는 모든 작업 branch와 PR을 `ref: main`을 기준(base)으로 만들 뿐,
**`main`에 직접 push하지 않습니다.**

몇 가지 장치가 더 있습니다.

- `Generate newsletter with approved candidate artifact` 단계는 `continue-on-error: true`입니다.
  **LLM이 실패해도 job을 죽이지 않고** 진단용 자료를 남깁니다.
- PR은 `review_pr_ready == 'true'`이고 재발행 차단(`republish_blocked`)에 걸리지 않을 때만
  `peter-evans/create-pull-request`로 만듭니다. 재발행 차단은 그 호가 이미 발행돼 있을 때
  걸립니다([[github-workflows]]).
- 커밋할 파일은 `print-retention-commit-allowlist.js`가 정한 허용 목록만 담습니다.
- PR 본문은 `build-newsroom-pr-body.js`가 만들고 `validate-pr-body.js`가 검증합니다.

## 그런데 PR이 생겼다고 발행해도 되는 게 아닙니다

여기가 이 흐름에서 가장 헷갈리는 지점입니다.

**PR 생성 성공 ≠ 발행 준비 완료**(PR-creation success ≠ publish-ready).

[publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js)의 판정을 두 단계로 나눠 확인합니다.

첫 단계에서 `computeArtifactFinalPublishReady`는 필요한 보고서의 상태와 선정 결과를 확인합니다.
품질이 `PASS`이고 점수가 기준 이상이어야 합니다. 사실 확인 결과도 `PASS`여야 하고
`must_fix`와 출처 누락이 각각 0건이어야 합니다. 낡은 주장 검사에서 `NEEDS_FIX`나
중대 오류가 없어야 합니다. 검토용으로 남긴 수선 실패도 발행 준비로 인정하지 않습니다.

두 번째 단계는 `computeFinalPublishReady`입니다. 산출물 판정에 생성 후 검증과 이미지 감사 결과를
더합니다. [03 워크플로](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)는 중간 판정 뒤에
이미지를 감사하므로 PR 본문과 라벨을 만들 때 감사 결과까지 결합합니다. 감사 취소나 건너뛰기는
성공으로 인정하지 않습니다. 감사 결과를 보고하지 않는 로컬 실행의 예외는
[publication-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/publication-mode.js)의 `imageAuditGatePassed`에 있습니다.

## 결과는 label로 드러납니다

공개 파일이 준비됐지만 추가 검토가 필요하면 `review-only-publication`입니다.
`diagnostics-only`는 merge해도 공개할 기사가 없는 PR입니다. 정확한 분기 순서는
[[github-workflows]]에서 확인하세요.

## 남는 것

자동화가 여기서 하는 일은 결국 하나입니다.

사람이 merge한 뒤에는 [[agents-workflows]]의 기준으로 실제 주간호 파일과 인덱스를 확인합니다.
한국어 원본을 반영한 뒤에는 [[generator-translate]]의 영문 PR도 따로 검토합니다.

## 바뀌어 온 과정

- 데일리에서 위클리로 전환했습니다(#574).
- workflow 파일명을 도메인 우선 번호 체계로 바꿨습니다(#669).

관련 문서: [[github-workflows]], [[generator-publish]], [[publish-safety-contract]], [[reason-codes-and-failure-modes]], [[deterministic-selection-vs-llm]].

---
**출처(repo 원본):** [.github/workflows/newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml) · [src/generator/publish/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/publish/) · [src/shared/common/publication-mode.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/publication-mode.js)  
*마지막 갱신: 2026-12-15*
