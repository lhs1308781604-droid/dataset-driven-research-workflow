# Red-Team Review

Red-team review stress-tests claims. It is not a final judge.

## Review Targets

- inaccessible or weak datasets
- missing endpoints or labels
- direct same-claim collision
- overclaiming
- confounding
- batch effects
- small sample sizes
- unsupported mechanism or clinical claims
- weak reproducibility

## Severity

- `R0`: no actionable issue
- `R1`: wording or boundary note
- `R2`: caution requiring limitation or sensitivity check
- `R3`: repairable gap
- `R4`: severe but testable gap
- `R5`: fatal flaw

Only fatal flaws or failed repairs should stop an opportunity.

