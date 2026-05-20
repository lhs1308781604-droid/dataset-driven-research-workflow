# Dataset-Driven Research Skills

Dataset-Driven Research Skills is a three-skill workflow for turning open datasets into falsifiable research opportunities, running decision-relevant analyses, and converging toward defensible research mainlines.

中文简介：本项目是一套三 skill 科研工作流。它从开放数据中识别可反证机会，按需执行真实分析，并通过主线收敛控制器避免只停在数据库盘点、局部分析或交接建议。

## What It Is / 项目简介

This repository provides three complementary agent skills:

- `mainline-convergence`: a controller that loops topic selection and execution until a real terminal state is reached.
- `topic-selection`: a dataset-first skill that creates research opportunity cards from open datasets.
- `analysis-execution`: an execution skill that validates files, checks environments, runs analyses, records logs, and updates claim boundaries.

The workflow is inspired by high-standard research skill design: explicit contracts, evidence levels, red-team review, falsification criteria, and handoff boundaries. It is not a paper-writing shortcut and does not guarantee publication.

## Why Dataset-First / 为什么数据集优先

Research ideas often fail because the story is fixed before the evidence is checked. This workflow reverses that order:

1. Start from open, usable datasets.
2. Build dataset capability cards.
3. Extract opportunity objects.
4. Apply a scientific-importance gate.
5. Convert candidates into claim atoms.
6. Search support and refutation evidence in parallel.
7. Let the weakest link define the maximum claim.
8. Run or route decision-relevant analysis when it can change the decision.
9. Hand off only mature opportunities to execution.

核心原则：开放数据不是选题理由，而是机会雷达。真正的科学问题必须由重要现象、领域缺口、可反证主张和证据压力共同定义。

## Repository Structure / 仓库结构

```text
dataset-driven-research-workflow/
├── README.md
├── LICENSE
├── CITATION.cff
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .github/workflows/validate.yml
├── skills/
│   ├── mainline-convergence/
│   │   └── SKILL.md
│   ├── topic-selection/
│   │   └── SKILL.md
│   └── analysis-execution/
│       └── SKILL.md
├── references/
├── templates/
├── examples/
└── runner_profiles/
```

## Install / 安装

This repository is plain Markdown. You can use it in any agent runner that supports local skill or instruction files.

通用安装方式：

1. Clone or download this repository.
2. Point your agent runner to `skills/mainline-convergence/SKILL.md`, `skills/topic-selection/SKILL.md`, and `skills/analysis-execution/SKILL.md`.
3. Keep `references/` and `templates/` available in the same repository so the skills can use their contracts.

OpenClaw and Hermes users can start from:

- `runner_profiles/openclaw.md`
- `runner_profiles/hermes.md`

No proprietary plugin is required.

## Quick Start / 快速使用

Topic selection prompt:

```text
Use the topic-selection skill from dataset-driven-research-workflow.
First run the dataset capability card stage. Do not propose topics before the dataset capability and scientific-importance gates are complete.
Exclude controlled-access, commercial, paid, application-only, privacy-restricted, or non-downloadable datasets.
Return opportunity cards and an execution contract.
```

Mainline convergence prompt:

```text
Use the mainline-convergence skill from dataset-driven-research-workflow.
Do not stop at database search, metadata review, a handoff, or one local Stop/Hold/Pivot.
If a currently feasible analysis would change the branch decision, run it through analysis-execution.
Continue until Strong mainline found, Dry-validated / wet-lab pending, Continue next because of a hard boundary, or Project-level archive.
```

Analysis execution prompt:

```text
Use the analysis-execution skill from dataset-driven-research-workflow.
Choose Discovery, Exploratory, or Claim mode based on task risk.
For new public datasets, align source context, files, labels, endpoints, joinability, and the requested question.
Exploration may run before full alignment, but support/rejection or stop/pivot claims require sufficient alignment, QC, and valid analysis.
Do not claim completion unless real files, logs, outputs, and claim boundaries were checked.
```

## Skill 1: Topic Selection / 选题

`topic-selection` produces evidence-linked opportunity cards and execution contracts. Under `mainline-convergence` or user preauthorization, it should not stop at a handoff when decision-relevant analysis is feasible.

