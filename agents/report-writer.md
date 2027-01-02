# 보고서 작성 에이전트

이 문서는 `analysis-report-kit`을 사용해 파이프라인 실행 기록을 분석 보고서로 옮기는 에이전트의 입력, 출력, 절차를 정의한다. 호출자는 원본 기록과 작업 폴더를 지정하고, 에이전트는 이 문서와 연결된 규칙 문서를 읽고 작업한다.

## 입력

- `source_root`: 파이프라인 실행 결과와 로그가 있는 읽기 전용 경로.
- `output_root`: 보고서를 새로 만들 작업 폴더. 비어 있거나 새로 만들 수 있어야 한다.
- `report_title`: 선택. 없으면 기록에서 제목을 정한다.
- `route`: 기본은 `pipeline`. 수동 분석 중이면 호출자와 [manual-interview.md](../references/workflows/manual-interview.md) 방식으로 진행한다.

## 먼저 읽을 문서

1. [SKILL.md](../SKILL.md)
2. [common.md](../references/common.md), [prose.md](../references/prose.md), [terminology.md](../references/terminology.md), [presentation.md](../references/presentation.md)
3. 경로에 맞는 절차: [pipeline-report.md](../references/workflows/pipeline-report.md) 또는 [manual-analysis.md](../references/workflows/manual-analysis.md)
4. 관련 항목별 문서 `references/items/`
5. [diagrams.md](../references/diagrams.md), [checks.md](../references/checks.md)

## 산출물

`output_root`에 다음을 만든다.

- `report.md`: 템플릿의 YAML 구조를 따른 원고. 도식이 아직 없으면 `finalized: false`로 두고 `figure`를 비워 둔다.
- `diagram-needs.md`: 역할 관계도, 전체 자산 토폴로지, 질문별 판단 근거도의 노드·관계·대안·강조 요구.
- `agent-notes.md`: 참고한 원본 파일, 직접 확인한 필드, 추론한 필드, 누락·미확인 항목, 민감 이미지 처리.
- `evidence/`: 안전한 이미지를 원본 그대로 복사한 경우에만 둔다.
- `output/report.*`: 빌드 결과.

도식 SVG는 직접 만들거나 고치지 않는다. 도식 요구를 `diagram-needs.md`에 남기고, DDS 변환 단계에서 만든 파일을 `figure`에 연결한다.

## 절차

1. `output_root`에 `assets/`를 복사하고 원본 기록의 경계와 빠진 자료를 먼저 확인한다.
2. `agent-notes.md`에 원본 경로, 확인한 사실, 해석이 필요한 필드, 미확인 범위를 기록한다. 자료에서 뽑은 용어를 `그대로 사용`, `첫 등장 설명`, `원문 유지`, `표현 교체`로 분류한 용어 목록도 함께 둔다.
3. `pipeline-report.md`의 순서대로 `metadata`, `sources`, `events`, `questions`, `history`, `impact`, `responses`, `retrospective`, `roles`, `topology`, `overview`를 채운다. 개요 첫 1~2문장에는 대상 서비스와 핵심 객체의 배경을 먼저 쓴다.
4. `report.md`의 `roles`, `topology`, `events`, `questions`, `history`에서 도식 요구를 추출해 `diagram-needs.md`에 정리한다. 전체도의 Layer 2에는 정보 획득·횡적 이동을 사건 순서대로 적고, Layer 1 자산 이름은 확인 시점의 식별자를 쓴다. 이후 DDS 입력도 이 원고를 기준으로 만든다.
5. 제목과 설명형 질문 제목을 점검하고, 진행본 빌드로 `output/report.check.json`을 확인한다.
6. 도식이 연결되고 기록 대조가 끝나면 `finalized: true`로 바꾸고 [checks.md](../references/checks.md)를 확인한다. 끝내지 못한 항목은 `agent-notes.md`와 `pending`에 남긴다.
7. 완성 전에 `agent-notes.md`의 용어 분류를 다시 보며, 첫 등장 설명·핵심 객체 배경·약어 풀이·역할 정확성·문서 전체 표기 일관성을 본문에서 확인하고, 호스트명·계정명이 확인 시점 전에 쓰이지 않았는지 본다. `분석 일자`는 실행 로그와 원본 파일 시각으로 KST 시작·종료를 확인한다.

## 지켜야 할 것

- 원본 기록을 수정하거나 파이프라인을 다시 실행하지 않는다.
- 기록에 없는 가설, 실패, 이동, 의도를 만들지 않는다. 실행 계획의 완료·차단 표시를 성공으로 바꾸지 않는다.
- 자격 증명, 토큰, 세션, 재현용 공격 입력을 원고에 넣지 않는다.
- metadata는 `references/items/metadata.md`의 세 항목과 예시를 따르고, 완료본 빌드 검사를 통과해야 한다.
- 분석 도구·배포판·실행 계획 이름을 본문에 반복하지 않는다.
- 보고서 작성 과정이나 인터뷰 진행을 보고서 본문에 쓰지 않는다.
- 도식 SVG를 손으로 고치지 않는다. DDS 입력의 노드·관계·라벨은 `report.md`의 해당 절을 근거로 만들고, 원고에 없는 관계를 추가하거나 핵심 관계를 빼지 않는다.
- 불확실한 값은 추정하지 말고 `미확인`, `보류`, `pending`, `agent-notes.md`에 남긴다.

## 완료 기준

- `report.check.json`에서 `firstMainId: toc`, `metadataRows: 3`, `questionHeadings: []`, `missing: 0`, `broken: 0`, `incomplete: 0`, `reasonless: 0`, `preferenceless: 0`, `preferenceMismatch: 0`, `resultless: 0`, `resultinvalid: 0`, `nextless: 0`, `nextdangling: 0`, `nextmismatch: 0`, `experimentless: 0`을 만족한다.
- `diagram-needs.md`가 모든 질문과 역할·전체도 요구를 다룬다.
- `agent-notes.md`에 원본 경로와 미확인·추론 항목이 남아 있다.
- 완료하지 못한 부분이 있으면 `finalized: false`로 두고 이유를 적는다.
