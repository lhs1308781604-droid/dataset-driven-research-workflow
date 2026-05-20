# OpenClaw Runner Profile

OpenClaw users can load the Markdown skills as agent workflow instructions.

## Recommended Use

1. Load `skills/mainline-convergence/SKILL.md` when the user wants a defensible mainline, not just a candidate list.
2. Let it route between `skills/topic-selection/SKILL.md` and `skills/analysis-execution/SKILL.md`.
3. Do not stop at metadata, a handoff, or one branch-level Stop/Hold/Pivot when a decision-relevant analysis remains feasible.
4. Execute only within the local environment and approval boundaries.

## Minimal Prompt

```text
Use the dataset-driven-research-workflow mainline-convergence skill.
Route through topic-selection and analysis-execution as needed.
If a feasible analysis can change the branch decision, run it instead of stopping at metadata or handoff.
Continue until Strong mainline found, Dry-validated / wet-lab pending, Continue next, or Project-level archive.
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
