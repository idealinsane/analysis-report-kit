# 수동 분석 중 보고서 작성

분석을 시작하면서 기록을 쌓고, 진행 중인 분석과 보고서를 함께 갱신하는 상태에서 시작한다.

호출자와의 진행 방식은 [manual-interview.md](manual-interview.md)를 따른다. 현재 상태를 확인하고 다음 분석 절차와 필요한 자료를 한 번에 하나씩 안내한 뒤 응답을 기다린다.

## 전제

- 분석 중에는 결론을 먼저 정하지 않는다. 확인된 사실, 현재 판단, 아직 확인하지 못한 범위를 분리해 기록한다.
- 분석 단계는 실제 행동이나 관찰의 경계다. 판단만 바뀌면 새 분석 단계를 만들지 않고 같은 질문의 `history[]`에 검토 차례를 추가한다.
- 각 행동과 판단은 일어난 시점에 기록한다. 나중에 기억으로 이력을 다시 쓰지 않는다.
- 원본 명령 출력과 스크린샷은 요약 전에 보관한다. 원본을 수정하거나 삭제하지 않는다.
- 보고서는 `finalized: false` 진행본으로 시작한다. `finalized: true`는 기록 검토가 끝난 뒤에만 쓴다.
- 시각이 없는 행동에는 정확한 시각을 만들지 않는다. 확인한 시각과 시간대, 기록 범위를 적는다.

## 절차

1. **시작 틀과 범위**: 템플릿을 복사해 `report.md`를 열고 `title`, `finalized: false`, `metadata`, `overview.scope`, `sourceNote`를 적는다. `metadata`의 `분석 도구`와 `분석 대상`은 시작 시점에 확정하고, `분석 일자`는 마감 시점에 KST 시작~종료 형식으로 적는다. 범위는 `overview.scope`에 적는다.
2. **원본 축적과 출처 등록**: 명령 출력, 스크린샷, 설정·버전, 권한·계정 응답을 `evidence/` 또는 기록 폴더에 원본 그대로 저장한다. 새 자료마다 `sources[]`의 `id`, `name`, `locator`, `original`을 추가하고, 그 자료로 확인한 사실이 생기면 `supports`를 갱신한다. 비밀번호·토큰·세션·재현 입력은 저장하거나 첨부하지 않는다.
3. **분석 단계 기록**: 행동이나 관찰이 끝날 때마다 `events[]`의 `id`, `name`, `asset`, `time`, `fact`, `known[]`을 만들거나 갱신한다. 같은 자산에서 확인한 새 사실은 해당 분석 단계에 반영하고, 새 행동이나 관찰 경계가 생기면 새 분석 단계으로 나눈다.
4. **질문과 판단 갱신**: 분석 단계의 판단마다 `questions[]`의 `question`, `answer`, `status`, `basis`를 갱신한다. 답이 아직 없으면 `answer`를 비우고 대기 상태로 두며, 추가 확인이 필요하면 `pending`에 적는다. 이전 판단은 지우지 않는다.
5. **검토 이력 추가**: 같은 질문의 새 검토마다 `history[]` 항목을 추가하고, 그 시점에 확인된 `stage`, `actor`, `inputs`, `hypotheses[]`, `selected_hypothesis`, `hypothesis_result`, `next_hypothesis`, `judgment`, `reason`, `experiment`, `result`, `failure`, `limit`, `reassessment`만 적는다. 가설이 둘 이상이면 `selected_hypothesis`에 우선한 가설을 가설 목록과 같은 문장으로 적고 `hypothesis_result`에 결과를 적으며, `기각`·`차단` 뒤에 다음 우선 가설로 넘어가면 `next_hypothesis`를 다음 항목과 맞춘다. `reason`에 선택 이유를 적는다.
6. **확인 자료 연결**: 안전한 스크린샷이나 텍스트를 `events[].evidence`에 연결한다. `label`, `image`(선택), `wide: true`(선택), `caption`, `text`를 쓰고 `source` 링크는 넣지 않는다. 원본을 수정하지 않는다.
7. **진행 상태와 중간 빌드**: 해결되지 않은 항목은 `overview.pending`, `events.pending`, `questions.pending`, `impact.pending` 가운데 맞는 곳에 적는다. 분석 단계나 질문이 늘어날 때마다 `node build.cjs report.md`로 진행본을 빌드하고 `output/report.check.json`의 깨진 연결·누락 도식·미작성 항목을 확인한다.
8. **현재까지의 결론 정리**: 확인된 범위에서 `impact`의 `confirmed`, `excluded`, `unknown`을 갱신하고, 필요한 조치와 확인 조건을 `responses[]`에 적는다. `roles`와 `topology`의 설명과 `overview`의 `headline`, `summary`, `points`도 현재 확보한 사실에 맞게 갱신한다. 진행 중 결론은 최종 결론처럼 쓰지 않는다.
9. **도식 갱신**: 원고의 `roles`, `topology`, `events`, `questions`, `history`를 기준으로 DDS 입력을 만든다. 전체 자산도는 `free` 모드에서 자산 구조 Layer 1 위에 정보 획득·횡적 이동 Layer 2를 `layers`로 겹치고, 표현은 도식 밀도에 따라 `layers.presentation.kind`를 `badges` 또는 `cards`로 고르며, 같은 머신 서비스는 `groups` 박스로 묶고, 확인 전 식별자를 뒤에서 발견한 이름으로 바꾸지 않는다. 확인된 분석 단계만 전체도에 반영한다. 질문마다 판단 근거 도식을 하나 만들고, 대안과 기각·보류 상태는 노드 라벨에 적는다. 미확정 관계를 확정처럼 그리지 않는다. 원고가 바뀌면 DDS 입력을 다시 만들고 SVG를 재생성하며, 완성된 SVG를 직접 고치지 않는다.
10. **마감**: 기록을 시간순으로 대조하고, 해결된 `pending`은 지우며 남은 항목은 `limit`이나 `impact.unknown`, 다음 확인 과제에 근거해 적는다. `metadata`의 `분석 일자`, `sources[].supports`, `overview`, `impact`, `responses`, `retrospective`를 갱신한 뒤 `finalized: true`로 바꾸고 [checks.md](../checks.md)를 확인한다.

## 마치기 전에

- 모든 분석 단계와 판단 이력이 당시 기록과 대조되는지 본다.
- raw 출력과 스크린샷이 원본 그대로 남아 있는지 본다.
- 진행 중 판단을 최종 결론처럼 승격하지 않았는지 본다.
- 미확인 항목을 추정으로 채우지 않고 `미확인`, `보류`로 남겼는지 본다.
- 해결된 `pending`이 남아 있지 않고, 남은 확인 과제는 기록상 한계와 맞는지 본다.
- 분석 도구·배포판 이름이 본문에 반복되지 않았는지 본다.
