---
name: "analysis-report-kit"
description: "Use when creating, revising, or generating an analysis report PDF (분석 보고서) from Markdown YAML with the approved Pandoc template. Covers first-page table of contents, plain-language report context, provisional drafts, optional screenshot evidence, descriptive headings, monochrome typography with blue/red emphasis, minimal hyperlinks, cell-bordered tables, and Diagram Design System diagrams."
---

# YAML 기반 분석 보고서 PDF

이 스킬은 재사용 가능한 분석 보고서 템플릿이다. 내용은 `report.md` 첫머리의 YAML이 소유하고 Pandoc 템플릿이 반복 구조와 문서 표현을 맡는다. 별도 보고서 JSON이나 Lua 필터를 만들지 않는다. 도식은 `diagram-design-system`을 따른다.

## 먼저 작업 경로를 고른다

보고서를 쓰기 전에 데이터가 어느 시점에 만들어졌는지에 따라 경로를 먼저 고른다.

- **파이프라인 실행 결과가 이미 있다** → [파이프라인 결과 경로](references/workflows/pipeline-report.md)
- **수동 분석을 시작하면서 기록을 쌓는 중이다** → [수동 분석 경로](references/workflows/manual-analysis.md), [인터뷰 진행](references/workflows/manual-interview.md)

파이프라인 결과를 먼저 고정한 뒤 수동 분석을 이어가는 경우에는 파이프라인 경로로 시작하고, 이후 기록은 수동 분석 경로의 기록 방식을 붙인다. 두 경로 모두 아래 공통·항목 규칙을 따른다.

## 시작과 빌드

`assets/`가 빈 프로젝트다. 작업 폴더에 `cp -R assets/. <폴더>/`로 복사하고 `start.md`를 `report.md`로 쓴다. Node.js 20 이상, Pandoc, Chrome(HTML/CSS를 PDF로 인쇄), 한국어 글꼴이 필요하다.

```sh
npm ci --ignore-scripts --no-audit --no-fund
node build.cjs report.md
```

경로를 자동으로 찾지 못하면 `PANDOC`과 `CHROME_PATH`를 설정한다. 결과는 `output/report.pdf`, `output/report.html`, `output/report.check.json`이다.

## 규칙 문서

| 계층 | 문서 | 적용 범위 |
|---|---|---|
| 작업 경로 | `references/workflows/` | 파이프라인 결과 / 수동 분석 시작·인터뷰 절차 |
| 에이전트 | [agents/report-writer.md](agents/report-writer.md) | 보고서 작성 에이전트의 입력·산출물·절차 |
| L1 공통 | [references/common.md](references/common.md) | 모든 항목의 사실·범위·문장·보안 원칙 |
| L2 문장 | [references/prose.md](references/prose.md) | 제목과 문장 표현 |
| L2 용어 | [references/terminology.md](references/terminology.md) | 보고서별 용어 선택·첫 등장 설명·재귀 풀이 규칙 |
| L2 표현 | [references/presentation.md](references/presentation.md) | 첫 페이지, 표, 색, 링크, 머리말·꼬리말 |
| L2 도식 | [references/diagrams.md](references/diagrams.md) | DDS 입력·배치·강조·파일 연결 |
| L2 검사 | [references/checks.md](references/checks.md) | 진행본·완료본, 빌드 검사, 배포 전 확인 |
| L3 항목 | `references/items/` | 구조 항목별 필드·내용 규칙 |

## 원고 구조

최상위 필드: `title`, `finalized`, `metadata`, `overview`, `roles`, `topology`, `events`, `impact`, `responses`, `retrospective`, `sources`, 선택 `sourceNote`.

8절 순서: 분석 개요 → 주체 관계 → 전체 자산 토폴로지와 분석 단계 순서 → 분석 단계별 상세 분석 → 최종 영향 → 대응·우선순위 → 분석에서 얻은 교훈 → 근거 자료.

- [metadata](references/items/metadata.md)
- [overview](references/items/overview.md)
- [roles](references/items/roles.md)
- [topology](references/items/topology.md)
- [events](references/items/events.md)
- [questions](references/items/questions.md)
- [history](references/items/history.md)
- [evidence](references/items/evidence.md)
- [impact](references/items/impact.md)
- [responses](references/items/responses.md)
- [retrospective](references/items/retrospective.md)
- [sources](references/items/sources.md)

## 작업 순서

1. 파이프라인 결과가 있는지, 수동 분석 중인지 먼저 판단하고 해당 `references/workflows/` 문서를 읽는다.
2. [common.md](references/common.md)와 [prose.md](references/prose.md), [presentation.md](references/presentation.md)를 읽는다.
3. 원고에서 다루는 각 항목의 `references/items/` 문서를 읽는다.
4. [diagrams.md](references/diagrams.md)에 따라 필요한 도식을 만들고 `figure`에 연결한다.
5. `node build.cjs report.md`로 빌드하고 [checks.md](references/checks.md)의 항목을 확인한다.
