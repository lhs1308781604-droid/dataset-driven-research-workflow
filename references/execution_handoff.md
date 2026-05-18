# Execution Handoff

The handoff contract connects topic selection to analysis execution.

## Required Fields

- selected opportunity card
- execution question
- allowed scope
- forbidden scope
- expected data sources
- required metadata
- primary endpoint
- secondary endpoints
- recommended methods
- QC gates
- stop rules
- pivot rules
- expected artifacts
- figure policy
- claim boundary before execution

## Handoff Rule

The topic-selection skill does not validate files or run statistics. The analysis-execution skill must re-check files, labels, dimensions, dependencies, and outputs before accepting a claim.

