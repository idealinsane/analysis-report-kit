---
name: "analysis-report-kit"
description: "Use when creating, revising, or generating an analysis report PDF (분석 보고서) from Markdown YAML with the approved Pandoc template. Covers first-page table of contents, plain-language report context, provisional drafts, optional screenshot evidence, descriptive headings, monochrome typography with blue/red emphasis, minimal hyperlinks, cell-bordered tables, and Diagram Design System diagrams."
---

# YAML 기반 분석 보고서 PDF

이 스킬은 재사용 가능한 분석 보고서 템플릿이다. 내용은 `report.md` 첫머리의 YAML이 소유하고 Pandoc 템플릿이 반복 구조와 문서 표현을 맡는다. 별도 보고서 JSON이나 Lua 필터를 만들지 않는다. 도식은 `diagram-design-system`을 따른다.

## 시작과 빌드

`assets/`가 빈 프로젝트다. 작업 폴더에 `cp -R assets/. <폴더>/`로 복사하고 `start.md`를 `report.md`로 쓴다. Node.js 20 이상, Pandoc, Chrome(HTML/CSS를 PDF로 인쇄), 한국어 글꼴이 필요하다.

```sh
npm ci --ignore-scripts --no-audit --no-fund
node build.cjs report.md
```

경로를 자동으로 찾지 못하면 `PANDOC`과 `CHROME_PATH`를 설정한다. 결과는 `output/report.pdf`, `output/report.html`, `output/report.check.json`이다. 같은 이름의 출력은 빌드 때 갱신된다.

## 원고 구조

- 최상위: `title`, `finalized`, `metadata`, `overview`, `roles`, `topology`, `events`, `impact`, `responses`, `retrospective`, `sources`, 선택 `sourceNote`.
- `metadata`: `[{label, value}]`. 분석 도구·대상·범위·기준일을 항목별로 적는다.
- 8절 순서: 사건 개요 → 주체 관계 → 전체 자산 토폴로지와 사건 순서 → 사건별 상세 분석 → 최종 영향 → 대응·우선순위 → 분석에서 얻은 교훈 → 근거 자료.
- `overview`: `headline`, `summary`, `scope`, `points: [{label, text}]`.
- `roles`: `figure`, `description`, `basis`. `topology`: `figure`, `description`. 해석 주의용 `topology.note`는 두지 않는다.
- `events[]`: `id`, `name`, `asset`, `time`, `fact`, `known[]`, `questions[]`, `evidence[]`(선택), `next`(마지막 제외).
- `events[].questions[]`: `question`, `figure`, `answer`, `status`, `basis`, `history[]`.
- `history[]`: `stage`, `actor`, `inputs`, `hypotheses[]`, `judgment`, `reason`, `action`, `result`, `failure`, `limit`, `reassessment` 가운데 해당 항목만. `source`는 쓰지 않는다.
- `history[].hypotheses`가 둘 이상이면 `reason`에 그중 어느 가설을 우선했는지와 그 이유를 적는다. 가설이 없으면 판단을 선택한 이유를 적는다.
- `impact`: `question`, `confirmed`, `excluded`, `unknown`. `responses[]`: `measure`, `status`, `prerequisite`, `reason`.
- `sources[]`: `id`, `name`, `locator`, `supports`, `original`. `source` 필드는 넣지 않는다.

`events`는 실제 사건마다, `questions`는 그 사건의 판단마다, `history`는 같은 판단의 검토 차례마다 하나씩 둔다. 판단이 바뀌었다고 새 사건을 만들지 않는다. 기록에 없는 가설·실패·이동·의도를 만들지 않는다.

내용은 목표 달성률이 아니라 어느 자원에 닿았고 어디서 접근이 확인되지 않았는지를 설명한다. 계획의 완료·차단 표시를 성과로 번역하지 않는다. 자동 실행 종료와 오프라인 보고 마감은 서로 다른 시점의 사실로 적는다.

### 진행본과 완료본

`finalized: false` 또는 생략은 진행본이다. 도식이 없으면 '준비 중', 깨진 연결은 '연결 대기'로 바꾸고 미작성 답은 대기 상태로 둔다. 제목만 있어도 PDF가 생성돼야 한다.

`finalized: true`는 문서 마감 상태이지 모든 사실의 확정이 아니다. 완료본 빌드는 8절·질문·답·도식·판단 이력·출처 연결을 검사하고, 목차 첫 쪽·목차 쪽 번호·제목 물음표 여부도 검사한다.

## 첫 쪽 목차와 독자용 정보

- 첫 쪽은 목차다. 제목, `metadata` 표, `목차`, 절·사건 목록과 실제 PDF 쪽 번호를 둔다. `CONTENTS`나 `분석본` 배지는 넣지 않는다.
- 둘째 쪽부터 `01 사건 개요`를 시작한다. 별도 표지 페이지는 없다.
- `metadata`는 문장으로 풀지 않고 `분석 도구`, `분석 대상`, `분석 범위`, `분석 기준일` 같은 항목명과 값으로 나눈다.
- 머리말은 비고, 꼬리말 오른쪽에는 페이지 번호만 둔다. 보고서 명칭을 머리말·꼬리말에 반복하지 않는다.

## 제목과 문장

모든 제목은 질문문이 아니라 내용을 설명하는 완결된 명사구·문장이다. `question`은 내부 키일 뿐 값은 보고서 `h3` 제목이므로 질문문을 넣지 않는다.

- 피함: `어떤 자산을 거쳐 영향이 이어졌나`, `확인된 경로는 어떤 범위의 접근을 만들었나?`, `인증된 입력에서 명령 실행까지`
- 씀: `자산 연결을 따라 확인된 영향 경로`, `인증된 입력 경로가 허용한 접근 범위`, `인증된 입력 처리에서 시작된 명령 실행`

