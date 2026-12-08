# Project Governance

| Field | Value |
|---|---|
| **Doc ID** | `GOV-001` |
| **Owner** | Engineering Program Manager |
| **Status** | Approved |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001..EPIC-010 |

## Governance Model
- **Source of Truth:** GitHub repository (`main` branch protected; all changes via PR).
- **Authority:** Approved documentation in `01_` through `06_` governs implementation. No undocumented architecture changes or scope expansion.
- **Phase Gate Rule:** Every phase (PHASE-00 to PHASE-10) must complete the 10-step cycle: `Pre-Inspection -> Implementation -> Independent Review -> Defect Fixes -> Security Hardening -> Regression & Acceptance -> Release Prep -> Release Verification -> Exit Gate -> Handoff`.
- **Gate Statuses:** `PASS`, `PASS WITH APPROVED LIMITATIONS` (requires explicit owner sign-off), `BLOCKED`, `FAIL`.
- **Human Ownership:** The project owner approves gates, risk acceptances (with expiry dates), and release tags.
