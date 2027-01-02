# 파이프라인 결과로 보고서 작성

이미 실행된 파이프라인의 로그, 명령 출력, 스크린샷, 결과 파일이 있는 상태에서 시작한다.

## 전제

- 파이프라인 실행 결과는 고정된 기록이다. 보고서를 쓰기 위해 파이프라인을 다시 실행하거나, 원본 기록을 수정하거나, 없는 단계를 채우지 않는다.
- 원본 파일은 읽기 전용으로 둔다. 작업 폴더에는 `report.md`, 도식, 확인 자료 사본만 만든다.
- 실행 계획·요약 문장과 실제 명령 출력·도구 반환을 구분한다. 계획이나 요약의 주장은 그 자체로 확인된 사실이 아니며, 관측 결과와 대조한 뒤에만 사실로 적는다.
- 자동 실행의 종료와 분석 일자가 가리키는 시점이 다르면 두 시점을 구분한다.
- 시각이 없는 기록에는 정확한 시각을 만들지 않는다. 로그 순서나 기록된 범위를 쓴다.

## 절차

1. **기록 경계 확인**: 결과 트리, 파이프라인 설정·버전, 로그, 명령 출력, 스크린샷, 결과 파일을 확인한다. 기록 루트, 실행 기간, 시간대, 빠진 자료와 읽을 수 없는 자료를 먼저 파악한다.
2. **metadata와 출처 초안**: `title`, `finalized: false`, `metadata`의 `분석 도구`, `분석 대상`, `분석 일자`를 확인된 범위에서 적는다. 수동 분석은 `수동 분석`, 파이프라인은 `도구 (모델명)`으로 적는다. 필요하면 `sourceNote`에 기준 경로를 적는다. `sources[]`는 아직 `id`, `name`, `locator`, `original`만 채운다. `supports`는 사실을 추출한 뒤 채운다.
3. **사실 추출과 확인 자료 선택**: 자산, 계정, 시각, 입력, 행동, 결과, 접근 성공·실패, 확인하지 못한 범위를 원본 위치와 함께 정리한다. 실행 계획의 완료·차단 표시를 성공으로 바꾸지 않는다. 확인 자료가 있으면 원본 훼손이나 비밀값 노출이 없는지 보고 `evidence/`에 사본을 둔다. 이미지가 없으면 `events[].evidence`를 생략한다.
4. **출처 확정**: 3단계에서 확인한 사실에 맞춰 각 `sources[].supports`를 채우고, 관련 없는 출처를 정리한다. `original`과 `locator`를 실제 파일과 다시 대조한다.
5. **분석 단계·질문·판단 이력 작성**: 시간순으로 실제 분석 단계마다 `events[]`를 만들고 `id`, `name`, `asset`, `time`, `fact`, `known[]`, `questions[]`, `evidence[]`(선택), `next`를 채운다. 분석 단계의 판단마다 `questions[]`의 `question`, `answer`, `status`, `basis`를 적는다. 파이프라인 단계 이름이 아니라 실제로 일어난 일을 단계명과 제목으로 쓴다.
6. **판단 이력 채우기**: `history[]`에는 기록에 있는 `stage`, `actor`, `inputs`, `hypotheses[]`, `selected_hypothesis`, `hypothesis_result`, `next_hypothesis`, `judgment`, `reason`, `experiment`, `result`, `failure`, `limit`, `reassessment`만 적는다. 가설이 둘 이상이면 `selected_hypothesis`에 우선한 가설을 가설 목록과 같은 문장으로 적고 `hypothesis_result`에 결과를 적으며, `기각`·`차단` 뒤에 다음 우선 가설로 넘어가면 `next_hypothesis`를 다음 항목과 맞춘다. `reason`에 선택 이유를 적는다. 판단이 바뀐 과정은 지우거나 합치지 말고 검토 차례로 남긴다.
7. **최종 판단과 교훈**: `impact`의 `question`, `confirmed`, `excluded`, `unknown`을 확인 범위대로 나눈다. `responses[]`의 `measure`, `status`, `prerequisite`, `reason`과 `retrospective`를 기록에 근거해 적는다.
8. **관계·전체도 설명과 개요**: `roles`의 `description`, `basis`와 `topology`의 `description`을 적는다. 본문 결론이 정리된 뒤 `overview`의 `headline`, `summary`, `scope`, `points`를 쓰고 제목을 확정한다. 같은 내용을 개요와 본문에서 반복하지 않는다.
9. **도식 만들기**: [diagrams.md](../diagrams.md)에 따라 `report.md`에서 DDS 입력을 추출해 `diagram-design-system` 도식을 만든다. 전체 자산도는 자산 구조 Layer 1과 정보 획득·횡적 이동 Layer 2를 `free` 모드의 `layers`로 겹치고, 표현은 도식 밀도에 따라 `layers.presentation.kind`를 `badges` 또는 `cards`로 고르며, 같은 머신 서비스는 `groups` 박스로 묶고 확인 시점 전의 호스트명·계정명은 쓰지 않는다. `roles`는 `topology` 모드, 질문마다 판단 근거 도식 하나를 둔다. 노드·관계·순서·대안은 원고의 `roles`, `topology`, `events`, `questions`, `history`와 대조하고, 확인된 분석 단계와 사실만 배치하며 실행되지 않은 계획 노드를 넣지 않는다. 만든 파일을 각 `figure`에 연결한다.
10. **빌드와 대조**: [checks.md](../checks.md)에 따라 빌드한다. 확인 문장을 `sources[]`와 대조하고 분석 단계 순서를 원본 시각이나 로그 순서와 대조한다. 기록 검토가 끝난 뒤에만 `finalized: true`로 바꾼다.

## 마치기 전에

- 모든 최상위 항목을 채웠는지 본다. `metadata`, `overview`, `roles`, `topology`, `events`, `impact`, `responses`, `retrospective`, `sources`, 선택 `sourceNote`.
- 기록에 없는 가설, 실패, 이동, 의도가 들어가지 않았는지 본다.
- `sources[]`의 `original`과 `supports`가 실제 파일과 일치하는지 본다.
- 실행 계획의 주장과 관측 결과가 섞이지 않았는지 본다.
- 진행본이면 미확정 항목을 `미확인`, `보류`로 남긴다.
