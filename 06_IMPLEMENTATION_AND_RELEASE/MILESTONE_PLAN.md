# Milestone Plan

| Field | Value |
|---|---|
| **Doc ID** | `REL-002` |
| **Owner** | Engineering Program Manager |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | MS-001..MS-022 |

## Milestones (22 Total: 2 per Phase)

| Milestone | Phase | Title | Linked Tasks | Checkpoint / Release Type | Exit Criteria |
|---|---|---|---|---|---|
| `MS-001` | PHASE-00 | Git Repo, Tooling & CI Skeleton | TASK-001, TASK-002 | Dev Checkpoint | Ruff, Pytest, GitHub Actions green |
| `MS-002` | PHASE-00 | Lean Docker Compose Stack | TASK-003, TASK-004 | Release `v0.0.1-dev` | All 4 containers up <= 3.5 GB RAM |
| `MS-003` | PHASE-01 | Normalized Event Contract v1.0 | TASK-010, TASK-011, TASK-012 | Dev Checkpoint | 100% schema unit tests pass |
| `MS-004` | PHASE-01 | PostgreSQL Schema & Alembic Migrations | TASK-013 | Release `v0.0.2-dev` | Up/down migrations + provenance constraints |
| `MS-005` | PHASE-02 | Pre-Persistence Redactor + Native/OTel Adapters | TASK-041, TASK-020, TASK-021 | Dev Checkpoint | 100% secret redaction on corpus |
| `MS-006` | PHASE-02 | Gateway, Pipelock, IdP Adapters & Batch API/CLI | TASK-022, TASK-023, TASK-024 | Release `v0.0.3-dev` | >=99% ingest success on 5,000 events |
| `MS-007` | PHASE-03 | Session Grouping & Tool Call Pairing | TASK-030, TASK-031 | Dev Checkpoint | >=95% reconstruction on seeded scenarios |
| `MS-008` | PHASE-03 | Epistemic Tagging & Approval/Auth Linking | TASK-032, TASK-033 | Release `v0.0.4-dev` | Missing approvals tagged `MISSING` |
| `MS-009` | PHASE-04 | RBAC, Tenant Isolation & Audit Logging | TASK-040, TASK-043 | Dev Checkpoint | 0/40 RBAC bypasses |
| `MS-010` | PHASE-04 | Hash-Chain Integrity & Retention Purge | TASK-042, TASK-044 | Release `v0.0.5-dev` | 20/20 tampering mutations detected |
| `MS-011` | PHASE-05 | YAML Suspicious-Pattern Rule Engine | TASK-050, TASK-051, TASK-052 | Dev Checkpoint | 100% detection on 15 seeded fixtures |
| `MS-012` | PHASE-05 | Investigation Case & Notes Service | TASK-053 | Release `v0.0.6-dev` | Case CRUD + RBAC verified |
| `MS-013` | PHASE-06 | Read-Only MCP Server & Tools | TASK-060, TASK-061 | Dev Checkpoint | 5 read-only tools pass SDK tests |
| `MS-014` | PHASE-06 | MCP Resources, Prompts & Inspector Gate | TASK-062, TASK-063 | Release `v0.0.7-dev` | 100% MCP Inspector CLI pass |
| `MS-015` | PHASE-07 | Next.js Timeline & Provenance UI | TASK-070, TASK-071 | Dev Checkpoint | Use Cases A, B, C render in browser |
| `MS-016` | PHASE-07 | Forensic Report Generator & ZIP Export | TASK-072, TASK-073 | Release `v0.0.8-dev` | Audited ZIP + SHA-256 manifest |
| `MS-017` | PHASE-08 | E2E Scenario Suite & CLI Seeder | TASK-080, TASK-081 | Dev Checkpoint | Clean-room seeded scenarios pass |
| `MS-018` | PHASE-08 | Performance & Fault-Injection Benchmarks | TASK-082, TASK-083 | Release `v0.0.9-dev` | RAM <=3.5 GB, p95 latency met |
| `MS-019` | PHASE-09 | Container & Supply-Chain Hardening | TASK-090, TASK-091 | Dev Checkpoint | 0 Critical/High CVEs |
| `MS-020` | PHASE-09 | Release Candidate Verification | TASK-092 | Release `v0.1.0-rc1` | Full regression + security gate PASS |
| `MS-021` | PHASE-10 | OSS Docs, License Audit & Quickstart | TASK-093, TASK-094 | Dev Checkpoint | Apache-2.0 verified; clean clone works |
| `MS-022` | PHASE-10 | Public v0.1.0 Release & Tag | TASK-095 | Release `v0.1.0` | Signed tag, release notes, evidence archived |
