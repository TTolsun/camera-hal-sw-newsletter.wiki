# 결정론적 선정 vs LLM

이 저장소에서 LLM은 기사를 씁니다.

그런데 **무엇을 쓸지는 못 정합니다.**

이상하게 들리죠. 요즘 세상에 기사 고르는 일쯤은 LLM이 더 잘할 것 같은데요.
이 시스템은 일부러 그 권한을 주지 않았습니다.

왜 그랬는지가 이 페이지의 이야기입니다.
그리고 이건 이 저장소 설계에서 가장 중요한 구분이기도 합니다.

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

[src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/)의 `buildShortlistReport`가 이 일을 합니다.
순서는 이렇습니다.

1. 후보에 점수를 매긴다(`scoreCandidate`).
2. 중복을 없앤다.
3. 선정 기간(primary/fallback/reference)으로 나눈다.
4. `selectFinalArticlesFromPool`로 최종 main 기사를 고른다.

([newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js))

이 네 단계가 끝나야 LLM이 등장합니다.

## LLM은 원본을 보지 못합니다

여기가 재미있는 대목입니다.

LLM에게 기사 후보를 통째로 넘기지 않습니다.
[article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)의 `buildArticleCapsuleReport`가
`article-capsules.json`이라는 **압축본**을 만들어 넘깁니다.

capsule 하나당 목표는 700-1200 token.

그 안에 담기는 건 셋입니다.

- 잘라낸 본문 텍스트(`compactText`).
- `main_article_readiness` 차단 사유와 `do_not_claim` 제약.
- 출처 품질 필드.

두 번째를 다시 보세요.

**"이건 주장하면 안 된다"를 미리 적어서 함께 보냅니다.**

LLM이 실수하고 나서 잡는 게 아닙니다.
실수할 수 있는 재료를 애초에 손에 쥐여주지 않는 쪽에 가깝습니다.

## 그래서 LLM은 결정을 되돌릴 수 없습니다

LLM(기본값 Gemini)이 하는 일은 이겁니다.
capsule을 받아 내용을 보강하고 초안을 씁니다.

그게 전부입니다.

- 점수와 선정 결과를 뒤집을 수 없습니다.
- capsule에 미리 적힌 차단 사유는 그대로 남아 발행 가능 여부의 근거가 됩니다.
- 출처 연결과 hard blocker의 **최종 방어선은 결정론적 validator**입니다.

문지기가 앞에 하나, 뒤에 하나 있는 셈입니다.

## 그런데 경계가 한 번 움직였습니다

원래 원칙은 단순했습니다.
"무엇을 main으로 낼지는 전부 코드가 정한다."

[[coverage-authority]]가 이걸 좁게 다시 그었습니다(#724).

지금은 이렇게 나뉩니다.

- **여전히 코드가 정하는 것** — 발행 가능한 main 기사 *자격*.
  출처 연결, 근거, 최신성, 상한, 하한, 금지 분류.
- **LLM이 제안하는 것** — 코드가 **이미 허용한 범위 안에서** 등급을 다시 배치하는 것.
  이 뉴스를 `main`으로 크게 다룰지, `short`으로 짧게 언급할지, `reference`로 남길지, `exclude`할지.

핵심은 "허용한 범위 안에서"입니다.

편집자에게 지면 배치를 맡기되, 애초에 실을 수 없는 기사는 책상에 올려주지 않는 것과 같습니다.

그리고 **제안은 제안일 뿐입니다.**
[coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의 재조정기가
승급 자격을 확인하고, 상한을 넘으면 자르고, 하한에 못 미치면 채웁니다.

이 권한은 켜고 끄는 설정도 없습니다. 항상 켜져 있습니다(PR #769로 무조건화).

## 남는 이야기

이 설계가 답하는 질문은 "LLM을 믿을 수 있는가"가 아닙니다.

**"틀렸을 때 무엇이 무너지는가"**입니다.

문장이 어색하면 읽기 불편할 뿐입니다. 고치면 됩니다.
출처 없는 기사가 나가면 뉴스레터의 신뢰가 무너집니다. 되돌릴 수 없습니다.

그래서 앞쪽은 LLM에게 열어주고, 뒤쪽은 코드가 잠갔습니다.

관련: [[generator-select]](선정 코드), [[generator-validate]](결정론적 최종 방어선), [[coverage-authority]](무조건 경계 재정의), [[pipeline]], [[quality-gate-llm-handoff]].

---
**출처(repo 원본):** [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)  
*마지막 갱신: 2026-07-16*
