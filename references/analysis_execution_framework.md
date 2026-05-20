# Analysis Execution Framework

This framework executes research analyses from a bounded execution contract.

## Core Sequence

```text
execution contract
-> environment check
-> input openability
-> metadata and label validation
-> QC gates
-> analysis
-> sensitivity checks
-> logs and artifacts
-> claim boundary update
-> final handoff
```

When invoked by `mainline-convergence`, exploratory analysis may update branch-level controller status such as Continue, Narrow, Pivot, or Hold. Claim mode is required before final support/rejection, `Validated Go`, `Dry-validated / wet-lab pending`, final Stop, project-level archive, or manuscript-facing updates.

## Repair Philosophy

Repair technical blockers when safe. Do not repair scientific uncertainty by inventing labels, changing endpoints, or silently replacing the question.

Safe repair includes local environments, open-source dependencies, path fixes, parser fixes, public re-downloads, and reruns.

Ask before large downloads, account actions, paid services, system-wide installs, overwrites, uploads, or manuscript-level claim changes.
