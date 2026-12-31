# analysis-report-kit

자산 토폴로지 위의 사건 큰 흐름 안에 사건별 판단의 작은 흐름을 붙여, 분석 과정과 근거를 하나의 보고서로 빌드하는 도구입니다.

## 보고서 형식

![큰 흐름 안에 들어가는 작은 흐름](docs/images/report-structure.svg)

큰 흐름은 자산 토폴로지 위에 확인된 사건과 그 순서입니다. 작은 흐름은 각 사건 안에서 확보한 정보의 조합, 실제 검토한 가설과 선택 이유, 시도와 결과, 확인된 실패 원인·한계, 재평가의 이력입니다. 작은 흐름은 큰 흐름과 따로 떨어진 순환도가 아니라 해당 사건 아래에 붙습니다. 기록에 없는 가설·실패·이동·의도는 넣지 않습니다.

## 도구 구조

![보고서 작성과 빌드 구조](docs/images/report-kit-flow.svg)

| 단계 | 위치 | 역할 |
|---|---|---|
| 원고 | `report.md` | YAML에 분석 내용, 사건·질문·판단 이력, 확인 자료를 적고 `diagrams/`의 도식을 참조합니다. |
| 도식 | `diagrams/` | Diagram Design System(DDS)으로 만든 SVG와 Excalidraw, 입력 파일을 보관합니다. `report.md`의 `figure`가 SVG를 가리킵니다. |
| 빌드 | `assets/` | 새 보고서에 복사하는 시작 원고, Pandoc 템플릿, 인쇄용 CSS, `build.cjs`가 있습니다. `build.cjs`가 HTML 조립과 PDF 인쇄, 검사를 실행합니다. |
| 출력 | `output/` | 빌드 결과인 `report.pdf`, `report.html`과 구조 검사 결과인 `report.check.json`을 둡니다. |

`report.check.json`은 빌드가 자동으로 남기는 구조 검사 결과입니다. 첫 쪽 목차 여부, 목차 쪽 번호, 필수 절·질문·도식 누락, 깨진 링크, 질문형 제목을 확인하며, 사람의 판단이나 문장 품질을 평가하지 않습니다.

보고서 쪽은 필요한 도식의 유형과 노드·관계·순서·강조를 먼저 기술합니다. DDS는 그 입력을 SVG와 Excalidraw로 렌더링하고, 빌드 스크립트는 완성된 SVG를 참조할 뿐 DDS를 실행하지 않습니다.

## 실행

`assets/`를 새 보고서 폴더에 복사하고 `start.md`를 `report.md`로 바꾼 뒤 YAML을 채웁니다.

```sh
mkdir my-report
cp -R assets/. my-report/
cd my-report
npm ci --ignore-scripts --no-audit --no-fund
node build.cjs report.md
```

Node.js 20 이상, Pandoc, Chrome 또는 Chromium이 필요합니다. 실행 파일 위치를 자동으로 찾지 못하면 `PANDOC`과 `CHROME_PATH`를 설정합니다.

`SKILL.md`에는 YAML 필드, 작성·검수 절차, 완료본 검사 기준이 있습니다. 확인 자료의 원본은 `evidence/`에 둡니다.
