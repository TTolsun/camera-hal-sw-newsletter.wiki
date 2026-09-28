# GitHub Actions 워크플로

뉴스레터를 만드는 일을 **자동으로 돌려 주는 스크립트들**입니다. GitHub가 정해진 시각에 실행하거나,
사람이 버튼을 눌러 실행합니다.

`.github/workflows/`에는 여덟 개가 있습니다. newsroom 워크플로 5개, 검증·배포 워크플로 2개,
그리고 사람이 필요할 때만 돌리는 스키마 수용 실측 워크플로 1개입니다.

## 스케줄 오케스트레이터 (00)

[newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml)이
전체 순서를 잡습니다. KST 월요일 09:00에 도는 주 1회 스케줄입니다(cron `0 0 * * 1`).

`workflow_call`로 아래를 순서대로 부릅니다. 그 앞에 대상 호가 이미 발행됐는지 보는
`published-guard` job이 먼저 돕니다(아래 "이미 발행한 호는 다시 PR로 만들지 않는다").

1. 01 — collect(수집)
2. 02 — discover(출처 발굴)
3. 03 — generate/editor(생성)

02는 후보를 보강하는 선택적 단계입니다. 그래서 실패해도 generate를 막지 않습니다.
generate는 `always() && needs.collect.result == 'success'`일 때 실행됩니다.
즉 collect만 성공하면 진행합니다.

## 01~02는 언제 PR을 만들고 언제 안 만드나

부르는 방식에 따라 다릅니다.

- daily auto 경로에서 `auto_mode: true`로 호출되면 — PR을 만들지 않습니다.
  collect/discovery artifact(검토용 산출물)를 `main`에 직접 커밋합니다(`git push origin HEAD:main`).
- 수동 `workflow_dispatch`로 단독 실행하면 — `peter-evans/create-pull-request`로 리뷰 PR을 만듭니다.

03(editor)는 다릅니다. `newsroom-final/<date>` 브랜치로 PR을 만들고, 생성된 newsletter를
`main`에 직접 push하지 않습니다. ([[review-pr-publish-flow]])

## 한국어 호가 머지되면 영문 번역 PR을 만든다 (04)

[newsletters-04-translation-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-04-translation-pr.yml)은
한국어 호의 `index.html` 또는 `issue.json`이 `main`에 반영되면 최신 주간호 한 개를 확인합니다.
번역할 필요가 있으면 Gemini로 번역하고 `newsroom-translation/<weekly_key>` 브랜치에 PR을 만듭니다.
자동으로 merge하지 않으며, 사람이 번역 PR을 merge하면 Pages가 영문판을 배포합니다.

같은 원본 해시의 열린 번역 PR이 있으면 모델을 다시 호출하지 않습니다.
번역 뒤에는 `npm run test && npm run validate`를 실행하고 `main` 커밋과 원본 해시를 다시 확인합니다.
그사이 원본이 바뀌었으면 PR 생성을 중단합니다. 실패 시 진단 파일은 Actions artifact로 보존합니다.

과거 미번역 호는 자동으로 채우지 않습니다. 특정 호를 번역하려면 수동 실행의 `weekly_key`를 지정합니다.
모델 변경도 수동 실행의 `translate_model` 입력으로만 허용하며, 자동 실행은 코드 기본값을 사용합니다.
번역 계약은 [[generator-render]]와 [NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)를 참고하세요.

## 이미 발행한 호는 다시 PR로 만들지 않는다

이미 발행한 호를 다시 만드는 실행은 **두 곳에서** 막힙니다. 두 곳의 판정 방법은 같습니다.

1. **오케스트레이터 맨 앞의 `published-guard` job.** 00은 collect(01)를 돌리기 전에 대상 호가
   이미 `main`에 발행돼 있는지 봅니다. 발행돼 있으면 이 job이 실패하고, collect·discover·generate가
   하나도 돌지 않습니다. 01과 02는 자동 실행에서 입력 산출물을 `main`에 직접 커밋하므로, 03에서만
   막으면 이미 발행된 호의 입력 파일이 덮이기 때문입니다. 이 job은 읽기 권한만 받고, 외부 패키지를
   쓰지 않아 `npm ci` 없이 돕니다. 판정 결과는 run 요약에도 남깁니다.
