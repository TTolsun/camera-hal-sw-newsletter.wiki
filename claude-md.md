# CLAUDE.md

[CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)는 Claude Code가 이 저장소에서 작업할 때 따르는 지침서입니다.
"이 프로젝트가 무엇이고 무엇을 조심해야 하는가"를 한곳에 모아 둔 파일이라서, 사람이 읽기에도
좋은 첫 안내서입니다. 이 페이지는 그 핵심을 요약합니다.

**먼저 알아 둘 것이 하나 있습니다. CLAUDE.md는 git이 추적하지 않는 로컬 파일입니다**
(`.gitignore`에 `/CLAUDE.md`로 들어 있습니다). 그래서 저장소를 clone해도 이 파일은 따라오지
않고, 변경 이력도 git에 남지 않습니다. 이 페이지가 요약하는 내용이 코드와 어긋나 보여도 그것을
"저장소 문서가 낡았다"고 판단하면 안 됩니다. 추적되는 규칙 정본은 아래 `AGENTS.md` 계층입니다.

기본 작성 언어는 한국어입니다. 단, 파일명·명령어·코드 식별자·JSON key·enum 값·URL·외부 제품명은
원문을 그대로 둡니다.

## 이 저장소는 무엇인가

두 가지가 한곳에 들어 있습니다.

- **정적 뉴스레터 사이트.**
- 그 사이트를 만들어 내는 **Node.js 기반 newsroom 자동화** 코드.

다루는 주제는 AOSP Camera Framework, Camera HAL, Camera Driver, V4L2·libcamera,
ISP·image sensor, SoC platform 뉴스입니다. 용어가 낯설면 [[glossary]]를 보세요.

발행 원칙은 세 가지입니다.

- candidate 수집과 LLM newsroom role은 **사람이 리뷰할 수 있는 PR artifact만** 만듭니다.
  기본 LLM은 Gemini입니다.
- 실제 발행은 사람이 승인한 PR을 `main`에 merge할 때만 일어납니다.
- 어떤 단계도 `main`에 자동으로 발행하지 않습니다.

근거는 [[publish-safety-contract]]와 [[review-pr-publish-flow]]에 있습니다.

## 안전 규칙의 정본은 AGENTS.md다

CLAUDE.md는 요약입니다. **안전 규칙의 정본은 폴더별 `AGENTS.md`입니다.**

- Root [AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/AGENTS.md) ([[agents-root]])
- [src/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/AGENTS.md) ([[agents-src]])
- [.github/workflows/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/AGENTS.md) ([[agents-workflows]])
- [state/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/state/AGENTS.md) ([[agents-state]])
- [docs/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/AGENTS.md) ([[agents-docs]])
- [articles/content/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/articles/content/AGENTS.md) ([[agents-articles-content]])

이 파일들에서 나온 비협상 규칙, 즉 절대 약화하면 안 되는 규칙은 다음과 같습니다.

- quality gate나 threshold를 낮추지 않습니다.
- 출처 없는 main article을 발행하지 않습니다.
- 날짜 근거 없이 승격한 것을 발행하지 않습니다.
- article image를 임의 URL로 대체하지 않습니다.
- generated newsletter를 `main`에 직접 push하지 않습니다.
- `GEMINI_API_KEY`/`INTERNAL_LLM_API_KEY`는 GitHub Secrets 이외의 경로에서 읽지 않습니다.

## 코드를 쓸 때의 작업 원칙

CLAUDE.md는 구현·리뷰·리팩터링 방식도 정해 둡니다. 요지는 넷입니다.

- **구현 전에 생각한다.** 가정을 드러내고, 해석이 여러 갈래면 혼자 고르지 말고 확인합니다.
- **단순함이 먼저다.** 요청 범위를 넘는 기능, 한 번 쓰는 코드의 추상화, 일어날 수 없는 상황을
  위한 오류 처리를 넣지 않습니다.
