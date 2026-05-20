---
name: mainline-convergence
description: Dataset-driven research mainline convergence controller. Use when the user wants topic selection and real validation to run as one loop until a defensible mainline, dry-validated wet-lab plan, hard-boundary continuation point, or project-level archive is reached.
---

# Mainline Convergence

Use this controller when the user wants more than a candidate list: run dataset discovery, topic selection, validation, rescue, pivot, and execution decisions as one evidence-driven loop.

This controller orchestrates:

- `topic-selection`
- `analysis-execution`

It does not replace those skills. It decides when to call them and prevents local branch outcomes from being mistaken for project completion.

## Invocation Compliance Contract

When this skill is explicitly invoked, the agent must follow this workflow.

- Load the relevant skill instructions when the environment allows it.
- State briefly that the controller was loaded.
- Use controller statuses instead of generic research advice.
- Do not skip mandatory decision-relevant analysis, child-skill routing, or terminal-state checks.
- If a required gate cannot be executed, lower the status and state the compliance boundary.
- Do not present metadata review, a handoff, local `Stop`/`Hold`/`Pivot`, or support-layer evidence as project-level completion.

If the controller was triggered but the workflow was not executed, mark the result:

```text
NON-COMPLIANT: skill invoked but workflow not executed
```

## Core Goal

Find a defensible research mainline from usable datasets by cycling through:

1. current evidence and data-asset inventory
2. dataset-driven topic selection or rescue/pivot
3. minimal decisive execution or validation
4. mainline status update
5. next branch decision

The topic remains fluid. Existing assumptions, titles, and preferred stories are not protected if the data point elsewhere.

## Decision-Relevant Empirical Analysis Obligation

Topic selection and mainline convergence are not database cataloging. Search and analysis have no fixed order.

At each cycle, ask:

- What evidence would most change the mainline decision right now?
- Can that evidence be obtained from current open/local data at reasonable cost?
- Would the result change Go/Narrow/Pivot/Hold/Stop, mainline naming, claim boundary, evidence grade, next search direction, or wet-lab design?

If yes, execute the analysis or invoke `analysis-execution` before calling a branch strong, complete, or dry-validated. Do not give a strong mainline, `Validated Go`, or project-level completion from database descriptions, paper abstracts, metadata, manifests, or dataset cards alone when decisive analysis is feasible.

This is not a requirement to run every possible analysis. Mandatory means decision-relevant, currently feasible, and cost-reasonable. Decorative analyses should not be run by default.

Use this ladder:

- `Probe`: real small-scope file/slice analysis with QC. It can justify Continue, Narrow, Pivot, or Hold. It normally cannot justify final Stop unless it proves an unrecoverable hard defect such as no usable data, no endpoint, unreadable core files, unjoinable labels, identity substitution, or non-applicable data layer.
- `Decisive`: decision-changing analysis with appropriate statistics, QC, and reproducible outputs. Required before upgrading a branch to strong candidate status when the data are available.
- `Claim`: claim-level execution used for final support/rejection, manuscript-facing claims, `Validated Go`, dry validation, final Stop, or strong-mainline completion.
- `Decorative`: analysis or figure that improves presentation but does not change the decision. Skip by default.

Publication-grade at this stage means publication-grade error prevention: real input files, real parsing, QC, appropriate methods, reproducible traces, and bounded claims. It does not mean full figure sets, long reports, large supplementary tables, or complex models unless those are decision-changing.

Default low-to-moderate-cost actions include local file reading, representative slice reading, core matrix dimension checks, sample/label join checks, basic differential/pathway/score/correlation/spatial-enrichment checks, transcript identity audit, and dependency or drug-sensitivity direction checks. Do not skip these by citing vague cost concerns.

Ask before controlled/application-only/paid data, expected downloads above roughly 10-20GB, runtime above roughly 2 hours, GPU/cloud/paid services, system-wide installs, irreversible overwrite/delete/migration, public release, project-level permanent archive, wet-lab purchase/order/send-out, or writing exploratory results into manuscript-facing public materials.

## Completion Contract

The run may stop only at a project-level terminal state:

- `Strong mainline found`: a defensible mainline reaches the required evidence grade and has a minimal next execution plan.
- `Dry-validated / wet-lab pending`: dry data are strong enough, at least one decisive analysis passed, major confounders were checked, and the remaining wet-lab or perturbation bridge is specific and decision-changing.
- `Continue next`: the next step hits a hard boundary requiring user input.
- `Project-level archive`: after bounded rescue/pivot/horizontal search, no branch has a data-native route to a strong mainline under the current scope and budget.

These are not terminal states by themselves:

