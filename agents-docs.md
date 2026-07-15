# docs/AGENTS.md

## 이 문서는 무엇인가

[docs/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/AGENTS.md)는 **`docs/**` 폴더에서 작업할 때 지키는 지침**입니다.
문서를 어떻게 쓰고, 고친 뒤에 무엇으로 검증하는지를 정합니다.

한 문장으로 요약하면 이렇습니다. **문서는 한국어로 쓰고, 정본 문서 하나에 모으고, 작업 중에 생긴
임시 메모는 남기지 않는다.**

## 문서 작성 규칙

- **한국어로 씁니다.** 단 코드 식별자, JSON 키, enum 값, 파일 이름, 명령어, URL, 제품 이름은
  원문을 그대로 둡니다.
- **운영 지침과 작업 중간 산출물을 섞지 않습니다.**
- 아래 같은 중간 Markdown은 `docs/**`에 남기지 않습니다.
  - 과거 handoff(인수인계 기록)
  - 날짜 박힌 baseline(기준 문서)
  - 일회성 audit(점검)
  - 리팩터링 worklog(작업 기록)
  - memory·notes·checkpoint·TODO·임시 보고서
- **README에는 긴 내용을 중복하지 않습니다.** 대신 정본 문서(canonical docs)로 연결합니다.
- 문서를 옮기거나 이름을 바꾸면 `README.md`, `docs/START_HERE.md`, 관련 docs의 링크도 함께 갱신합니다.

## 임시 메모 대신 정본 문서에 합친다

영구 문서가 필요하면 임시 분석 메모를 따로 두지 않습니다. **현재 운영 계약을 설명하는 정본 문서에
합칩니다.**

코드 동작이나 운영 절차 설명은 아래 정본 문서에 **현재형으로** 통합합니다.

- `docs/NEWSROOM_WORKFLOW.md`
- `docs/operations/**`
- `docs/config/**`
- `docs/evidence/**`

## 문서를 바꾼 뒤 할 일

`npm.cmd run validate:localization`과 `npm.cmd run validate`를 실행합니다.

## 짚어둘 점

CLAUDE.md 요약은 이 파일을 "문서 한글화, generated-artifact 보존"으로 묶습니다.
하지만 **실제 파일에는 generated-artifact 보존 규칙이 없습니다.**
그 규칙은 [[agents-articles-content]]에 따로 있습니다.
이 파일이 다루는 것은 문서 한글화와 중간 산출물 배제입니다.

관련 문서로는 [[newsroom-workflow]], [[agents-root]]를 참고하세요.

---
**출처(repo 원본):** [docs/AGENTS.md](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/docs/AGENTS.md)  
*마지막 갱신: 2026-07-16*
