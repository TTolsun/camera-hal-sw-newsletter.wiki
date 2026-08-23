# reason code와 발행 실패 모드

발행이 막혔습니다.

이때 코드가 제일 먼저 하는 일은 원인을 고치는 게 아닙니다.
**이름을 붙이는 것**입니다.

그런데 그 이름은 아무것도 정하지 않습니다.

## 분류는 판정이 아닙니다

생성 중에 던져진 에러는
[generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js)가
진단용 문자열 두 개로 분류합니다.

**`failureStageFromError`** — 어느 단계에서 났는지 뽑습니다.
에러의 `stage` 속성이나 메시지 앞머리의 `[...]` 패턴에서 찾고, 없으면 `generation`으로 둡니다.

**`failureClassFromError`** — 어떤 부류인지 정합니다. 셋 중 하나입니다.

- `provider_failure` — provider 미구현이나 API 실패.
- `adapter_failure` — `LlmJsonParseError`, JSON이 아님, 빈 응답.
- `domain_validation_failure` — domain 검증 실패.

해당 없으면 빈 문자열입니다.

여기까지가 전부입니다.
**기사를 쓸 수 있는지 없는지는 여기서 정하지 않습니다.**
왜 막혔는지 기록하는 순수 변환일 뿐입니다.

이 구분이 왜 중요한지는 마지막에 다시 나옵니다.

## 정하는 건 따로 있습니다

발행 가능 여부는
[public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js)의
`classifyLatestPublicState`가 정합니다.

역할이 둘로 나뉩니다.

- 분류 규칙 자체는 순수 모듈
  [publication-state-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publication-state-schema.js)의
  `classifyPublicState`가 정의합니다.
- reconcile 쪽은 디스크 구조와 retention 해석을 더해서 그것을 호출합니다.

상태는 넷 중 하나입니다.

- `PUBLISH_READY`
- `REVIEW_ONLY_PUBLIC_CREATED`
- `DIAGNOSTICS_ONLY_BUT_KEEP_EXISTING_PUBLIC`
- `DIAGNOSTICS_ONLY`

## 무엇이 발행을 막나

diagnostics-only(발행 차단)는 `latestDiagnosticsOnly`가 잡아냅니다. 다음 중 하나면 해당합니다.

- `diagnostics_only`가 true다.
- 또는 publish/review-ready 플래그가 **모두 false**이면서, 생성 status가 다음 중 하나다:
  `NEEDS_FIX`, `QUALITY_NEEDS_FIX`, `UNDERFILLED_NEEDS_FIX`, `FAILED_REPAIR_REVIEWABLE`,
  `FAILED_RAW_ARTIFACT_VALIDATION`.

즉 **품질 관문 미통과, repair 실패, raw artifact 검증 실패**가 대표적인 발행 차단 원인입니다.

## 막지는 않지만 사람을 부르는 신호도 있습니다

모든 이상 신호가 발행을 막는 것은 아닙니다.

[orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)는
발행 가능 여부(`finalPublishReady`)와 사람 검토 요구(`editor_review_required`)를 따로 계산합니다.

다음 두 신호는 발행 가능 여부를 건드리지 않습니다.
대신 사람 검토를 **무조건** 켭니다.

- carry-forward status가 `missing_expected`·`invalid`·`overflow`인 경우.
  직전 주에서 이월할 후보가 유실됐거나 깨졌거나 잘렸다는 뜻입니다.
  이번 주 선정이 완전한 후보 풀 위에서 나온 결과가 아닐 수 있습니다.
- `weekly_output_status`가 `failed`인 경우.
  weekly upsert가 대상 주 불일치로 거부됐다는 뜻입니다([[weekly-newsletter-model]]).

산출물 자체는 멀쩡할 수 있으니 이것을 "발행 차단"이라고 부르면 코드보다 강한 서술이 됩니다.
차단이 아니라, 신호를 조용히 묻지 않고 사람 앞에 올려 두는 장치입니다.

## 막혔다고 사이트가 비지는 않습니다

발행이 막힌 것과 독자가 보는 화면이 망가지는 것은 다른 문제입니다.
복구 동작(`reconcilePublicState`)이 그 사이를 메웁니다.

| 상황 | 하는 일 |
| --- | --- |
| diagnostics-only인데 유효한 `public-retention.json`이 있다 | 이전 발행본을 그대로 노출(`RETAIN_EXISTING_EDITOR_APPROVED_PUBLIC`) |
| diagnostics-only인데 그게 없다 | `articles/data/newsletters.json`에서 해당 날짜 항목을 제거해 홈·아카이브에서 숨김(`HIDE_EXISTING_PUBLIC_ARTIFACT_...`) |
| retention이 있으나 무효다 | 무시하고 숨김(`INVALID_RETENTION_IGNORED`) |
| `review_publication_ready`인데 public 구조가 깨졌다 | index 항목 제거 |

살릴 근거가 있으면 이전 발행본을 남기고, 없으면 숨깁니다.
어중간한 걸 내보내지는 않습니다.

동시에 `syncArchivePublicationState`가 archive sidecar와 ledger를 맞춥니다.
단 **기존 항목이 기대 상태와 다르면 덮어쓰지 않고 conflict 에러를 던집니다**(확실하지 않으면 막는다).

최종 status는 repo에서 보이는 `generation-status.json`과 `.tmp/`에 원자적으로 기록됩니다.

## 이 페이지가 다루지 않는 것

> CLAUDE.md와 메모에 자주 나오는 `inferReasonCode` 같은 reason code는 **여기 두 파일이 아닙니다.**
> 강등·hard block 사유 코드는 [[shared-common]]의 `article-groups.js`가 정규화합니다.
> claim 이슈 사유 코드는 `quality/claim-issue-category.js`가 카테고리로 매핑합니다.
> PR body(`pr-body-*`)는 그 값을 읽어 보여줄 뿐입니다.
> 이 페이지의 두 파일은 "어떤 부류의 실패인가"와 "그래서 공개 상태를 어떻게 정리하는가"만 맡습니다.

## 그래서 발행 차단을 만나면

분류된 `failure_class`와 status를 보고 **둘 중 무엇인지부터 가르세요.**

1. 진짜로 쓸 수 없는 기사여서 막힌 것인가?
2. 쓸 수 있는 기사를 파이프라인이 막은 것인가?

여기서 맨 앞의 이야기가 돌아옵니다.

**분류는 판정이 아니라 기록이었습니다.**
코드는 "어느 단계에서, 어떤 부류로 막혔다"까지만 말해줍니다.
둘 중 무엇이었는지는 말해주지 않습니다. 말해줄 수 없으니까요.

그 갈림은 사람이 갈라야 합니다.
`failure_class`는 답이 아니라, 그 질문을 시작할 자리를 알려주는 표지입니다.

관련: [[generator-publish]], [[publish-safety-contract]], [[review-pr-publish-flow]], [[generator-quality]], [[state-stores]].

---
**출처(repo 원본):** [src/generator/publish/generation-failure-classification.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/generation-failure-classification.js) · [src/generator/publish/publication-state-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/publication-state-schema.js) · [src/generator/publish/public-state-reconciliation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/public-state-reconciliation.js) · [src/generator/publish/orchestrator-publish-decision.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/publish/orchestrator-publish-decision.js)  
*마지막 갱신: 2026-08-23*
