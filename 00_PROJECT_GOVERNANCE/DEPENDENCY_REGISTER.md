# Dependency Register

| Field | Value |
|---|---|
| **Doc ID** | `GOV-005` |
| **Owner** | Engineering Program Manager |
| **Status** | Active |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PHASE-00..PHASE-10 |

## Cross-Phase Technical Dependencies
- **DEP-001:** `PHASE-01` (Domain & DB Schema) blocks `PHASE-02` (Ingestion/Normalization).
- **DEP-002:** `PHASE-04` (Redaction & Evidence Integrity foundations) **must** be integrated into `PHASE-02` ingestion pipeline *before* any untrusted event persistence is exposed in `PHASE-06`/`PHASE-07`—specifically, secret redaction (`TASK-041`) is a hard prerequisite for `PHASE-02` acceptance (`GATE-02`).
- **DEP-003:** `PHASE-03` (Correlation & Timeline Reconstruction) blocks `PHASE-05` (Rule Detection) and `PHASE-06` (MCP Investigation Server).
- **DEP-004:** `PHASE-06` (Read-Only MCP Server) & `PHASE-07` (Dashboard) block `PHASE-08` (E2E & Performance Testing).
- **DEP-005:** Dependency license check (`pip-licenses` / `license-checker`) in `PHASE-00` blocks finalizing Apache-2.0 `LICENSE` in `PHASE-10`.
