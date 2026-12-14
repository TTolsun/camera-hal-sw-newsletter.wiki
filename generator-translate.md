# 주간호 영문 번역과 한영 대조

한국어 주간호가 확정된 뒤 표시 문구를 영어로 옮기고 사실과 의미가 유지됐는지 확인합니다.
기사의 소속과 출처가 뒤바뀌지 않도록 코드가 식별자와 순서를 검사합니다.

## 어느 호를 번역하나

[04 워크플로](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-04-translation-pr.yml)가 한국어 호 변경을 감지하면
주간 인덱스의 최신 한 호만 확인합니다. 과거 호는 수동 실행에서 `weekly_key`로 지정합니다.
원본은 `articles/newsletters/YYYY-Wnn/issue.json`입니다. 원본이 없는 옛 호를 추정해 복원하지 않습니다.

원본 문자열의 SHA-256을 `source_hash`로 사용합니다. 그 해시의 번역이 이미 색인됐거나
같은 해시의 번역 PR이 열려 있으면 호출을 생략합니다. 수동 `force_retranslate`는 이 생략을 해제합니다.
모델의 기본값은 [[llm-provider-operation]]에서 확인합니다.

## 출처 제목이 다른 기사로 넘어가지 않게 하는 방법

`translationInput`은 기사별 출처 URL에 제목을 연결합니다. 모델에는 각 요청 안에서 만든
`s1_t1` 같은 제목 ID와 제목을 보냅니다. 응답의 `source_titles`는 요청한 기사별 개수와
ID 순서를 그대로 지켜야 합니다. URL을 키로 쓴 객체를 모델이 직접 보내면 검사에서 거절합니다.
검사를 통과한 뒤에만 코드가 다시 URL별 제목으로 바꿔 `translation.en.json`에 넣습니다. (#1418, #1420)

[apply-translation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/apply-translation.js)가 원본 해시와 기사 순서 등을 확인해
번역을 적용합니다. 출처 제목을 바꿔도 URL은 유지합니다.

## 한영 대조에서 지적이 나오면

1. 코드가 기사별 수치·식별자, 링크, 공개 기사 형식과 버전 비교표의 행·셀 등을 확인합니다.
   예를 들어 JPEG_R 출력에만 해당하는 설명이 미리보기까지 확대되는 경우를 검사합니다.
2. 별도 모델 호출로 원문과 번역을 대조합니다. 검토 결과의 단위·필드·분류와 인용문이
   실제 응답에 맞는지 검사합니다. 검토 모델이 쓴 문장으로 본문을 교체하지 않습니다.
3. 최대 두 번 시도합니다. 실패 위치가 확인되면 통과한 기사를 고정하고 문제가 있는 부분만
   재번역해 합칩니다. 응답 형식 오류 등으로 위치를 특정할 수 없으면 전체를 다시 요청할 수 있습니다.
   두 번째 검토에서는 문체(`fluency`) 지적만으로 막지 않습니다. 다른 오류가 남으면 실패합니다. (#1439, #1441)

## 번역 PR을 확인할 때

- [english-edition.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/english-edition.js)가 영문 HTML과 Markdown을
  `articles/en/newsletters/YYYY-Wnn/`에 씁니다. 인덱스의 `en`과 사이트맵도 갱신합니다.
- [validate-translation-parity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-translation-parity.js)가
  원본을 다시 렌더한 한국어 HTML과 영문 HTML의 외부 링크 집합 및 출처·참고 링크 묶음의 순서를 대조합니다.
- 04는 `npm run test`와 `npm run validate`를 실행합니다. 이어서 `main` 커밋과 원본 해시를
  다시 확인합니다. 둘 중 하나라도 바뀌면 PR을 열지 않습니다. 성공하면 별도 PR을 사람이 검토합니다.
- 한국어 원본이 바뀌어 번역이 무효가 되면
  [translation-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/translation-state.js)가 두 인덱스에서 해당 `en`을 지우고
  영문 파일·번역 문구·비용 보고서를 정리한 뒤 사이트맵을 갱신합니다.

## 구성 파일

- [translate-newsletter.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translate-newsletter.js) — 대상 선택, 호출, 재시도와 비용 기록.
- [translation-schema.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-schema.js) — 모델 입력·응답 구조와 출처 제목 ID 확인.
- [translation-checks.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-checks.js) — 기사·호 단위 규칙 검사와 실패 위치 지정.
- [translation-facts.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-facts.js) — 사실 표기 차이와 출력별 조건의 과도한 일반화 확인.
- [translation-review.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/translate/translation-review.js) — 한영 대조 쌍 생성과 검토 결과 검증.

관련 페이지는 [[generator-render]], [[github-workflows]], [[generator-validate]]입니다.

---
**출처(repo 원본):** [src/generator/translate/](https://github.com/TTolsun/camera-hal-sw-newsletter/tree/main/src/generator/translate/) · [src/generator/render/apply-translation.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/apply-translation.js) · [src/generator/render/translation-state.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/translation-state.js) · [src/generator/render/english-edition.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/render/english-edition.js) · [src/generator/validate/validate-translation-parity.js](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/src/generator/validate/validate-translation-parity.js) · [.github/workflows/newsletters-04-translation-pr.yml](https://github.com/TTolsun/camera-hal-sw-newsletter/blob/main/.github/workflows/newsletters-04-translation-pr.yml)  
*마지막 갱신: 2026-12-15*
