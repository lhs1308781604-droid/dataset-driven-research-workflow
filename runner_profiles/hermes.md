# Hermes Runner Profile

Hermes-style agent users can use this repository as a structured research workflow.

## Recommended Use

- Treat `mainline-convergence` as the controller when the goal is a complete research mainline rather than a candidate list.
- Treat `topic-selection` as a planning and evidence contract skill.
- Treat `analysis-execution` as a file-level execution and QC skill.
- Treat the handoff contract as an internal execution contract, not a stopping point when preauthorization exists.
- Do not let the execution agent expand the topic unless real data trigger stop, pivot, rescue, or restart rules.

## Minimal Prompt

```text
Use dataset-driven-research-workflow.
Start with mainline-convergence when the user asks for a strong mainline.
Use topic-selection for dataset capability cards, opportunity cards, weakest-link tests, and execution contracts.
Use analysis-execution for decision-relevant real analysis.
Do not stop at metadata, a handoff, or one local Stop/Hold/Pivot if the controller requires continuation.
```

## Multi-Agent Split

- Main agent: scope, final judgment, and claim boundary.
- Controller: terminal-state enforcement and branch continuation.
- Dataset reviewer: openness, sample counts, labels, endpoints, and downloadability.
- Red-team reviewer: collision, overclaim, weak endpoint, bias, and non-falsifiability.
- Execution agent: after an execution contract exists, or when the controller requires feasible decision-relevant analysis.

## Safety Notes

- Keep support and refutation evidence separate.
- Do not claim file-level validation from metadata.
- Preserve logs and output artifacts.
- Update claim boundaries after execution.
