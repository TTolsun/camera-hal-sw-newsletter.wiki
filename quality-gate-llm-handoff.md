# 품질 게이트의 LLM 이전

한때 이 저장소는 **글이 좋은지를** 점수로 매겼습니다.

100점에서 시작해, 마음에 안 드는 게 보이면 깎았습니다.
HAL 경계 논의가 얕다, 검증 체크리스트가 부실하다.

지금 그 감점은 없습니다.

글이 쓸 만한지 판정하는 일은 fact-checker(LLM)에게 넘어갔고,
코드는 답이 분명한 것만 검사합니다.

다만 **점수 자체가 사라진 건 아닙니다.** 여기가 자주 오해받는 대목입니다.
`score`는 지금도 계산되고, `threshold`(`60`)도 살아 있는 값입니다.
어디에 쓰이고 어디에 안 쓰이는지는 아래 "그래서 threshold는 죽었나"에서 정확히 가릅니다.

왜 이렇게 됐을까요.

## 코드는 "좋은 글"을 몰랐습니다

생각해보면 당연한 일이었습니다.

"이 기사가 카메라 HAL 엔지니어에게 쓸모 있나?"
이건 규칙으로 셀 수 있는 질문이 아닙니다.

깊이를 어떻게 점수로 잽니까.
체크리스트가 몇 개 있으면 충실한 겁니까.

코드가 할 수 있었던 건 그럴듯한 대리 지표를 세는 것뿐이었습니다.
그리고 대리 지표는, 늘 그렇듯, 진짜를 대신하지 못했습니다.

## 그래서 판정을 넘겼습니다

기사별 판정은 `factCheck.article_quality[].publishable`에 남습니다.
처음에 통과한 기사도 [추가 원문 대조](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js)에서 탈락할 수 있습니다.
예를 들어 확인할 방법을 설명했다고 답해도 조건과 관찰 대상, 결과 해석을 뒷받침할 공개 문단을 짚지 못하면 막힙니다.
두 판정이 있는 기사는 둘 다 통과해야 합니다. 추가 검토로 기존 실패를 지울 수 없습니다.
결과를 합치는 과정은 [[generator-quality]]에서 설명합니다.

대신 코드는 자기가 잘하는 것만 남겼습니다.

출처 URL이 제대로 연결됐는가.
후보가 선정될 자격이 있었는가.
bucket 구성이 정책에 맞는가.
근거보다 세게 말한 곳은 없는가.
주장이 출처에 묶여 있는가.

전부 **답이 분명한** 질문입니다.
확실하지 않으면 막습니다. 그게 안전한 쪽이니까요.

## 관문은 점수가 아니라 참/거짓입니다

`determineQualityStatus`가 보는 건 네 가지입니다.

- source gap이 0인가
- fact-check `must_fix`가 없는가
- 차단성 감점이 0인가
- `publishable=false`인 기사가 없는가

넷 다 참이면 통과. 하나라도 거짓이면 탈락.
그 사이는 없습니다.

**여기에 점수는 안 들어갑니다.** 이 판정만 놓고 보면 "60점을 넘겼는가"는 묻지 않습니다.

## 그래서 threshold는 죽었나 (아니요)

여기가 이 페이지에서 가장 헷갈리는 곳입니다. 답부터 말하면 **`threshold: 60`은 살아 있습니다.**

방금 본 `determineQualityStatus`가 threshold를 안 쓸 뿐입니다.
다른 단계에서는 다음과 같이 점수를 씁니다.

| 쓰는 곳 | 무엇을 하나 |
| --- | --- |
| [publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js) | 산출물의 발행 준비 조건에 `score >= threshold`를 포함합니다 |
| [validate-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-quality.js) | 엄격 검증에서는 기준 미달, PASS 실패, 정책보다 낮은 기준값을 차단합니다. 과거 자료 검증에서는 해당 항목을 경고로 남깁니다 |
| [생성 단계](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) | 품질 상태가 PASS이고 점수가 기준 이상이면 재시도 반복을 끝냅니다 |

그러니 정확한 문장은 이렇습니다.

- **품질 관문의 PASS/NEEDS_FIX 판정** — 점수를 안 봅니다. 참/거짓 AND입니다.
- **산출물의 발행 준비** — 품질 통과에 더해 보고서의 점수 기준도 만족해야 합니다. 기준값의 정본은 [[newsletter-policy-json]]입니다.

## 막는 것과 알려주는 것을 구분했습니다

모든 지적이 발행을 막지는 않습니다.

fact-checker는 자기 판정에 확신도를 함께 적습니다(#654).
high, medium, low. 아니면 `unspecified`.

이건 참고용입니다.
"확신 없이 막은 건 아닌지" 사람이 알아보라고 붙여둔 것이지,
차단 여부를 바꾸지는 않습니다.

이미지 fallback 감점도 마찬가지입니다.
1점짜리고, 막지 않습니다. 보고만 됩니다.

막을 것과 알려줄 것.
이 둘을 섞지 않는 게 이 설계의 요령입니다.

## 마지막으로 한 번 더 봅니다

[워크플로 03](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)은 `public_newsletter_ready`가 참이면 PR 생성 전에
`validate:post-generation`을 실행해 결과를 최종 발행 판정으로 넘깁니다. 여기서 `validate-llm-publication-quality.js`가
주간 인덱스와 `issue.json`의 발행 주를 확인하고 공개 Markdown과 HTML을 LLM에 전달합니다.
대상 날짜가 지정되지 않으면 이 검사를 건너뜁니다.

judge가 지적을 냅니다.
P1과 P2, 정해진 등급에 없는 응답은 검증을 막습니다. P3는 다듬기를 위한 참고 의견입니다.

`overall_pass=true`가 아니거나 차단 지적이 있으면, 검증은 실패합니다.

## 남는 질문

이 이야기의 교훈은 "LLM에게 맡기자"가 아닙니다.

정반대에 가깝습니다.

**셀 수 있는 것은 코드가 세고, 셀 수 없는 것만 넘겼습니다.**
그리고 넘긴 뒤에도 출처와 근거는 여전히 코드가 지킵니다.

무엇을 자동화할 수 있는가보다,
무엇을 자동화하면 안 되는가를 먼저 정한 결정이었습니다.

연결: [[generator-quality]], [[generator-validate]], [[deterministic-selection-vs-llm]], [[review-pr-publish-flow]].

관련 원본 파일: [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js), [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js), [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js).

---
**출처(repo 원본):** [src/generator/quality/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/quality/) · [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js) · [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js) · [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js) · [src/generator/publish/publish-status.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publish-status.js) · [src/generator/validate/validate-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-quality.js) · [src/generator/publish/gemini-newsroom-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/gemini-newsroom-newsletter.js) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml)  
*마지막 갱신: 2026-12-15*
