# history

같은 질문에 대한 한 번의 검토 기록이다.

## 필드

- `stage`: 검토 단계의 이름.
- `actor`: 판단하거나 수행한 주체. 실행 변형명을 반복하지 않는다.
- `inputs`: 그 시점에 확보하거나 대조한 정보.
- `hypotheses[]`: 실제로 비교한 가설과 대안 목록. 기록에 있을 때만 쓴다.
- `selected_hypothesis`: `hypotheses` 중 실제로 우선하여 선택해 진행한 가설. `hypotheses` 항목과 같은 문장으로 적는다. 가설이 둘 이상이면 반드시 적는다.
- `hypothesis_result`: 우선 가설의 결과. `확인`, `기각`, `차단`, `미검증` 중 하나다.
- `next_hypothesis`: 우선 가설이 `기각` 또는 `차단`되어 같은 질문에서 다음 우선 가설로 넘어갈 때, 다음 `history` 항목의 `selected_hypothesis`와 같은 문장으로 적는다. 다음 항목이 없으면 생략한다.
- `judgment`: 그 시점에 내린 판단.
- `reason`: `selected_hypothesis`나 판단을 선택한 이유를 적는다.
- `experiment`: 선택한 가설을 근거로 실제로 보낸 요청·명령·표본·대조 실험. HTTP 요청이면 메서드·경로·핵심 입력 형식이나 매개변수, 명령이면 실행 대상과 명령 요지, 오프라인 분석이면 대조한 자료와 조건을 적는다. 자격 증명·토큰·비밀번호 원문은 적지 않는다.
- `result`: `experiment`를 수행한 뒤 실제로 관찰한 결과.
- `failure`: 실패 원인이 확인된 경우에만 적는다.
- `limit`: 판단할 수 없었던 범위와 이유.
- `reassessment`: 새 정보를 반영해 이전 판단을 유지·수정·보류한 결과.

해당하지 않는 항목은 비워 두거나 생략한다. 기록에 없는 가설, 선택 이유, 실패, 이동, 의도를 만들지 않는다. 여러 가설을 적었는데 `selected_hypothesis`, `hypothesis_result`, `reason`을 비우거나 `selected_hypothesis`가 가설 목록과 다르면 완료본 빌드가 실패한다. `기각`·`차단` 뒤에 다음 우선 가설이 이어지는데 `next_hypothesis`가 없거나 다음 항목의 `selected_hypothesis`와 다르면 완료본 빌드가 실패한다.
