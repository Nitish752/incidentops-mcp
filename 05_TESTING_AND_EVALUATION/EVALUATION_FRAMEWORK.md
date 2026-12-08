# Evaluation Framework

| Field | Value |
|---|---|
| **Doc ID** | `QA-004` |
| **Owner** | QA & Test Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | PRD-001, TGT-001..008 |

## Deterministic Evaluation Methodology
All 8 MVP quality targets (`TGT-001`..`TGT-008`) are evaluated deterministically against version-controlled fixtures in `tests/fixtures/scenarios/`:
- **No synthetic/inflated claims:** Evaluation scripts output raw counts (`passed/total`), exact percentages, timestamps, and commit SHAs into `artifacts/eval_report.json`.
- **Failure Policy:** Any target falling below its Tolerance triggers `FAIL` at the phase exit gate until remediated or explicitly waived by the Project Owner.