Core outputs:

- Dataset Capability Card / 数据集能力卡
- Opportunity Object / 机会对象
- Scientific Importance Gate / 科学重要性门槛
- Claim Atom / 主张原子
- Support and Refutation Evidence Matrix / 支持与反证证据矩阵
- Weakest-Link Test / 最弱环节测试
- Red-Team Review / 中性批判审查
- Execution Handoff Contract / 执行交接合同

## Skill 2: Analysis Execution / 分析执行

`analysis-execution` receives an execution contract and performs reproducible analysis work.

Core outputs:

- Execution Contract / 执行合同
- Execution Mode / 执行模式
- Paper-Data-Claim Alignment Status / 论文-数据-主张对齐状态
- Environment and Dependency Report / 环境与依赖报告
- Input Openability Report / 文件可打开性报告
- QC Checklist / 质控清单
- Analysis Scripts and Logs / 脚本与日志
- Results Tables and Figures when requested / 结果表与按需图表
- Claim Boundary Update / 结论边界更新
- Concise Handoff / 简洁交接说明

## Skill 3: Mainline Convergence / 主线收敛

`mainline-convergence` coordinates topic selection and execution as one loop. It exists to prevent three common failures:

- stopping after metadata or dataset cards
- stopping after one correct but partial analysis
- treating a local `Stop`, `Hold`, `Pivot`, or `Go-to-validation` as project completion

Terminal states:

- `Strong mainline found`
- `Dry-validated / wet-lab pending`
- `Continue next`
- `Project-level archive`

## Core Concepts / 核心概念

### Dataset Capability Card

A dataset capability card states what a dataset can answer, what it cannot answer, which labels and endpoints are present, and which biases may mislead the analysis.

### Opportunity Object

An opportunity object is a data-exposed scientific opening, such as a strong comparison, hard endpoint, scarce context, new measurement layer, mechanism bridge, or refutation path.

### Claim Atom

A claim atom has this structure:

```text
context + object + comparison/perturbation + endpoint + evidence chain + falsification criterion
```

### Weakest-Link Test

The weakest evidence layer defines the maximum claim. Strong support in one dataset cannot average away an unreliable label, missing endpoint, direct same-claim collision, or inaccessible data layer.

## Workflow / 工作流

```text
mainline-convergence
  -> current evidence inventory
  -> topic-selection
  -> dataset capability card
  -> opportunity object
  -> scientific importance gate
  -> claim atom
  -> support/refutation matrix
  -> weakest-link test
  -> opportunity card
  -> execution contract
  -> analysis-execution
  -> environment check
  -> input openability check
  -> metadata and label validation
  -> QC gates
  -> analysis execution
  -> logs and artifacts
  -> claim boundary update
  -> controller status update
  -> rescue / pivot / restart if needed
```

## Runner Profiles / Agent 用户说明

The workflow is designed to be portable across agent runners. See:

- `runner_profiles/openclaw.md`
- `runner_profiles/hermes.md`

The skills are plain Markdown instructions and do not require a specific proprietary plugin. Runners should follow their own sandbox, approval, and file-system policies.

## Example / 示例

`examples/public_dataset_metadata_example.md` shows a metadata-level example using a public dataset page. It demonstrates how to write a dataset capability card and opportunity card without claiming that a full analysis has been completed.

## Limitations / 局限

- This workflow improves research triage but cannot guarantee a high-impact discovery.
- Metadata-level evidence is not the same as file-level validation.
- Public data are biased toward published, accessible, and popular research areas.
- Mechanistic, interventional, and clinical claims require stronger evidence than correlation.
- Red-team review should stress-test claims, not replace final scientific judgment.

## Disclaimer / 免责声明

This project is for research workflow support only. It does not provide medical advice, does not guarantee publication, and must not be used to bypass controlled-access, commercial, application-only, or privacy-restricted datasets.

本项目仅用于科研工作流辅助，不构成医学建议，不保证论文发表，不应用于绕过受控访问、商业、申请制或隐私受限数据。

## License / 许可证

MIT License. See `LICENSE`.
