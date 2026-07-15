# 결정론적 선정 vs LLM

이 시스템에서 **코드가 정하는 일**과 **LLM이 정하는 일**의 경계입니다.
이 저장소의 설계에서 가장 중요한 구분이라 먼저 이해할 가치가 있습니다.

한 줄로 말하면 이렇습니다.

> **누가 기사가 될 자격이 있는지는 코드가 정한다. LLM은 그 안에서 글을 채운다.**

여기서 "결정론적(deterministic)"은 같은 입력이면 늘 같은 결과가 나온다는 뜻이고,
실제로는 **LLM이 끼지 않는다**는 뜻으로 씁니다. ([[glossary]])

## 코드가 정하는 것: main 기사 자격

무엇이 main 기사가 될 **자격**이 있는지는 코드가 정합니다. 판단 근거는 다음입니다.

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

## LLM에게는 압축본만 넘어간다

선정 결과는 [article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js)의
`buildArticleCapsuleReport`가 `article-capsules.json`으로 압축합니다.
capsule 하나당 약 700-1200 token을 목표로 합니다.

capsule에 담기는 것은 세 가지입니다.

- 잘라낸 본문 텍스트(`compactText`).
- `main_article_readiness` 차단 사유와 `do_not_claim` 제약. 즉 **"이건 주장하면 안 된다"를
  미리 실어 보냅니다.**
- 출처 품질 필드.

## LLM은 결정을 되돌릴 수 없다

LLM(기본값 Gemini)은 이 capsule을 받아 내용을 보강하고 초안을 씁니다. 그게 전부입니다.

- LLM은 점수와 선정 결과를 뒤집을 수 없습니다.
- capsule이 미리 표시해 둔 차단 사유는 그대로 남아 발행 가능 여부의 근거가 됩니다.
- 출처 연결과 hard blocker의 **최종 방어선은 결정론적 validator**입니다.

## 경계가 한 번 좁게 다시 그어졌다

[[coverage-authority]]가 위 원칙을 좁게 재정의했습니다(#724). 지금은 이렇게 나뉩니다.

- **여전히 코드가 정하는 것** — 발행 가능한 main 기사 *자격*
  (출처 연결·근거·최신성·상한·하한·금지 분류).
- **LLM이 제안하는 것** — 코드가 이미 허용한 범위 *안에서* coverage 등급을 다시 배치하는 것.
  즉 `main`/`short`/`reference`/`exclude` 중 무엇으로 다룰지를 editorial-plan이 제안합니다.

**제안은 제안일 뿐입니다.** [coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js)의
결정론 재조정기가 승급 자격 확인, 상한 자르기, 발행 하한 채우기로 규칙을 강제합니다.

이 권한은 켜고 끄는 설정 없이 항상 켜져 있습니다(PR #769로 무조건화).

관련: [[generator-select]](선정 코드), [[generator-validate]](결정론적 최종 방어선), [[coverage-authority]](무조건 경계 재정의), [[pipeline]], [[quality-gate-llm-handoff]].

---
**출처(repo 원본):** [src/generator/select/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/) · [src/generator/select/newsroom-selection.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/newsroom-selection.js) · [src/generator/select/article-capsules.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/article-capsules.js) · [src/generator/select/coverage-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/select/coverage-reconciliation.js) · [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)  
*마지막 갱신: 2026-07-16*
