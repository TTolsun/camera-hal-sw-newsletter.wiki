# 품질 게이트의 LLM 이전

코드 기반의 편집 품질/깊이 점수는 사실상 제거되었고, 기사가 Camera HAL SW 엔지니어에게 유용한지의 판정은 fact-checker(LLM)에게 넘어갔다. 결정론 코드는 안전 검사만 담당한다.

- `newsletter-quality.js`의 `determineQualityStatus`는 numeric threshold로 합격을 가르지 않는다. `score`/`threshold` 값은 리포트에 기록되지만 게이트에는 쓰이지 않고, 합격 여부는 (source gap 0) AND (fact-check must_fix 없음) AND (blocking deduction 0) AND (`publishable=false` 기사 없음)의 단순 boolean AND다. 따라서 CLAUDE.md가 "품질 점수 전부 삭제"라고 적은 부분은 코드상 score 자체는 계산·기록되나 판정에 쓰이지 않는다는 뜻으로 이해하면 정확하다.
- 편집 품질은 `factCheck.article_quality[].publishable` (LLM 판정)으로 들어온다. 결정론 코드는 그 boolean만 읽어 `unpublishable_articles`로 노출하고, HAL-경계 논의 깊이·검증 체크리스트 충실도 같은 편집적 판단은 deduction에서 빠졌다(`quality-deduction-rules.js`의 cameraX·linked-evidence 주석 참고). #654로 각 `unpublishable_articles` 항목에는 fact-checker의 `confidence` self-assessment(high/medium/low, 그 외 `unspecified`; `newsletter-quality.js`의 `VERDICT_CONFIDENCE_LEVELS`/`normalizeVerdictConfidence`)도 함께 실린다 — 저신뢰·경계 차단을 사람이 알아보도록 노출하는 advisory일 뿐, 기사 차단 여부(boolean 게이트)는 바꾸지 않는다.
- 남은 결정론 deduction은 안전 계약이 중심이다: source URL 바인딩/유효성, 후보 선정 적격성(`candidateSelectionViolation`), composition 정책(bucket 개수), linked-evidence overclaim, claim-source 바인딩은 fail-closed(blocking)로 합격을 막는다. 반면 이미지 fallback deduction은 비차단 soft deduction(1점, `options.blocking:false`)이라 게이트 합격에는 영향을 주지 않고 보고만 된다(`determineQualityStatus`는 blocking deduction만 본다).
- `validate-llm-publication-quality.js`는 발행 후 단계로, 최종 렌더된 공개 Markdown/HTML(편집 중간 draft가 아니라)을 LLM judge에 넘긴다. judge가 반환한 issue 중 P1/P2(또는 미허용 severity)만 review PR 생성을 막고, P3는 비차단 polish로 둔다. `overall_pass=true`가 아니거나 차단 issue가 있으면 검증이 실패한다.

연결: [[generator-quality]], [[generator-validate]], [[deterministic-selection-vs-llm]], [[review-pr-publish-flow]].

관련 원본 파일: [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js), [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js), [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js).

---
**출처(repo 원본):** [src/generator/quality/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/) · [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js) · [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js) · [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js)  
*마지막 갱신: 2026-06-28*
