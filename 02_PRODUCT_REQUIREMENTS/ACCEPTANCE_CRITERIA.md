# Acceptance Criteria Register

| Field | Value |
|---|---|
| **Doc ID** | `PRD-007` |
| **Owner** | QA & Test Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-001..REQ-024, TEST-001..TEST-018 |

## Acceptance Criteria

| AC ID | Linked REQ | Criterion (Testable & Objective) | Verification Method |
|---|---|---|---|
| `AC-001` | REQ-001 | Ingesting 5,000 mixed valid events across 4 adapters achieves >= 99.0% success in PostgreSQL. | `TEST-004, TEST-005` |
| `AC-002` | REQ-002 | 100% of 250 malformed payloads are rejected with HTTP 422 and zero partial DB writes. | `TEST-001, TEST-002` |
| `AC-003` | REQ-003 | 0/200 injected secret patterns appear unmasked in PostgreSQL tables or logs. | `TEST-SEC-001` |
| `AC-004` | REQ-004 | 100% of stored events contain all 7 mandatory provenance fields. | `TEST-003` |
| `AC-005` | REQ-005 | >= 95% of events in 10 seeded multi-source scenarios are grouped and paired accurately. | `TEST-006, TEST-007` |
| `AC-006` | REQ-006 | 100% of timeline nodes carry valid epistemic tags; missing approvals never say `BYPASSED`. | `TEST-008` |
| `AC-007` | REQ-007 | Auth & approval records link to matching tool calls or emit `MISSING` gap nodes. | `TEST-009` |
| `AC-008` | REQ-008 | Deterministic YAML rule engine detects 100% of seeded suspicious patterns without an LLM. | `TEST-010` |
| `AC-009` | REQ-009 | 20/20 simulated DB/export tampering mutations are detected by `verify_integrity`. | `TEST-SEC-004` |
| `AC-010` | REQ-010 | Case CRUD and status transitions succeed for Investigator/Admin and 403 for Viewer. | `TEST-011` |
| `AC-011` | REQ-011 | Generated Markdown/JSON reports cite real event IDs and preserve epistemic tags 100%. | `TEST-012` |
| `AC-012` | REQ-012 | Export endpoints enforce RBAC, write audit logs, and include SHA-256 manifest. | `TEST-SEC-002` |
| `AC-013` | REQ-013 | MCP Server exposes strictly read-only tools/resources/prompts; passes MCP Inspector CLI. | `TEST-013, TEST-014` |
| `AC-014` | REQ-014 | 0/40 RBAC/authz bypass attempts succeed across REST and MCP endpoints. | `TEST-SEC-002` |
| `AC-015` | REQ-015 | Next.js Dashboard renders Use Cases A, B, C end-to-end without console/500 errors. | `TEST-015` |
| `AC-016` | REQ-016 | Duplicate `(source_id, source_event_id)` events are idempotent; clock skew is flagged. | `TEST-016` |
| `AC-017` | REQ-017 | Retention purge deletes expired cases/events and records an immutable purge audit entry. | `TEST-017` |
| `AC-018` | REQ-018 | Clean Docker Compose stack starts <= 3.5 GB RAM on WSL2 and passes seeded scenario CLI. | `TEST-018, TEST-PERF-001` |
