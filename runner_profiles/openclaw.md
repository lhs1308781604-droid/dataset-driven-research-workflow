# OpenClaw Runner Profile

OpenClaw users can load the Markdown skills as agent workflow instructions.

## Recommended Use

1. Load `skills/topic-selection/SKILL.md`.
2. Run dataset-first opportunity selection.
3. Produce an execution handoff contract.
4. Load `skills/analysis-execution/SKILL.md`.
5. Execute only within the local environment and approval boundaries.

## Minimal Prompt

```text
Use the dataset-driven-research-workflow topic-selection skill.
Start from dataset capability cards and do not propose topics before the scientific-importance gate.
After convergence, produce an execution handoff contract for analysis-execution.
```

## Execution Prompt

```text
Use the dataset-driven-research-workflow analysis-execution skill.
Validate openability, metadata, labels, environment, QC gates, outputs, logs, and claim boundaries.
Do not mark a step complete unless it maps to real inspected files or outputs.
```

## Safety Notes

- Do not bypass controlled-access datasets.
- Do not upload private data unless the user explicitly approves.
- Prefer local virtual environments for dependency repair.
- Ask before large downloads, paid APIs, login actions, system-wide installs, or overwrites.
