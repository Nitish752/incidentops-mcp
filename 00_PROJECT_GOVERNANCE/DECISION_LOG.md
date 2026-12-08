# Project Decision Log

| Field | Value |
|---|---|
| **Doc ID** | `GOV-003` |
| **Owner** | Principal Software Architect |
| **Status** | Active |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ADR-001..ADR-008 |

## Approved & Proposed Decisions

| Decision ID | Date | Topic | Decision | Status | Owner | Reference |
|---|---|---|---|---|---|---|
| DEC-001 | 2026-12-08 | Primary Backend Stack | Python 3.12 + FastAPI + SQLAlchemy 2.0 + Alembic | Proposed (Gate 3) | Principal Architect | ADR-001 |
| DEC-002 | 2026-12-08 | Database | PostgreSQL 16 with JSONB & GIN indexes (no Elasticsearch/Kafka in MVP) | Proposed (Gate 3) | Database Architect | ADR-002 |
| DEC-003 | 2026-12-08 | Frontend Stack | Next.js (App Router) + TypeScript + Tailwind CSS | Proposed (Gate 3) | Frontend/UI Lead | ADR-003 |
| DEC-004 | 2026-12-08 | MCP SDK Pinning | Official MCP Python SDK `mcp>=1.2,<2.0` behind internal adapter (avoid v2 alpha instability) | Proposed (Gate 3) | Senior MCP Engineer | ADR-004 |
| DEC-005 | 2026-12-08 | Evidence Integrity | Per-investigation SHA-256 hash chain over canonical JSON; explicitly documented as tamper-evidence, NOT non-repudiation | Proposed (Gate 3) | AppSec Architect | ADR-005 |
| DEC-006 | 2026-12-08 | Payload Privacy Default | Store tool argument/response SHA-256 digests + metadata by default; opt-in redacted snippet mode | Proposed (Gate 3) | AppSec Architect | ADR-006 |
| DEC-007 | 2026-12-08 | License | Apache-2.0 (pending dependency license audit in PHASE-00) | Proposed (Gate 0) | Release Manager | LICENSE |
| DEC-008 | 2026-12-08 | Optional LLM Boundary | MVP 100% functional without LLM; no LLM in authz, redaction, or evidence verification | Approved Baseline | Principal Architect | ADR-007 |