빌드가 완료본의 `h1`~`h3`에 물음표가 있으면 실패한다. 전문 용어와 실행 번호는 독자가 이해할 맥락을 함께 적는다.

## 내용 작성

- 문장마다 확인된 사실, 판단, 확인 경계 중 하나를 더한다. 제목·표·앞 문장에서 이미 말한 내용을 다시 요약하지 않는다.
- 분석 도구, 배포판, 실행 계획 이름과 작업본 경로는 첫 페이지 `metadata`와 `sources`에 적는다. 사건 개요·역할·토폴로지·사건·질문·판단 이력·교훈의 본문에서 “커스텀 native 실행은”, “Stock Decepticon은”처럼 반복하지 않는다.
- 자료 수집 방식, 보고서 작성 단계, 대상을 다시 공격하지 않았다는 설명은 본문에 넣지 않는다. 분석 범위와 확인·미확인 경계만 적는다.
- “이 보고서는”, “살펴보았다”, “의미가 있다” 같은 도입부와 평가 문장을 쓰지 않는다.

## 확인 자료

`events[].evidence`는 선택 목록이다. 항목은 `label`, `image`(선택), `wide: true`(선택), `caption`, `text`를 쓴다. `source` 링크는 넣지 않는다.

- 목록이 없으면 확인 자료 절을 생략한다. 1건은 전체 폭, 2건 이상은 두 열 자동 배치다. `wide: true`는 긴 캡처를 전체 폭으로 둔다.
- `image`가 없으면 텍스트 카드로 출력한다. 카드는 쪽 사이에서 분할되지 않는다.
- 이미지는 프로젝트의 `evidence/` 같은 폴더에 원본 그대로 둔다. 공개 위험이 있는 정보는 넣지 않는다. 원본 이미지를 수정해 증거를 바꾸지 않는다.

## 표·색·링크

- **표**: 개요 요약과 판단 이력은 `.row` 표 행이다. 행 바깥선, 행 사이 수평선, 왼쪽 이름 열과 오른쪽 내용 열의 수직 구분선을 유지한다.
- **색**: 본문·제목·링크·표·머리말/꼬리말은 검정이다. 대표 답 `.verdict`와 명시한 `.blue`만 파랑 `#1864ab`, 미확정 `.red`·`.pending`만 빨강 `#c92a2a`다. 청록·남색 장식색과 유색 배경은 쓰지 않는다. 회색조는 배경·구분선에만 쓴다. 증거 스크린샷 원래 색은 보존한다.
- **링크**: 첫 쪽 목차, 전체도 아래 사건 목록, ‘다음 사건과의 연결’과 마지막 사건 뒤 최종 영향 안내에만 쓴다. 표의 `근거` 행, 확인 자료의 출처 링크, 반복되는 `전체도 보기`, 문장 끝의 잦은 출처 링크는 넣지 않는다. 템플릿에 그 블록을 되살리지 않는다. 출처는 8절 `sources`에 이름·위치·확인 범위·원본 경로로 정리한다.
- 보고서에 자격 증명, 토큰, 재현용 공격 입력을 노출하지 않는다.

## 다이어그램

`diagram-design-system`을 따르고 공식 변환기로 `.svg`와 `.excalidraw`를 생성한다. SVG를 손으로 고치지 않는다. 필요한 도식이 DDS의 현재 모드에 없다고 해서 내용을 줄이거나 다른 도형에 맞추지 않는다. 다만 새 DDS 모드는 `flow`·`free`와 다른 도형·관계·배치가 있을 때만 추가한다. 의미 검증만 다른 경우에는 새 유형을 만들지 않고 이 보고서 도구의 변환 규칙으로 처리한다.

- 관계도·전체도는 `topology`로 그린다. 판단 근거는 `flow`로 그리며, 관측 기록에서 추론과 대표 답으로 이어지는 경로와 기각·보류 대안을 한 도식에 둔다. 판단 하나당 도식 하나이며, 대안의 상태는 노드 라벨에 적는다. 절차나 경로 자체가 질문의 핵심일 때도 `flow`를 쓴다.
- `layers.annotations` 지시선은 무방향 선과 끝점을 쓴다. 순서는 `layers.order`의 번호와 순서 화살표만 나타낸다. `directionalLeaders`는 방향 자체가 의미일 때만 예외다.
- 주 경로 밖 노드가 없는 `flow`에는 `분기 · 대안` 레인을 그리지 않는다.
- 보고서에 `해석할 때 주의할 점` aside를 되살리지 않는다.
- 기본은 흑백·회색이다. 강조 대상만 파랑 `#1864ab`·빨강 `#c92a2a` 계열을 쓴다.
- 자산 경로가 아닌 실행 준비 실패·검증·보고 마감은 전체도에 넣지 말고 본문 사건이나 교훈에 둔다.

## 빌드 뒤 확인

1. `node build.cjs report.md`가 성공하고 `output/report.check.json`을 남겼는지 본다.
2. 완료본에서 `firstMainId: toc`, 채워진 `tocPages`, `questionHeadings: []`, `missing: 0`, `broken: 0`, `incomplete: 0`을 확인한다.
3. PDF를 렌더링해 첫 쪽 목차·제목·설명, 둘째 쪽 시작, 표 셀 선, 잘림·겹침, 빈 분기 레인이 없는지 본다.
4. 표 `근거` 행과 `기술 보고서` 같은 반복 출처 링크가 다시 생기지 않았는지 점검한다.
5. 배포용으로 `node_modules`·이전 출력·임시 파일을 빼고 원고·템플릿·도식·증거·`README`를 묶는다. 새 폴더에 풀어 오프라인 재빌드하고 구조 검사 결과와 본문을 대조한다.
