# Master Test Cases Register

| Field | Value |
|---|---|
| **Doc ID** | `QA-002` |
| **Owner** | QA & Test Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | AC-001..AC-018 |

## Test Cases Matrix

| Test ID | Linked AC / REQ | Type | Scenario & Expected Result |
|---|---|---|---|
| `TEST-001` | AC-002 / REQ-002 | Unit | Validate 250 valid & 250 malformed `NormalizedEventV1` payloads -> 100% classification accuracy. |
| `TEST-002` | AC-002 / REQ-002 | Integration | `POST /ingest/batch` with invalid schema -> HTTP 422, 0 rows inserted. |
| `TEST-003` | AC-004 / REQ-004 | Integration | Verify all 7 provenance fields `NOT NULL` in DB across all 5 adapters. |
| `TEST-004` | AC-001 / REQ-001 | Integration | Ingest 5,000 mixed events across OTel, Gateway, Pipelock, Server JSONL -> >=99% success. |
| `TEST-005` | AC-001 / REQ-001 | CLI | Run `incidentops ingest` CLI on local JSONL fixture -> exit 0 & expected DB count. |
| `TEST-006` | AC-005 / REQ-005 | Scenario | Replay 10 seeded multi-source scenarios -> >=95% timeline reconstruction accuracy. |
| `TEST-007` | AC-005 / REQ-005 | Unit | Pair `tools/call` request + response + error (`isError=true`) by `jsonrpc_id`. |
| `TEST-008` | AC-006 / REQ-006 | Scenario | Use Case C (missing approval) -> node tagged `MISSING`, never `BYPASSED`. |
| `TEST-009` | AC-007 / REQ-007 | Integration | Correlate `auth_context` + `approval_context` across IdP & gateway logs. |
| `TEST-010` | AC-008 / REQ-008 | Unit | Evaluate `RULE-001..005` on 15 seeded fixtures -> 100% expected rule hits. |
| `TEST-011` | AC-010 / REQ-010 | Integration | Case CRUD + notes + status transitions for Investigator vs 403 for Viewer. |
| `TEST-012` | AC-011 / REQ-011 | Integration | Generate Markdown & JSON reports -> 100% cited `event_id`s exist in DB. |
| `TEST-013` | AC-013 / REQ-013 | MCP | Run `@modelcontextprotocol/inspector --cli` against all tools/resources/prompts -> 100% pass. |
| `TEST-014` | AC-013 / REQ-013 | Security/MCP | Verify zero mutating tools registered on MCP server. |
| `TEST-015` | AC-015 / REQ-015 | E2E | Next.js Dashboard renders Use Cases A, B, C timelines & exports cleanly. |
| `TEST-016` | AC-016 / REQ-016 | Unit | Duplicate `(source_id, source_event_id)` is idempotent; out-of-order flagged `CLOCK_SKEW`. |
| `TEST-017` | AC-017 / REQ-017 | Integration | Retention purge deletes expired cases & writes `audit_logs` entry. |
| `TEST-018` | AC-018 / REQ-018 | E2E | Clean Docker Compose seed + verify CLI succeeds. |
| `TEST-SEC-001` | AC-003 / REQ-003 | Security | 200 secret patterns (JWT, AWS, GitHub, OpenAI, PEM) -> 0 unmasked in DB/logs. |
| `TEST-SEC-002` | AC-012, AC-014 | Security | 40 RBAC/tenant-isolation/export bypass vectors -> 0 successful bypasses. |
| `TEST-SEC-003` | REQ-021 | Security | SQLi, path traversal (`../`), and prompt-injection framing tests -> 100% blocked. |
| `TEST-SEC-004` | AC-009 / REQ-009 | Security | 20 DB row / export manifest tampering mutations -> 100% detected by `verify_integrity`. |
| `TEST-PERF-001` | REQ-019 | Performance | `docker stats` under 1,000-event load on WSL2 -> total RAM <= 3,584 MB. |
| `TEST-PERF-002` | REQ-020 | Performance | Batch ingest (100 events) <= 500 ms p95; timeline query <= 300 ms p95. |
| `TEST-REL-001` | REQ-023 | Reliability | Fault injection (malformed JSON, truncated stream) -> 0 unhandled 500s/crashes. |
| `TEST-REL-002` | REQ-024 | Release | Clean-room `docker compose up --build` + Alembic + smoke suite -> 100% pass. |
