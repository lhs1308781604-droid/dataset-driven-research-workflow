---
name: analysis-execution
description: Evidence-based scientific analysis execution. Use when a user asks to execute, validate, run, reproduce, or complete a research analysis. The skill chooses a risk-adaptive mode, aligns paper/data/claims for new public datasets, validates files and metadata, repairs safe blockers, runs reproducible analyses, performs QC, updates claim boundaries, and returns a concise handoff.
---

# Analysis Execution

Execute real research analyses with reproducible artifacts and bounded claims. Use the lightest workflow that protects quality.

## Invocation Compliance Contract

When this skill is explicitly invoked by the user or invoked by a parent skill, the agent must follow this workflow.

- Load the relevant skill instructions when the environment allows it.
- State briefly that the skill was loaded and name the selected mode.
- Do not answer from general intuition when the requested status depends on this workflow.
- If a required gate cannot be executed, lower the status and state the compliance boundary.
- Do not present completion, support/rejection, pivot/stop, dry validation, or mainline impact if the required gates were not followed.

If the skill was triggered but the workflow was not executed, mark:

```text
NON-COMPLIANT: skill invoked but workflow not executed
```

## Operating Modes

- `Discovery mode`: locate/download/open files, inventory metadata, run QC, and perform light probes. No biological or claim-level conclusion.
- `Exploratory mode`: run sandbox statistics or small models to test feasibility. It may update controller-level branch status such as Continue, Narrow, Pivot, or Hold when the result is decision-relevant, but it cannot produce manuscript-level support/rejection or final claim closure.
- `Claim mode`: required before final scientific support/rejection, contradiction, final Stop based on biological/statistical evidence, project-level archive, `Strong mainline found`, `Dry-validated / wet-lab pending`, `Validated Go`, manuscript updates, or final mainline-changing claims. Requires sufficient alignment, QC, statistical fit, and review.

Fast path: for trivial checks, field dictionaries, file listings, table filters, deterministic bug fixes, or fixed reruns, do the work, verify output, and avoid full workflow ceremony.

## Topic-Selection Embedded Analysis Mode

When invoked by `topic-selection` or `mainline-convergence`, analysis may be part of topic selection itself. The goal is to decide whether data can shape, support, rename, narrow, rescue, pivot, or kill a mainline.

In this mode, execute decision-relevant analyses that are currently feasible and cost-reasonable. Do not stop at metadata, paper summaries, or dataset descriptions when a real analysis could change:

- Go/Narrow/Pivot/Hold/Stop
- mainline name or biological object
- claim boundary or evidence grade
- wet-lab design
- next dataset search direction

This is not a license to run everything. Choose the smallest real analysis with the highest decision value.

Use this ladder:

- `Probe`: small but real data/slice/file analysis with QC. Useful for feasibility, Continue, Narrow, Pivot, or Hold. It normally cannot produce final Stop unless it proves an unrecoverable hard defect such as no usable data, no endpoint, unreadable core files, unjoinable labels, identity substitution, or non-applicable data layer.
- `Decisive`: the main decision-changing analysis for the current branch. Required before returning strong-candidate or dry-validated judgments when data are available.
- `Claim`: full claim-level analysis used for support/rejection/mainline or manuscript decisions.
- `Decorative`: no decision value; skip by default.

Publication-grade in this mode means publication-grade error prevention:

- real input files are opened and parsed
- sample/unit counts, labels, endpoint, joinability, missingness, duplicates, and statistical unit are checked
- methods are defensible for the data type
- scripts, logs, and core outputs are preserved
- negative or contradictory results are preserved
- no threshold shopping, sample dropping, or positive-only story selection

It does not mean full figure sets, long reports, full supplementary tables, complex prediction models, or polished manuscript assets unless they are needed for the decision.

Default low-to-moderate-cost actions include local file reading, representative slice reading, core matrix dimension checks, sample/label join checks, basic differential/pathway/score/correlation/spatial-enrichment checks, transcript identity audit, and dependency or drug-sensitivity direction checks. Do not skip these by citing vague cost concerns.

Ask before expected downloads above roughly 10-20GB, runtime above roughly 2 hours, GPU/cloud/paid services, system-wide installs, controlled/paid/application-only data, irreversible file operations, public release, wet-lab ordering, or manuscript-facing updates.

### Data-Layer Minimums For Decision Analyses

Expression: verify sample labels, grouping, batch, normalization, gene mapping, missingness, and run the differential, pathway, signature, covariate, or stratified analysis that directly answers the current decision.

Single-cell: verify donor/sample count, cell count, cell-type annotation, QC, batch, and target population. Use donor/sample-level or pseudobulk logic for claim-changing comparisons; do not let per-cell P values stand in for patient/sample evidence.

Spatial: verify coordinates, tissue regions, spot/cell definition, segmentation/ROI quality, and sample count. If claiming a spatial niche, run the decision-relevant localization, region enrichment, neighborhood, co-localization, or permutation-style check.

Perturbation: verify control, dose, time, replicate, batch, and perturbation effect. A perturbation signature is not efficacy or mechanism unless connected to dependency, drug response, functional data, or another hard bridge.

Drug/dependency: verify lineage, effect direction, copy number, pan-essentiality, expression confounding, and target annotation before calling a vulnerability.

Clinical endpoint: separate prognosis from treatment predictivity. Check treatment arm, sample size, event count, endpoint definition, covariates, and whether a treatment interaction is testable.

Multi-omics: verify paired samples, systematic missingness, ID mapping, and whether the claimed layer adds incremental or orthogonal value beyond the base layer.

lncRNA/cuTAR/uTAR or locus features: run transcript identity checks before gene-level naming, mechanism, or perturbation design.

Virtual perturbation or AI model: require baseline comparison, leakage checks, held-out validation, negative controls, and external benchmark before upgrading beyond hypothesis/ranking.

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

Do not claim a decision-relevant analysis is completed if no script/command record, log or equivalent execution trace, core result table, and QC/claim-boundary evidence are preserved where feasible.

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
