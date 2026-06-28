# src/generator/diagnostics

`src/generator/diagnostics`는 생성 파이프라인의 source·신호 품질을 분석해 진단 리포트를 만드는 하위 디렉터리다.

- source 효과·품질: [source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis.js)와 `source-effectiveness-report.js`가 source별 후보 기여·자격(eligibility)을 진단하고, `source-quality-diagnosis-labels.ko.js`가 한국어 라벨을 제공한다.
- HAL 신호 품질: [hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js)가 main article 신호 점검과 선택 부족 힌트를 담은 품질 리포트를 만든다.
- 공통 헬퍼: `diagnostics-helpers.js`·`evidence-pack-summary.js`가 후보 텍스트·증거 요약 유틸을 제공한다.
- 관련: deterministic 선택은 [[generator-select]], 실패 분류·코드는 [[reason-codes-and-failure-modes]], 품질 판정 흐름은 [[quality-gate-llm-handoff]] 참고.

## 구성 파일

- [diagnostics-helpers.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/diagnostics-helpers.js)
- [evidence-pack-summary.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/evidence-pack-summary.js)
- [hal-signal-quality-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/hal-signal-quality-report.js)
- [source-effectiveness-report.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-effectiveness-report.js)
- [source-quality-diagnosis-labels.ko.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis-labels.ko.js)
- [source-quality-diagnosis.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/source-quality-diagnosis.js)

---
**출처(repo 원본):** [src/generator/diagnostics/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/diagnostics/)  
*마지막 갱신: 2026-06-28*
