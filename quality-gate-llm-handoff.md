# 품질 게이트의 LLM 이전

**"이 기사가 카메라 엔지니어에게 쓸모 있는가"를 코드가 점수로 매기는 일을 그만두고,
fact-checker(LLM)에게 넘긴 이야기**입니다. 코드는 안전 검사만 맡습니다.

이유는 단순합니다. 글이 쓸 만한지는 규칙으로 점수화하기 어렵고, 그런 점수는 진짜 품질을
반영하지 못했기 때문입니다. 대신 코드는 **답이 분명한 것**(출처가 있는가, 근거가 붙어 있는가)만
검사합니다.

## 합격 판정은 점수가 아니라 참/거짓이다

`newsletter-quality.js`의 `determineQualityStatus`는 **기준 점수로 합격을 가르지 않습니다.**

`score`와 `threshold` 값은 리포트에 기록은 되지만, 관문 판정에는 쓰이지 않습니다.
합격 조건은 다음 넷을 모두 만족하는 것입니다(단순 AND).

- source gap이 0이다.
- fact-check `must_fix`가 없다.
- 차단성 감점(blocking deduction)이 0이다.
- `publishable=false`인 기사가 없다.

> **표기 주의.** CLAUDE.md는 "품질 점수 전부 삭제"라고 적습니다. 코드를 보면 `score` 자체는
> 여전히 계산되고 기록됩니다. **판정에 쓰이지 않을 뿐**이라고 이해해야 정확합니다.

## 글의 품질은 LLM이 판정한다

편집 품질은 `factCheck.article_quality[].publishable`로 들어옵니다. 이건 LLM의 판정입니다.

코드는 그 참/거짓 값만 읽어 `unpublishable_articles`로 드러냅니다.
HAL 경계 논의가 깊은지, 검증 체크리스트가 충실한지 같은 **편집적 판단은 감점 규칙에서
빠졌습니다**(`quality-deduction-rules.js`의 cameraX·linked-evidence 주석 참고).

`unpublishable_articles`의 각 항목에는 fact-checker가 스스로 매긴 확신도(`confidence`)도
함께 실립니다(#654). 값은 high/medium/low이고, 그 외에는 `unspecified`입니다
(`newsletter-quality.js`의 `VERDICT_CONFIDENCE_LEVELS`/`normalizeVerdictConfidence`).

이 확신도는 **참고용입니다.** 확신이 낮은 차단을 사람이 알아보라고 노출할 뿐,
기사 차단 여부(참/거짓 관문)는 바꾸지 않습니다.

## 코드에 남은 감점은 안전 계약이 중심이다

코드가 계속 검사하는 것들입니다. 이들은 **확실하지 않으면 막는 쪽**(fail-closed)이라
합격을 저지합니다.

- 출처 URL 연결과 유효성
- 후보 선정 적격성(`candidateSelectionViolation`)
- 구성 정책(bucket 개수)
- linked-evidence의 과장된 주장
- claim과 출처의 연결

반대로 **이미지 fallback 감점은 막지 않습니다.** 1점짜리 참고 감점이고
(`options.blocking:false`), 관문 합격에 영향을 주지 않고 보고만 됩니다.
`determineQualityStatus`가 차단성 감점만 보기 때문입니다.

## 발행 뒤에 한 번 더: LLM judge

`validate-llm-publication-quality.js`는 **발행 후 단계**입니다.
편집 중간 draft가 아니라 **최종 렌더된 공개 Markdown/HTML**을 LLM judge에게 넘깁니다.

judge가 낸 지적 중 review PR 생성을 막는 것은 P1/P2(그리고 허용되지 않은 severity)뿐입니다.
P3는 막지 않는 다듬기 제안입니다.
`overall_pass=true`가 아니거나 차단 지적이 있으면 검증이 실패합니다.

연결: [[generator-quality]], [[generator-validate]], [[deterministic-selection-vs-llm]], [[review-pr-publish-flow]].

관련 원본 파일: [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js), [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js), [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js).

---
**출처(repo 원본):** [src/generator/quality/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/) · [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js) · [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js) · [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js)  
*마지막 갱신: 2026-07-16*
