# Hermes Runner Profile

Hermes-style agent users can use this repository as a structured research workflow.

## Recommended Use

- Treat `topic-selection` as a planning and evidence contract skill.
- Treat `analysis-execution` as a file-level execution and QC skill.
- Keep the handoff contract visible between agents.
- Do not let the execution agent expand the topic unless real data trigger stop or pivot rules.

## Minimal Prompt

```text
Use dataset-driven-research-workflow.
First apply topic-selection to produce dataset capability cards, opportunity cards, weakest-link tests, and an execution handoff contract.
Then apply analysis-execution only to the selected handoff contract.
```

## Multi-Agent Split

- Main agent: scope, final judgment, and claim boundary.
- Dataset reviewer: openness, sample counts, labels, endpoints, and downloadability.
- Red-team reviewer: collision, overclaim, weak endpoint, bias, and non-falsifiability.
- Execution agent: only after a handoff contract exists.

## Safety Notes

- Keep support and refutation evidence separate.
- Do not claim file-level validation from metadata.
- Preserve logs and output artifacts.
- Update claim boundaries after execution.
