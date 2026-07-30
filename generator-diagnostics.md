# src/generator/diagnostics

## 이 디렉터리는 무엇인가

뉴스레터를 만드는 과정이 잘 돌아가는지 **들여다보는 리포트**를 만드는 곳입니다.
뉴스레터 자체를 만들지는 않습니다. 어느 출처가 쓸모 있었는지, 신호 품질이 괜찮았는지를
분석해 진단 리포트로 남깁니다. 용어가 낯설면 [[glossary]]를 보세요.

## 무엇을 진단하나

- **source 효과와 품질** — [source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis.js)와
  `source-effectiveness-report.js`가 출처별로 후보를 얼마나 기여했는지와 자격(eligibility)을
  진단합니다. 한국어 라벨은 `source-quality-diagnosis-labels.ko.js`가 붙입니다.
- **HAL 신호 품질** — [hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js)가
  품질 리포트를 만듭니다. main article 신호 점검과, 선택이 부족할 때의 힌트가 담깁니다.
  이 리포트가 무엇을 재고 무엇을 막지 않는지는 [[hal-signal-quality]]에 있습니다.
- **공통 헬퍼** — `diagnostics-helpers.js`와 `evidence-pack-summary.js`가 후보 텍스트와 근거 요약
  유틸을 제공합니다.

## 관련 페이지

결정론적 선택은 [[generator-select]], 실패 분류와 코드는 [[reason-codes-and-failure-modes]],
품질 판정 흐름은 [[quality-gate-llm-handoff]]를 참고하세요.

## 구성 파일

- [diagnostics-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/diagnostics-helpers.js)
- [evidence-pack-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/evidence-pack-summary.js)
- [hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js)
- [source-effectiveness-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-effectiveness-report.js)
- [source-quality-diagnosis-labels.ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis-labels.ko.js)
- [source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis.js)

---
**출처(repo 원본):** [src/generator/diagnostics/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/)  
*마지막 갱신: 2026-07-31*