2. **03의 PR 생성 조건.** 03은 단독으로도 실행할 수 있어서, PR을 만들기 전에 같은 판정을 한 번
   더 합니다. 발행돼 있으면 PR을 만들지 않고 그 실행을 실패로 끝냅니다.

판정 기준은 작업 중인 파일이 아니라 **직전 커밋**입니다. 다시 만든 산출물은 LLM이 쓴 글이라
매번 달라서, "파일이 바뀌었는가"만 보면 정상 실행과 중복 실행을 구분할 수 없기 때문입니다.
그래서 직전 커밋에 아래 두 파일 중 하나라도 있으면 이미 발행된 것으로 봅니다.

- `articles/newsletters/<date>/index.html` — 그 날짜의 페이지
- `articles/newsletters/<weeklyKey>/index.html` — 그 주의 주간호 페이지

주간호 경로를 함께 보는 이유가 있습니다. 독자가 여는 발행 단위는 주간호이고, PR이 커밋하는
파일에도 주간호 3종이 들어 있습니다. 날짜만 보면 월요일에 발행한 뒤 화요일에 다시 돌리는
흔한 복구 절차에서 날짜가 달라져 그대로 통과합니다.

판정을 아예 못 한 경우(git을 쓸 수 없는 등)도 막습니다. 측정하지 못한 것을 통과로 다루지
않습니다.

일부러 다시 발행하려면 실행할 때 `allow_republish` 입력을 켭니다. 두 차단 모두 이 입력을 봅니다. 그때만 PR이 열리고,
발행본을 만든 PR과 눈으로 구분되도록 브랜치가 `newsroom-final/<date>-republish-<run_number>`,
제목이 `[Newsletter][republish] …`가 됩니다. 예약 실행에는 이 입력이 없으므로 항상 꺼져 있습니다.

03 안에서 막는 자리는 PR 생성 조건 한 곳뿐입니다. 판정을 파이프라인 안쪽의 "검토할 만한
산출물인가"에 섞으면 진단 기록과 발행 상태 정리까지 함께 바뀌기 때문입니다.

## secret은 어떻게 다루나

- `GEMINI_API_KEY`는 02·03에서 `secrets.GEMINI_API_KEY`로만 읽습니다. workflow input으로 받지 않습니다.
- `LLM_PROVIDER`/`LLM_MODEL`/`LLM_FALLBACK_MODELS`는 `workflow_dispatch` 수동 입력일 때만
  `$GITHUB_ENV`로 전달됩니다. 개행이 든 입력은 fail-fast로 즉시 막습니다.
  스케줄 run은 이 값들을 무시하고 code default를 따릅니다.
- 03은 newsletter PR을 만들 때 `secrets.NEWSROOM_PR_TOKEN`을 씁니다. secret이 **비어 있을 때만**
  `github.token`으로 폴백합니다. 기본 `GITHUB_TOKEN`으로 만든 PR은 `on: pull_request` 검증
  workflow가 자동 실행되지 않기 때문입니다.
  이 토큰도 GitHub Secrets에서만 읽습니다. log·artifact·PR body에 노출하지 않고,
  auto-merge나 `main` 직접 push에도 쓰지 않습니다.

워크플로는 `npm run test`와 여러 `validate:*`를 gate(통과해야 넘어가는 검사)로 유지합니다.

## 발행용 토큰이 죽었는지 먼저 잰다

