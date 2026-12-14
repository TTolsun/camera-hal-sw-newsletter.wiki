# config 기반 정책

README와 docs에 적힌 정책 문장들이 있습니다.

기사는 최대 몇 개인지, 며칠 이내 뉴스를 보는지 같은 것들이요.

그건 사람이 쓴 문장이 아닙니다. **만들어진 문장입니다.**

읽으라고 있는 것이지, 고치라고 있는 게 아닙니다.
거기를 고치면 정책은 안 바뀌고, 검증만 실패합니다.

왜 이렇게까지 할까요.

## 정본이 하나여야 하기 때문입니다

**기사 몇 개를 내는지, 며칠 이내 뉴스를 보는지 같은 값은 코드에 박혀 있지 않습니다.**
설정 파일 하나가 정본입니다.

정본은 [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json)입니다.
기사 개수, bucket(주제 분류), 선정 기간, quality 기준값, hard-fail 조건이 모두 이 JSON에 모여 있습니다.

값이 여기 하나에만 있으니, 값을 바꾸려면 여기를 열 수밖에 없습니다.
코드를 뒤질 필요도, 어느 쪽이 진짜인지 헷갈릴 일도 없습니다.

## 정책을 바꾸기 전에 구분할 것

주간호 전체의 기사 한도와 한 번의 선정에서 뽑을 기사 수는 별개입니다.
기사 한 건을 더 실으려면 먼저 어느 단계의 상한에 걸렸는지 살펴야 합니다.
정책별 키와 수치는 [[newsletter-policy-json]]에 모았습니다.

같은 점수라도 쓰임이 다릅니다. 선정 점수는 후보를 추리는 데 쓰고,
품질 기준값은 최종 발행 준비 상태를 계산할 때 검사합니다.
품질 관문이 안전 검사와 기사별 판정을 어떻게 합치는지는 [[quality-gate-llm-handoff]]에 있습니다.

## 출처 목록은 다른 파일에 있습니다

[src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json)은 위 정책과 별개인
**출처 목록(source registry)**입니다. 구성은 셋입니다.

- `schemaVersion:2`
- `sectionMap` — 카테고리를 뉴스레터 섹션으로 이어주는 표.
- `sources` — 출처 항목 배열. 현재 수는 `sources.length`로 확인합니다.

각 출처는 수집·검증에 쓰는 정보를 가집니다. `priority`, `reliability`, `mainArticlePolicy`,
`linkedEvidencePolicy` 등입니다.

## 그래서 JSON을 고쳤으면 문서를 다시 만들어야 합니다

README와 docs에 적힌 정책 텍스트는 **위 JSON에서 만들어 낸 결과물**입니다.
[정책 동기화 명령](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/sync-policy-docs.js)은
`newsletter-policy.json`을 읽어 정책 블록을 갱신합니다.
출처 목록만 바꿨다면 [[agents-src]]의 출처 검증 절차를 따릅니다.
발행 정책을 바꿨다면 다음 명령으로 문서를 다시 만듭니다.

```
npm.cmd run sync:policy-docs
```

`validate`에 포함된 `check:policy-docs`가 둘이 일치하는지 검사합니다.
안 맞으면 검증이 실패합니다.

이게 처음의 그 이야기입니다.

문서를 안 고치면 넘어가는 게 아니라, 검증이 막습니다.
문서만 고쳐도 마찬가지로 막힙니다.

## 남는 것

정본이 하나라는 건 사본을 없앤다는 뜻이 아닙니다.

README에도 docs에도 값은 여전히 적혀 있습니다. 사람은 그걸 읽습니다.

다만 그 사본을 **손으로 쓰지 않고 만들어 내고, 어긋나면 검증이 막습니다.**
정본을 하나로 만든 뒤, 그 하나에서 멀어지지 못하게 잠가둔 것입니다.

관련: [[deterministic-selection-vs-llm]], [[quality-gate-llm-handoff]], [[newsletter-policy-json]], [[agents-state]].

---
**출처(repo 원본):** [src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) · [src/shared/data/news-sources.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/data/news-sources.json) · [src/shared/common/newsletter-policy.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/newsletter-policy.js) · [src/shared/tooling/cli/sync-policy-docs.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/tooling/cli/sync-policy-docs.js)  
*마지막 갱신: 2026-12-15*
