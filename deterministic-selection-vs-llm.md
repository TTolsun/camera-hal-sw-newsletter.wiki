# 결정론적 선정 vs LLM

LLM이 주요 기사로 추천해도 선정되지 않는 후보가 있습니다.
출처를 한 번도 확인하지 못한 예비 후보가 한 예입니다.
LLM은 기사 편성을 제안할 수 있고 코드는 어떤 후보가 그 제안을 받아들일 자격이 있는지 검사합니다.

## 먼저 "결정론적"이라는 말부터

이 wiki에서 **결정론적(deterministic)**은 같은 입력이면 늘 같은 결과가 나온다는 뜻입니다.

실제로는 더 단순한 뜻으로 씁니다.
**LLM이 끼지 않는다.** 코드가 정한다.

그게 전부입니다. ([[glossary]])

## 코드가 문지기입니다

무엇이 main 기사가 될 **자격**이 있는지는 코드가 정합니다.

기준은 넷입니다.

- 출처 연결(source-binding)
- 근거(evidence)
- 상한과 하한(cap/floor)
- 금지 분류(forbidden bucket)

[src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/select/)의 `buildShortlistReport`가 이 일을 합니다.
순서는 이렇습니다.

1. 후보에 점수를 매긴다(`scoreCandidate`).
2. 중복을 없앤다.
3. 대상 주를 기준으로 후보의 날짜를 분류한다([[generator-select]]).
4. `selectFinalArticlesFromPool`로 최초 편성을 만든다.

([newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js))

선정 안에서는 이 네 단계가 끝나야 LLM이 등장합니다.
선정에 들어오기 전 단계의 예외는 아래에서 다룹니다.

## 후보를 압축해서 건네는 이유

모든 수집 데이터를 그대로 넘기면 후보마다 허용된 근거와 제약이 섞일 수 있습니다.
[article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)의 `buildArticleCapsuleReport`가
`article-capsules.json`이라는 **압축본**을 만들어 넘깁니다.

capsule 하나당 목표는 700-1200 token.

대표적인 내용은 다음과 같습니다.

- 잘라낸 본문 텍스트(`compactText`).
- `main_article_readiness` 차단 사유와 `do_not_claim` 제약.
- 출처 품질 필드.

두 번째를 다시 보세요.

**"이건 주장하면 안 된다"를 미리 적어서 함께 보냅니다.**

기사를 검토할 때는 이 압축본의 요약만으로 사실을 확정할 수 없습니다.
[원문 대조](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js)는 해당 기사와 읽은 원문을 묶어서 봅니다.
원문에서 확인하지 못한 효과를 단정했거나 중요한 조건을 빠뜨리면 발행을 막을 수 있습니다.
출처 연결과 발행 차단 규칙은 계속 코드가 검사합니다.

## 그런데 경계가 한 번 움직였습니다

원래 원칙은 단순했습니다.
"무엇을 main으로 낼지는 전부 코드가 정한다."

[[coverage-authority]]가 이걸 좁게 다시 그었습니다(#724).

지금은 이렇게 나뉩니다.

- **여전히 코드가 정하는 것** — 발행 가능한 main 기사 *자격*.
  출처 연결, 근거, 최신성, 상한, 하한, 금지 분류.
- **LLM이 제안하는 것** — 주요 기사로 실을지 제외할지에 대한 편집 판단.
  현재 허용하는 등급과 참고자료 선정의 관계는 [[coverage-authority]]에서 확인합니다.

핵심은 "허용한 범위 안에서"입니다.

편집자에게 지면 배치를 맡기되, 애초에 실을 수 없는 기사는 책상에 올려주지 않는 것과 같습니다.

그리고 **제안은 제안일 뿐입니다.**
[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 재조정기가
승급 자격을 확인하고, 상한을 넘으면 자르고, 하한에 못 미치면 채웁니다.

이 권한은 켜고 끄는 설정도 없습니다. 항상 켜져 있습니다(PR #769로 무조건화).

## 앞문에도 LLM이 섰습니다

두 번째 움직임은 선정보다 앞, 수집 단계에서 일어났습니다.

수집 단계에서는 다음 단계로 보낼 후보를 최대 50건까지 추립니다.
이전에는 키워드 점수로 골랐습니다.
카메라 관련 낱말이 몇 개 들어 있는가로 줄을 세워 위에서 자르는 방식이었죠.

그런데 키워드 개수는 실무 가치를 재지 못했습니다.
2026-10-05 실행에서는 약 300건이 LLM이 보기도 전에 사라졌습니다.
그 안에 Claude Sonnet 5.5 출시 글과 LWN·Collabora의 카메라 글이 있었습니다.
반대로 대명사 "its"가 Camera ITS로 잡힌 고객 사례 글은 살아남았습니다.

이제는 후보가 상한을 넘을 때 LLM이 먼저 추립니다([[collector]], #1258).

원칙은 무너지지 않았습니다. 이유는 셋입니다.

- LLM은 "다음 단계로 넘길 후보"만 고릅니다. 여기서 고른 후보도 위의 코드 규칙을 똑같이 받습니다.
- LLM을 못 쓰면 예전 키워드 순서 결과를 그대로 씁니다. 수집이 LLM 때문에 멈추지 않습니다.
- LLM이 50건보다 적게 고르면 남은 자리는 키워드 순서로 채웁니다.

바뀐 것은 **무엇이 책상에 올라오는가**입니다.
**무엇이 실릴 자격이 있는가**는 그대로 코드 몫입니다.

## 남는 이야기

이 설계가 답하는 질문은 "LLM을 믿을 수 있는가"가 아닙니다.

**"틀렸을 때 무엇이 무너지는가"**입니다.

문장이 어색하면 읽기 불편할 뿐입니다. 고치면 됩니다.
출처 없는 기사가 나가면 뉴스레터의 신뢰가 무너집니다. 되돌릴 수 없습니다.

그래서 앞쪽은 LLM에게 열어주고, 뒤쪽은 코드가 잠갔습니다.

관련: [[generator-select]](선정 코드), [[collector]](수집 후보 LLM 1차 선별), [[generator-validate]](결정론적 최종 방어선), [[coverage-authority]](무조건 경계 재정의), [[pipeline]], [[quality-gate-llm-handoff]].

---
**출처(repo 원본):** [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/select/) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [src/shared/collect/candidate-triage.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/collect/candidate-triage.js) · [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md) · [src/generator/quality/article-source-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/quality/article-source-review.js)  
*마지막 갱신: 2026-12-15*
