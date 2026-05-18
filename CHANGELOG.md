# Changelog

## 0.1.3 - 2026-05-18

- Updated `analysis-execution` to use risk-adaptive `Discovery`, `Exploratory`, and `Claim` modes.
- Clarified that alignment does not block data reconnaissance or sandbox analysis, but does block claim-level interpretation.
- Added early-stop language for non-applicable or incomplete datasets without treating them as negative results.

## 0.1.2 - 2026-05-18

- Compressed `analysis-execution` to reduce context cost while preserving alignment, QC, repair, execution, and claim-boundary gates.

## 0.1.1 - 2026-05-18

- Added an adaptive paper-data-claim alignment gate to `analysis-execution`.
- Added explicit distinction between `INCOMPLETE_EVIDENCE`, `NOT_APPLICABLE`, `PARTIAL_FILE_ANALYSIS`, and `NEGATIVE_RESULT`.
- Clarified that incomplete data or mismatched datasets must not be described as negative results.

## 0.1.0 - 2026-05-17

Initial public release.

- Added `topic-selection` skill for dataset-driven research opportunity triage.
- Added `analysis-execution` skill for reproducible file-level execution and QC.
- Added reference contracts for evidence levels, red-team review, collision review, and execution handoff.
- Added templates for dataset cards, opportunity cards, evidence matrices, execution contracts, QC checklists, and final handoff reports.
- Added OpenClaw and Hermes runner profiles.