위 폴백에는 함정이 있습니다. 값이 **있는데 만료된** 경우에는 폴백이 일어나지 않고 그 값이
그대로 쓰입니다. 그러면 job 맨 끝 PR 생성 단계가 `git exit 128`로 죽는데, 그 한 줄로는 원인을
자격증명으로 읽기 어렵습니다. 실제로 2026-09-19에 주간 발행이 이 이유로 두 번 연속 멈췄습니다.

그래서 03은 job 초반에 토큰이 살아 있는지 한 번 잽니다(#1161). GitHub API에 저장소 정보를
한 번 물어보고 답이 401이면 그 자리에서 실패합니다. 비싼 LLM 단계 앞이라 비용도 아낍니다.

무엇을 재고 무엇을 못 재는지가 분명합니다.

- **401만 실패로 봅니다.** 토큰이 만료·폐기됐다는 뜻이라 재실행해도 결과가 같습니다.
  실패 메시지가 "secret을 교체하라, 재실행은 소용없다"라고 알려 줍니다.
- **403은 실패로 보지 않습니다.** GitHub은 호출 횟수 제한, SSO 미인가, IP 제한에도 403을 줍니다.
  앞의 것들은 토큰이 멀쩡한 상태이므로, 무효로 단정하면 멀쩡한 토큰으로도 그 주 뉴스레터가
  아예 만들어지지 않습니다. 답을 못 받은 경우도 같은 이유로 통과시킵니다.
- **권한이 모자란 토큰은 못 잡습니다.** 저장소 정보 조회는 읽기 권한만 있어도 성공하기
  때문입니다. 그 경우는 종전대로 PR 생성 단계에서 드러납니다.
- secret이 아예 없으면 잴 것이 없습니다. `GITHUB_TOKEN`이 쓰이고 그것은 항상 유효합니다.

토큰 값은 명령 인자로 넘기지 않습니다. 인자는 실행기의 프로세스 목록에 보이고, Actions의
로그 가리기는 거기까지 덮지 않습니다.

PR이 만들어지지 않았을 때 실행 요약이 사유를 셋으로 갈라 적습니다. 사람이 할 다음 행동이
각각 다르기 때문입니다 — 자격증명(교체해야 함), 재발행 차단(다시 만들면 안 되는 호),
검토할 만한 산출물 없음.

## publication-state label

03이 PR을 만든 뒤, 결정론적 출력(`has_ai_publish_ready`, `diagnostics_only`,
`review_publication_ready` 등)을 보고 label을 붙입니다. 규칙은 이렇습니다.

- `publish-ready` — AI 자동 발행 gate를 통과한 PR에만 붙입니다.
- `review-only-publication` — public newsletter 파일이 있는 PR에만 붙입니다.
- `diagnostics-only` — 파일이 없는 PR에만 붙입니다.

뒤의 두 label은 상호배타입니다. 한 PR에 같이 붙을 수 없습니다
([.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md)).
코드 확인 결과 03 워크플로는 이 두 label을 같은 PR에 동시에 추가하지 않도록 `if/else if` 분기로
작성돼 있어 AGENTS.md 규칙과 일치합니다.

## 검증 워크플로 (site-01)

[site-01-validate.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/site-01-validate.yml)은 `main` push와 PR에서 돕니다.
`npm run test`와 구조 검증을 돌립니다. 구조 검증은 한 스텝에서 아래 열여섯 개를 이 순서로 돌립니다.
`check:encoding`, `check:repo-hygiene`, `check:artifact-retention`, `check:artifact-path-convention`,
`check:domain-model-boundary`, `validate:policy`, `check:policy-docs`, `validate:config`,
`validate:site`, `validate:images`, `validate:localization`, `validate:seo`, `validate:archive`,
`validate:public`, `validate:url-parity`, `validate:translation-parity`입니다.
권한은 `contents: read`만 갖습니다.

`check:artifact-path-convention`은 원래 `npm run test`가 돌리던 검사인데 여기로 옮겨 왔습니다. (#891, #972)

이 중 `validate:archive`·`validate:public`·`validate:url-parity` 3개는 발행상태 검증기입니다.
committed site state만 보고 blocking으로 동작해, 발행상태가 어긋나는 것을 PR에서 차단합니다.
`validate:quality`는 생성된 newsroom artifact에 의존해서 여기 들어 있지 않습니다. (#712)

## 배포 워크플로 (site-02)

[site-02-deploy.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/site-02-deploy.yml)은 `main`에 아래 네 경로 중
하나가 바뀌어 push될 때 돕니다. `assemble-site.js`로 `_site`를 조립해 Pages Actions로 배포합니다.

- `index.html`
- `articles/**`
- `src/generator/publish/assemble-site.js`
- `.github/workflows/site-02-deploy.yml`

뒤의 세 경로가 트리거에 있는 이유는 워크플로 주석이 밝혀 둡니다. 조립기가 `_site`로 복사하는
서빙 파일(`index.html`, `articles/**`)과, 그 복사를 정하는 조립기 스크립트 자체가 여기 들어
있어야 합니다. 빠지면 그 파일만 바꾼 머지가 배포를 깨우지 못해 다음 `articles/**` 머지(사실상
다음 주 뉴스레터)까지 라이브에 반영되지 않습니다. 조립기는 `articles/**` 밖에서 따로 복사하는
파일이 없습니다(예전의 구독 설정 파일은 구독 기능과 함께 없어졌습니다). 이 경로 목록은
`site-02-deploy-workflow.test.js`가 강제합니다.

그래서 실제 GitHub Pages에 보이는 것은 **항상 merge된 `main` 기준**입니다.

## 스키마 수용 실측 워크플로 (schema-01)

[schema-01-editor-acceptance.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/schema-01-editor-acceptance.yml)은
사람이 버튼을 눌러야만 도는 워크플로입니다. editor 단계가 쓰는 모델들이 지금의 응답 스키마를
실제로 받아주는지 라이브로 잽니다(`npm run check:editor-schema-acceptance`).

Gemini는 응답 스키마의 상태 수가 많으면 호출 자체를 거부하는데, 그 한계는 공표된 수치가 없어
코드를 읽어 예측할 수 없습니다([[llm-provider-operation]] 참고). 그래서 스키마를 늘릴 때는
이 워크플로를 한 번 돌려 확인합니다.

자동으로 돌지 않는 이유가 있습니다. 매 PR에서 돌리면 스키마와 무관한 변경에도 LLM 호출 비용이
붙고, 모델 쪽 일시 장애 때문에 관계없는 PR이 막힙니다. 러너가 오래 묶이지 않도록 job에
15분 상한과 중복 실행 취소를 걸어 뒀습니다.

## 바뀌어 온 과정

- daily에서 weekly로 전환됐습니다. 실제 cadence는 주 1회입니다. (#574)
- 파일명이 domain-first numbering으로 바뀌었습니다(`newsletters-00-orchestrator.yml` 등). (#669)
- 발행상태 검증기 3개가 site-01에 추가됐습니다. (#712)
- 이미 발행한 호를 다시 PR로 만들지 못하게 막았습니다. (#1160)
- 발행용 토큰이 죽었는지 job 초반에 재도록 했습니다. (#1161)

---
**출처(repo 원본):** [.github/workflows/](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/) · [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md) · [.github/workflows/newsletters-00-orchestrator.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-00-orchestrator.yml) · [.github/workflows/newsletters-01-source-collect-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-01-source-collect-pr.yml) · [.github/workflows/newsletters-02-source-discovery-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-02-source-discovery-pr.yml) · [.github/workflows/newsletters-03-editor-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-03-editor-pr.yml) · [.github/workflows/newsletters-04-translation-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-04-translation-pr.yml) · [.github/workflows/site-01-validate.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/site-01-validate.yml) · [.github/workflows/site-02-deploy.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/site-02-deploy.yml) · [.github/workflows/schema-01-editor-acceptance.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/schema-01-editor-acceptance.yml)  
*마지막 갱신: 2026-09-29*
