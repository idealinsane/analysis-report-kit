# 진행본·완료본과 빌드 검사

## 진행본과 완료본

- `finalized: false` 또는 생략은 진행본이다. 도식이 없으면 `준비 중`, 깨진 연결은 `연결 대기`로 바꾸고 미작성 답은 대기 상태로 둔다. 제목만 있어도 PDF가 생성돼야 한다.
- `finalized: true`는 문서 마감 상태이지 모든 사실의 확정이 아니다. 완료본 빌드는 8절·질문·답·도식·판단 이력·출처 연결과 메타데이터 표를 검사한다.

## 빌드 명령

```sh
node build.cjs report.md
```

경로를 자동으로 찾지 못하면 `PANDOC`과 `CHROME_PATH`를 설정한다. 결과는 `output/report.pdf`, `output/report.html`, `output/report.check.json`이다.

## 빌드 뒤 확인

1. `node build.cjs report.md`가 성공하고 `output/report.check.json`을 남겼는지 본다.
2. 완료본에서 `firstMainId: toc`, 채워진 `tocPages`, `metadataRows: 3`, `questionHeadings: []`, `missing: 0`, `broken: 0`, `incomplete: 0`을 확인한다.
3. PDF를 렌더링해 첫 쪽 목차·제목·메타데이터 표, 둘째 쪽 시작, 표 셀 선, 잘림·겹침, 빈 분기 레인이 없는지 본다.
4. 본문에 통용되지 않는 내부 이름·약어가 설명 없이 남아 있지 않고, 첫 등장 문장 또는 바로 다음 문장에서 설명됐는지 본다. 임시 번역어나 모호한 대체어(`구조`, `그것`)가 없으며, 같은 대상이 문서 전체에서 같은 이름으로 불리는지와 설명에 쓰인 용어가 이해 가능한 단위까지 풀렸는지도 본다. `agent-notes.md`에 보고서별 용어 분류가 있는지도 본다.
5. 도식의 노드·관계·순서·라벨을 원고의 `roles`, `topology`, `events`, `questions`, `history`와 대조한다. 원고에 없는 관계가 없고, 원고의 핵심 관계가 빠지지 않았는지 본다.
6. 표 `근거` 행과 `기술 보고서` 같은 반복 출처 링크가 다시 생기지 않았는지 점검한다.
7. 배포용으로 `node_modules`·이전 출력·임시 파일을 빼고 원고·템플릿·도식·증거·`README`를 묶는다. 새 폴더에 풀어 오프라인 재빌드하고 구조 검사 결과와 본문을 대조한다.
