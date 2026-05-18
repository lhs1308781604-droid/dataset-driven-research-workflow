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

## Repair Philosophy

Repair technical blockers when safe. Do not repair scientific uncertainty by inventing labels, changing endpoints, or silently replacing the question.

Safe repair includes local environments, open-source dependencies, path fixes, parser fixes, public re-downloads, and reruns.

Ask before large downloads, account actions, paid services, system-wide installs, overwrites, uploads, or manuscript-level claim changes.

