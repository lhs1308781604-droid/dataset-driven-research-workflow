---
name: analysis-execution
description: Evidence-based scientific analysis execution. Use when a user asks to execute, validate, run, reproduce, or complete a research analysis. The skill chooses a risk-adaptive mode, aligns paper/data/claims for new public datasets, validates files and metadata, repairs safe blockers, runs reproducible analyses, performs QC, updates claim boundaries, and returns a concise handoff.
---

# Analysis Execution

Execute real research analyses with reproducible artifacts and bounded claims. Use the lightest workflow that protects quality.

## Operating Modes

- `Discovery mode`: locate/download/open files, inventory metadata, run QC, and perform light probes. No biological or claim-level conclusion.
- `Exploratory mode`: run sandbox statistics or small models to test feasibility. Output exploratory signals only; no support/rejection or mainline update.
- `Claim mode`: required before support, rejection, contradiction, stop, pivot, manuscript, or mainline-changing claims. Requires sufficient alignment, QC, statistical fit, and review.

Fast path: for trivial checks, field dictionaries, file listings, table filters, deterministic bug fixes, or fixed reruns, do the work, verify output, and avoid full workflow ceremony.

## Adaptive Alignment

For new public datasets, paper-associated datasets, first-time dataset use, or datasets that may affect a claim, internally align source context, available files, labels/endpoints, joinability, and requested question.

Levels:

- `LIGHT`: obvious use or simple QC. Confirm identity, layer, and purpose.
- `STANDARD`: new analysis dataset. Confirm source/documentation context, sample structure, labels/endpoints, open entry points, and analyzable question.
- `STRICT`: required before `Claim mode`.

Alignment must not block data reconnaissance. Before alignment is complete, the agent may run file inventory, openability checks, metadata parsing, ID-overlap checks, coverage checks, QC, and sandbox/exploratory statistics. These outputs have no claim authority until alignment is sufficient.

Evidence-status labels:

- `ANALYSIS_READY`: source context, key files, labels, joinability, and analysis target align.
- `PARTIAL_FILE_ANALYSIS`: only a verified subset is available; conclusions are subset-limited.
- `INCOMPLETE_EVIDENCE`: key files, labels, metadata, documentation, or joinability are missing; do not say unsupported.
- `NOT_APPLICABLE`: dataset does not answer the question; do not call this negative.
- `NEGATIVE_RESULT`: only after sufficient alignment and valid analysis truly fails to support or opposes the claim.

Wording lock: incomplete evidence means "insufficient to evaluate"; non-applicable means "not suitable for this claim"; partial files mean "within the verified subset".

Early stop is allowed when metadata or file checks prove the needed endpoint, sample type, label, or joinability is absent and cannot be reasonably repaired. Mark `NOT_APPLICABLE` or `INCOMPLETE_EVIDENCE`, not `NEGATIVE_RESULT`.

## Execution

For substantial tasks, keep a compact contract: question, mode, datasets, endpoints, methods, alignment status, QC gates, outputs, output directory, stop/pivot rules, and claim boundary.

Validate only what matters for the mode:

- files or public sources exist and can be opened
- parser, dimensions, sample/unit counts, labels, metadata, missingness, duplicates, batch/cohort fields, and joinability are plausible when relevant
- environment, disk, output path, write permissions, expected artifacts, and success/failure criteria are clear enough

Safe repair may include local folders/environments, open-source packages, paths, parsers, open-data retries, metadata regeneration, script patches, and reruns. Ask before large downloads, overwrites, system-wide installs, paid/API/account actions, private uploads, public release, or major claim changes.

Run defensible methods for the data type. Preserve scripts, parameters, logs, versions, QC tables, processed tables, statistics, and plot-ready/source tables. If a result is unexpected or claim-changing, check labels, sample identity, batch/confounding, parameters, sample size, intermediate tables, and code before interpreting.

## Review And Mainline

Use adversarial or independent review when results are claim-changing, multi-dataset, external-validation, benchmark, surprising, or manuscript-facing. Skip formal review for narrow deterministic work when it adds cost without reliability.

Formal mainline checkpoints are required only for claim-relevant units: independent datasets, key validation, direction-changing results, external evidence, stop/pivot decisions, or outputs following a topic-selection handoff. QC, format conversion, environment repair, fixed reruns, and figure cleanup may be batch-summarized.

## Figures

If figures are not requested, do not make them; preserve plot-ready tables when useful.

Analysis figures should be real-data, statistically correct, readable, and reproducible. Submission-candidate figures additionally need source data, final statistics, high-resolution output, internal-trace cleanup, and visual inspection. Schematic tools are for schematics only, not evidence plots.

## Claim Labels

Use conclusion labels only where they matter: observed, supports, suggests, requires wet-lab validation, not supported, contradictory, not applicable, incomplete evidence, or partial-file result. The weakest validated evidence layer defines the maximum claim. State forbidden claims when risk is high.

## Artifacts And Handoff

Scale artifacts by risk:

- low risk: command/script record, output, basic verification
- medium risk: add input manifest, QC/parameter notes, processed/statistics tables
- high risk or manuscript-facing: add alignment status, source tables, claim boundary, adversarial review, result index

Final handoff should be concise: what was executed, inputs/sources, output directory, key results, QC status, alignment status when applicable, claim boundary update, go/hold/pivot/stop status, remaining risks, and next action.
