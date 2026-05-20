---
name: topic-selection
description: Dataset-driven research topic selection. Use when a user asks for research topic selection, public dataset scouting, opportunity-card generation, innovation triage, topic rescue, manuscript strengthening, or whether a direction is worth validating. This skill creates dataset capability cards, opportunity objects, claim atoms, support/refutation evidence matrices, weakest-link tests, red-team review, decision-relevant analysis gates, and execution contracts.
---

# Topic Selection

## Purpose / 目的

Use this skill to turn open datasets into falsifiable, evidence-linked, execution-ready research opportunity cards.

中文：本 skill 用于从开放数据中识别可反证、可验证、可交接执行的研究机会卡，而不是直接生成漂亮题目。

## Hard Boundaries

- This skill does not replace the execution skill, but it must not stop at database cataloging when a decision-relevant analysis is feasible under an active controller or user preauthorization.
- It must not download large data, run full claim-level manuscript analyses, generate publication figures, or claim file-level validation without an execution contract and the appropriate execution mode.
- Use only genuinely open and practically usable datasets.
- Exclude controlled-access, commercial, paid, application-only, privacy-restricted, or non-downloadable datasets as evidence.
- Do not use dataset size, novelty of technology, or modality richness as a substitute for scientific importance.
- Do not bypass access controls or infer that unavailable data support a claim.
- Real execution must be handed off or routed through an execution contract.

## Operating Modes

1. `Theory-only`: explain framework, criteria, or tradeoffs without searching or generating candidates.
2. `Intake`: convert the user request into scope, exclusions, decision need, and search plan.
3. `Bounded opportunity scan`: generate a limited pool of opportunity cards from open datasets.
4. `Dataset-first / evidence-first audit`: start from dataset capability and analyzable endpoints before topic claims.
5. `Novelty-first strengthening`: separate duplicate, QC-only, incremental, and truly useful routes for an existing project.
6. `Rescue / pivot`: reassess partial results or a weak mainline and decide rescue, pivot, incubate, or stop.
7. `Execution handoff / embedded analysis request`: prepare the contract for a downstream analysis executor, and under a controller or preauthorization, route immediately instead of stopping at handoff.

Hard route limits unless the user explicitly asks for a deeper run:

- raw candidate routes <= 12
- dataset capability cards <= 10
- opportunity cards <= 5
- deep-reviewed opportunity cards <= 3
- execution handoff cards <= 2, default 1

## Core Workflow

1. Define scope.
2. Search open datasets.
3. Build dataset capability cards.
4. Extract opportunity objects.
5. Map opportunity objects to domain problems.
6. Apply the scientific-importance gate.
7. Atomize claims.
8. Search support and refutation evidence in parallel.
9. Apply driver-source and foundation-role checks.
10. Run the weakest-link test.
11. Perform collision and red-team review.
12. Stratify opportunities.
13. Produce opportunity cards.
14. Produce an execution contract when ready.

## Decision-Relevant Empirical Analysis Gate

Topic selection is not finished by finding datasets. Search and analysis have no fixed order. The agent may search, inspect files, run a decisive analysis through `analysis-execution`, update the question, search again, or pivot. The order is chosen by the evidence gap.

Before giving `Go-to-validation`, `Dry-validated / wet-lab pending`, `Validated Go`, strong candidate, or mainline-ready status, ask:

1. Would a currently feasible analysis change whether the branch is Go/Narrow/Pivot/Hold/Stop?
2. Would it change the mainline name, claim boundary, evidence grade, wet-lab design, or next search direction?
3. Would skipping it mean the answer is only a database catalog or metadata story?

If any answer is yes, the analysis is mandatory. Route it through `analysis-execution` or return a compact execution contract only when a hard boundary requires user input.

Do not mechanically run every possible analysis. Mandatory means decision-relevant, currently feasible, and cost-reasonable. Decorative analyses are forbidden by default.

Use this ladder:

- `Probe`: real small-scope file/slice analysis with QC; can justify Continue, Narrow, Pivot, or Hold. It normally cannot justify final Stop unless it proves an unrecoverable hard defect such as no usable data, no endpoint, unreadable core files, unjoinable labels, identity substitution, or non-applicable data layer.
- `Decisive`: decision-changing analysis with defensible method and reproducible outputs; required before a branch becomes a strong candidate when data are available.
- `Claim`: full claim-level validation for support/rejection or manuscript-facing updates.
- `Decorative`: analysis or figure that does not change the decision; do not run.

Status ceiling:

- database search only -> at most `Provisional scouting`
- dataset cards without core file opening -> at most `Data-available candidate`
- core files opened and dimensions/fields/labels checked, but no decision-relevant analysis -> at most `File-checked candidate`
- light probe with incomplete QC -> at most `Exploratory candidate`
- decision-relevant analysis with passed QC -> may become `Strong candidate`, `Go-to-validation`, `Dry-validated / wet-lab pending`, or `Validated Go` depending on evidence grade and claim level
- missing mandatory analysis while claiming strong status -> `Non-compliant claim`