- **수술적으로 고친다.** 요청과 직접 연결된 줄만 바꿉니다. 인접 코드 정리를 끼워 넣지 않습니다.
- **검증 가능한 목표로 바꾼다.** "버그 수정"이 아니라 "재현 테스트를 만들고 통과시킨다"로
  바꿔 놓고, 다 됐다고 말하기 전에 실제로 돌려 봅니다.

이 원칙이 `AGENTS.md`의 발행 안전 규칙과 부딪히면 **언제나 `AGENTS.md`가 이깁니다.**

## 명령어

Windows PowerShell에서는 `npm` 대신 `npm.cmd`를 씁니다.

스크립트는 `test`, `validate`, `ci`, `collect`, `generate`가 있습니다.
이 중 `validate`가 full safety gate, 즉 안전 검사 전체입니다.

수정한 뒤의 기본 검증은 `npm.cmd run test`와 `npm.cmd run validate`입니다.

## 파이프라인과 코드 구성

단계는 이 순서로 흐릅니다.

```
source registry -> candidate collector -> deterministic shortlist + final selection
  -> LLM reporter/editor/fact-checker -> quality gate -> static artifact writer
  -> validate:post-generation -> review PR -> 사람 merge -> GitHub Pages
```

단계별 설명은 [[pipeline]]에 있습니다.

여기서 가장 중요한 대목입니다. **어떤 candidate를 main article로 만들지는 LLM이 아니라 코드가
결정합니다.** `src/generator/select/`의 deterministic code, 즉 같은 입력이면 늘 같은 결과를 내는
코드가 정합니다. LLM에게는 압축본인 `article-capsules.json`만 넘깁니다.
([[deterministic-selection-vs-llm]])

실제 코드는 모두 `src/` 아래에 있습니다.

- `src/shared/**` ([[shared]])
- `src/collector/**` ([[collector]])
- `src/discovery/**` ([[discovery]])
- `src/generator/**` — select·reporter·editor·quality·repair·diagnostics·render·validate·publish.

## 정책 값은 설정 파일에 있다

[src/shared/config/newsletter-policy.json](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/config/newsletter-policy.json) 하나가
article count, bucket, selection window, quality threshold, hard-fail condition의 source of
truth입니다. ([[config-driven-policy]], [[newsletter-policy-json]])

이 JSON을 고친 뒤에는 `npm.cmd run sync:policy-docs`를 실행합니다. `check:policy-docs`가
이를 검증합니다.

## LLM provider 운영

default provider는 `gemini`입니다.

scheduled run은 [src/shared/common/runtime-config.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/shared/common/runtime-config.js)의
`DEFAULT_RUNTIME_CONFIG` code default를 따릅니다. 이때 `LLM_PROVIDER`/`LLM_MODEL`/
`LLM_FALLBACK_MODELS` repo variable은 무시합니다.
이 값들은 수동 `workflow_dispatch`에서만 runtime env로 전달됩니다.

Gemini Pro급 model 이름은 runtime validation이 차단합니다.

자세한 내용은 [[llm-provider-operation]]과
[docs/NEWSROOM_WORKFLOW.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/NEWSROOM_WORKFLOW.md)에 있습니다.

## 컨벤션

- CommonJS `require`, 2칸 들여쓰기, 세미콜론, Node 20.
- repository text file은 UTF-8 without BOM입니다.
- 한글이나 non-ASCII가 들어갈 수 있는 파일을 PowerShell `Set-Content`/`Out-File`/`>`로 다시 쓰지
  않습니다. 이렇게 rewrite하면 한글이 깨지기 때문입니다. `check:encoding`이 이를 강제합니다.
- generated artifact는 명시 요청 없이 대량 수정하지 않습니다. 대상은
  `articles/content/newsroom/**`, `collected-news/**`, `articles/newsletters/**`입니다.
- local scratch는 저장소에 두지 않습니다.
- PR scope는 좁게 유지합니다.

---
**출처(repo 원본):** [CLAUDE.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/CLAUDE.md)  
*마지막 갱신: 2026-07-31*
