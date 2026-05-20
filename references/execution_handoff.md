# Execution Contract

The execution contract connects topic selection to analysis execution.

Under `mainline-convergence`, a handoff is not a stopping point. If controller preauthorization exists and no hard boundary is hit, the contract should immediately route to `analysis-execution`.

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

The topic-selection skill does not replace analysis execution. The analysis-execution skill must re-check files, labels, dimensions, dependencies, outputs, and decision-relevant analyses before accepting a claim.

`Go-to-validation` is not a completed strong candidate. It means the candidate is worth real validation.