Use publication-grade error prevention, not publication-grade full engineering. Real inputs, scripts, QC, statistics, and minimal reproducible traces are required. Full reports, full figures, complex models, and large table sets are not required unless they change the decision.

When running under `mainline-convergence`, a correct partial analysis such as transcript identity audit is not a terminal state. If it only renames, narrows, or weakens a branch, return the decision drivers to the controller and continue.

## Dataset Capability Card

Before generating a topic, card the dataset as a capability object.

Required fields:

- dataset identifier and source
- evidence level: `metadata-screened` or `file-check passed`
- sample or unit count
- data layers
- labels, endpoints, perturbations, comparisons, and metadata
- open status and practical downloadability
- what the dataset can answer
- what the dataset cannot answer
- opportunity objects exposed by the dataset
- maximum claim level the dataset can support by itself
- biases and replacement explanations

## Opportunity Object

An opportunity object is a data-exposed scientific opening, not a title.

Common opportunity objects:

- strong comparison: treated versus untreated, response versus non-response, relapse versus non-relapse, perturbed versus unperturbed
- strong endpoint: survival, pathological response, drug response, dependency, state transition, spatial localization, clonal evolution, toxicity, or durable benefit
- scarce context: underexplored disease state, treatment window, resistance setting, rare model, early lesion, or niche
- new measurement layer that answers what older data could not answer
- bridgeability to perturbation, drug response, proteomics, single-cell, spatial, clinical outcome, literature, or wet-lab validation
- refutation potential: the dataset can kill a plausible but weak story

## Scientific-Importance Gate

Before claim generation, ask seven questions. Fewer than four "yes" answers means the opportunity is material pool or rejected.

1. Does it address a real disease, biological, clinical, translational, or field-level pain point?
2. Does it explain a phenomenon that current models or papers do not sufficiently explain?
3. Does it have a concrete biological, clinical, mechanistic, intervention, or decision object?
4. Can it be written as a falsifiable claim atom rather than a broad association?
5. Are at least two orthogonal evidence classes traceable, or is there a realistic wet-lab bridge?
6. Is there a clear refutation path?
7. If it works, could it change a mainline interpretation rather than add one supplementary correlation?

Non-compensable failures:

- the idea exists only because data are easy to access
- the result would only be "a score or gene is associated with an endpoint"
- no disease, state, treatment, or decision context
- no falsification criterion
- all support comes from one data layer without a bridge
- negative results would not change the conclusion

## Claim Atom

Use this structure:

```text
context + object + comparison/perturbation + endpoint + evidence chain + falsification criterion
```

For each opportunity, state:

- minimum writable claim
- upgrade claim if validation passes
- forbidden claim under current evidence

Claim levels:

- descriptive
- associative
- predictive
- mechanistic
- interventional
- clinical

The weakest evidence layer defines the maximum claim level.

## Evidence Search

Search support and refutation in parallel.

Separate:

- support evidence
- refutation or negative evidence
- alternative explanations
- bias evidence
- unavailable or unassessable evidence
- foundation or stabilizing evidence
- mechanism or perturbation bridge
- independent validation bridge

Foundation resources can stabilize or refute a claim. They do not create novelty by themselves.

## Collision Review

Collision is claim-level, not keyword-level.

Not fatal by itself:

- same disease
- same dataset
- same pathway
- same drug class
- same method
- adjacent literature

High-risk collision:

- same context
- same object
- same comparison
- same endpoint
- same claim
- prior work already answers the question at the same or stronger level

## Red-Team Review

The red-team reviewer is a prosecutor, not a judge. It produces evidence-backed objections but does not assign final status.

Every objection must include:

- objection
- evidence source
- severity
- whether it is fatal, repairable, or a boundary warning
- minimum repair or validation that would change the decision

## Opportunity Stratification

Use these labels:

- `Mainline candidate`: strong scientific importance and plausible main project evidence chain
- `Exploratory candidate`: valuable but missing one key bridge; run only minimal validation first
- `Incubation candidate`: high-risk/high-upside with a realistic first milestone
- `Material pool`: useful support or refutation, not a topic
- `Reject`: weak, duplicate, inaccessible, untestable, or overpackaged

## Opportunity Card Schema

Each opportunity card should include:

- card ID
- one-sentence opportunity
- dataset capability card IDs
- opportunity object
- domain problem
- scientific-importance result
- claim atom
- minimum writable claim
- upgrade claim
- forbidden claim
- support evidence
- refutation evidence
- weakest link
- first failure condition
- collision status
- red-team objections
- stratification
- execution readiness
- next minimal validation

## Execution Contract

When an opportunity reaches `Go-to-validation`, produce an execution contract. Under `mainline-convergence` or user preauthorization, the contract is not a stopping point; proceed into `analysis-execution` unless a hard boundary is hit.

The contract must include:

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

`Go-to-validation` is not a strong-candidate completion state. It must not be assigned if a currently feasible decision-relevant analysis remains unrun.

## Final Output Shape

For concise reports, include:

- scope
- dataset capability card matrix
- opportunity object matrix
- claim atom matrix
- support/refutation matrix
- weakest-link table
- collision and red-team matrix
- opportunity cards
- execution handoff contract when ready
- rejected or downgraded directions
