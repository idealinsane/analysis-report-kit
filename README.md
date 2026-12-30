# analysis-report-pandoc

Markdown 파일 одного YAML 원고를 Pandoc 템플릿과 Chrome 인쇄로 한국어 **분석 보고서** PDF로 만드는 재사용 스킬입니다.

- 첫 쪽: 제목, 독자용 설명 문장, 실제 쪽 번호가 붙는 목차
- 구조: 사건 개요 → 주체 관계 → 자산 토폴로지와 사건 순서 → 사건별 판단 이력 → 영향 → 대응 → 교훈 → 근거 자료
- 진행 중 보고서: `finalized: false`, 결론이나 도식이 없어도 진행본 PDF 생성
- 선택형 확인 자료: 사건별 텍스트 카드와 스크린샷 0~다수
- 조판: 검정 기본, 강조만 파랑·빨강, 셀 구분선이 있는 표
- 검사: 목차 첫 쪽, 목차 쪽 번호, 질문형 제목, 누락 도식·이미지·답·내부 링크
- 도식: [Diagram Design System](https://github.com/idealinsane/diagram-design-system)으로 생성한 SVG와 Excalidraw

## 설치

이 저장소의 `SKILL.md`와 `assets/`를 Aside 사용자 스킬 폴더에 둡니다. 예: `~/.aside/u/0/skills/user/analysis-report-pandoc/`.

## 새 보고서

```sh
cp -R assets/. /path/to/new-report/
cd /path/to/new-report
npm ci --ignore-scripts --no-audit --no-fund
node build.cjs report.md
```

Node.js 20 이상, Pandoc, Google Chrome과 한국어 글꼴이 필요합니다. 실행 파일을 자동으로 찾지 못하면 `PANDOC`, `CHROME_PATH`를 지정합니다. 결과는 `output/report.pdf`, `output/report.html`, `output/report.check.json`입니다.

작성 규칙과 YAML 구조는 [SKILL.md](SKILL.md)를 따릅니다.
