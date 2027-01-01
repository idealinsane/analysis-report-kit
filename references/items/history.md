# history

같은 질문에 대한 한 번의 검토 기록이다.

## 필드

- `stage`: 검토 단계의 이름.
- `actor`: 판단하거나 수행한 주체. 실행 변형명을 반복하지 않는다.
- `inputs`: 그 시점에 확보하거나 대조한 정보.
- `hypotheses[]`: 실제로 비교한 가설과 대안 목록. 기록에 있을 때만 쓴다.
- `selected_hypothesis`: `hypotheses` 중 실제로 우선하여 선택해 진행한 가설. `hypotheses` 항목과 같은 문장으로 적는다. 가설이 둘 이상이면 반드시 적는다.
- `judgment`: 그 시점에 내린 판단.
- `reason`: `selected_hypothesis`나 판단을 선택한 이유를 적는다.
- `action`: 실제로 수행한 검토나 시도.
- `result`: 실제로 관찰한 결과.
- `failure`: 실패 원인이 확인된 경우에만 적는다.
- `limit`: 판단할 수 없었던 범위와 이유.
- `reassessment`: 새 정보를 반영해 이전 판단을 유지·수정·보류한 결과.

해당하지 않는 항목은 비워 두거나 생략한다. 기록에 없는 가설, 선택 이유, 실패, 이동, 의도를 만들지 않는다. 여러 가설을 적었는데 `selected_hypothesis`나 `reason`을 비우거나 `selected_hypothesis`가 가설 목록과 다르면 완료본 빌드가 실패한다.