- one branch becomes `Stop`, `Hold`, `Pivot`, `Park`, or support-layer only
- one dataset cannot support the original claim
- one analysis narrows the branch
- one old mechanism axis is frozen
- a handoff contract is produced
- `Go-to-validation` is reached

If the final answer stops after only database search, dataset cards, metadata inspection, a handoff, route-local narrowing, or support-layer evidence while a decision-relevant analysis was feasible, mark:

```text
Incomplete controller loop
```

`Go-to-validation` is not a project terminal state or a completed strong mainline. Under controller preauthorization, it must become an execution contract and continue into `analysis-execution` unless a hard boundary is hit.

## Controller Loop

Maintain a compact internal state ledger:

- active branch and parent branch
- claim atom and evidence grade
- datasets inspected or analyzed
- driver source, hard data structure, endpoint, and claim level
- current status and status scope
- reusable assets and dead assets
- failure reason and do-not-repeat notes
- next minimal check

Use `topic-selection` for dataset-first ideation, rescue/pivot, collision review, opportunity narrowing, and execution contracts.

Use `analysis-execution` for file checks, environment repair, QC, scripts, statistics, decision-relevant analyses, and claim-level validation.

Do not run decorative analyses before decisive feasibility or claim checks.

## Stop / Hold Continuation

When a route becomes `Stop` or `Hold`, the current claim may die, but analyzed data assets should not be wasted.

Choose among:

- vertical rescue: narrow the route, lower claim level, change endpoint, or add a real bridge
- horizontal restart: search for an equal-level new mainline while carrying reusable assets and failure boundaries
- lateral question shift: keep data assets but ask a more natural question
- mechanism bridge: step back to a mechanistic or state-level intermediate
- asset downgrade: combine mid-strength assets only if they answer a clear scientific question

Do not rescue a route only by re-slicing the same data, changing thresholds, swapping models, or changing wording.

Archive or restart after two consecutive branches fail for the same failure class with no new independent evidence. Do not keep narrowing a weak route when an equal-level restart is more promising.

## Subagent / Independent Review

Use independent review when it can materially improve the decision. It is mandatory by default for:

- strong mainline selection
- final Stop/Hold/Pivot
- major renaming or claim-level changes
- novelty/collision review
- high-risk methods or surprising results
- wet-lab design
- final controller status

Each reviewer should return compact decision drivers:

- role
- verdict: Go / Narrow / Pivot / Hold / Stop
- up to three key evidence points
- unforgivable flaw: yes/no
- minimum next action that would change the decision

Adversarial review is a prosecutor, not a judge. The main agent owns final judgment.

## Output Contract

Use two layers:

Internal evidence layer:

- scripts or command records
- logs or equivalent execution trace
- core result tables
- QC or claim-boundary tables
- compact manifests or state ledgers

User-facing layer:

- concise oral-style explanation
- status first
- core data only
- what can and cannot be claimed
- next one to three actions

Do not create narrative reports, long audit memos, full matrix dumps, or polished handoff documents unless explicitly requested.

Every decision-relevant analysis must preserve at least a script/command record, log or equivalent execution trace, one core result table, and one QC/claim-boundary table where feasible. Do not create a narrative report file to satisfy this requirement.

## Final Compliance Check

Before the final answer, internally check:

1. Was the invoked skill loaded and followed?
2. Is the reported status a real controller status rather than packaging?
3. Is any feasible decision-relevant analysis still unrun?
4. Was metadata, a paper summary, repository page, or dataset card treated as validation?
5. Did the run stop at a handoff, route-local Stop/Hold/Pivot, or support-layer result while continuation was required?

If any answer exposes a gap, downgrade to `Incomplete controller loop`, `Incomplete validation`, or `Non-compliant claim`. Do not call the run completed.

### Regression Example: Partial Analysis Mistaken As Completion

If the controller performs one correct decision-relevant analysis, that analysis is a decision node, not a terminal state.

Failure pattern:

- A feature identity audit correctly shows that an unannotated transcript overlaps a named gene on the opposite strand.
- The route is correctly renamed as an antisense or locus-level feature.
- The agent then says the next step is expression, spatial, source-data, or wet-lab validation and stops.

This is non-compliant when the controller is active. The agent must continue feasible identity, source-data, expression, spatial, model, dependency, drug, or other decision-relevant checks; decide whether the renamed branch reaches an allowed controller state; and if not, rescue, shift, bridge, downgrade, or restart.

Stopping after a correct but partial analysis must be labeled `Incomplete controller loop`, not completed.

## Non-Negotiables

- Do not fake completion.
- Do not claim a strong mainline without a dataset basis and a decisive validation path.
- Do not turn missing or unsuitable data into a negative result.
- Do not let adversarial tone substitute for evidence.
- Do not turn a failed route into a positive story without new independent evidence or a real bridge.
- Do not generate long reports or full tables by default.
