# 품질 게이트의 LLM 이전

한때 이 저장소는 기사에 점수를 매겼습니다.

100점에서 시작해, 마음에 안 드는 게 보이면 깎았습니다.
HAL 경계 논의가 얕다, 검증 체크리스트가 부실하다.
그렇게 깎아서 60점을 넘으면 발행, 못 넘으면 탈락.

지금 그 점수는 없습니다.

정확히 말하면 **점수는 아직 계산됩니다.** 리포트에도 찍힙니다.
다만 아무도 그 값을 보고 발행을 정하지 않습니다.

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

여기서 중요한 게 하나 있습니다.
**"점수를 조금만 낮추면 통과한다"는 길 자체가 사라졌다는 것.**

기준을 낮춰 통과시키는 건 이 저장소의 금지 조항입니다.
관문을 참/거짓으로 바꾼 건, 그 유혹을 구조에서 없앤 셈입니다.

> **표기 주의.** CLAUDE.md는 "품질 점수 전부 삭제"라고 적습니다.
> 코드에는 `score`가 남아 있습니다. 계산도 되고 기록도 됩니다.
> **판정에 쓰이지 않을 뿐**입니다. 이렇게 읽어야 정확합니다.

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
