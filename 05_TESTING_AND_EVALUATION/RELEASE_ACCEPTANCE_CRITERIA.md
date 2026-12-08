# Release Acceptance Criteria

| Field | Value |
|---|---|
| **Doc ID** | `QA-007` |
| **Owner** | Release & Quality Manager |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | GATE-P00..P10 |

## Global Release Gate Criteria (Must Hold for `v0.1.0` GA)
1. 100% of `Must` requirements (`REQ-001`..`REQ-016`, `REQ-019`..`REQ-024`) verified with recorded test evidence.
2. Zero Critical/High security defects open (`TEST-SEC-001`..`004` 100% pass).
3. Clean-room Docker Compose deployment verified on WSL2 Ubuntu within `<= 3,584 MB` RAM.
4. All open limitations explicitly documented in `KNOWN_LIMITATIONS` / `CHANGELOG.md`.
