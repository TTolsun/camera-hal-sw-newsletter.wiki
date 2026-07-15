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

지금 "이 기사 쓸 만한가"를 정하는 건 fact-checker(LLM)입니다.

`factCheck.article_quality[].publishable`.
이 참/거짓 하나가 판정입니다.

코드는 그 값을 읽어서 `unpublishable_articles`에 담을 뿐입니다.
깊이가 어떻고 충실도가 어떻고는 감점 규칙에서 아예 빠졌습니다.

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
**그 위층에서는 씁니다.** 코드로 확인한 사용처는 넷입니다(2026-07-16 확인).

| 쓰는 곳 | 무엇을 하나 |
| --- | --- |
| `publish-status.js`의 `quality_score_meets_threshold` | `score >= threshold`를 **발행 준비 AND 조건 하나로** 넣습니다. 하나라도 거짓이면 `final_publish_ready`가 안 됩니다 |
| `validate-quality.js` | `score < threshold`거나 status가 `PASS`가 아니면 **검증을 실패**시킵니다 |
| `validate-quality.js`의 하향 방지 가드 | 리포트의 `threshold`가 **정책값보다 낮으면 실패**시킵니다 |
| `gemini-newsroom-newsletter.js` | `status === 'PASS' && score >= threshold`일 때 **재시도 루프를 멈춥니다** |

그러니 정확한 문장은 이렇습니다.

- **품질 관문의 PASS/NEEDS_FIX 판정** — 점수를 안 봅니다. 참/거짓 AND입니다.
- **발행 준비(`final_publish_ready`)** — 위 PASS에 더해 `score >= 60`도 만족해야 합니다.

세 번째 줄을 다시 보세요. 기준을 낮춰 통과시키는 건 이 저장소의 금지 조항인데,
그게 정신론이 아니라 **코드로 막혀 있습니다.** 리포트가 자기 threshold를 60보다 낮게 들고 오면
검증이 실패합니다.

> **표기 주의 둘.**
> CLAUDE.md는 "품질 점수 전부 삭제"라고 적지만, 코드에는 `score`가 남아 계산·기록됩니다.
> 사라진 것은 **글의 깊이를 점수로 매기던 감점 규칙**이지 점수 체계 전체가 아닙니다.
>
> `src/AGENTS.md`는 "publish gate는 numeric threshold가 아니라 boolean"이라고 적습니다.
> 이건 **품질 관문의 PASS 판정**을 말합니다. 그보다 위층인 발행 준비 판정은
> `score >= threshold`를 AND 조건으로 포함하므로, 두 문장은 서로 다른 층을 가리킵니다.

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

`validate-llm-publication-quality.js`는 발행 **후** 단계입니다.

편집 중간 draft가 아니라, 최종으로 렌더된 공개 Markdown과 HTML을 봅니다.
독자가 볼 그 화면 그대로를 LLM judge에게 넘기는 겁니다.

judge가 지적을 냅니다.
P1, P2면 review PR 생성을 막습니다.
P3면 막지 않습니다. 그냥 다듬으면 좋을 것들입니다.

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
**출처(repo 원본):** [src/generator/quality/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/) · [src/generator/quality/newsletter-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/newsletter-quality.js) · [src/generator/quality/quality-deduction-rules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/quality-deduction-rules.js) · [src/generator/validate/validate-llm-publication-quality.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-llm-publication-quality.js)  
*마지막 갱신: 2026-07-16*
