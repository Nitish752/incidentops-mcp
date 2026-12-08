# Architecture Decision Records (ADRs)

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-002` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | DEC-001..DEC-008 |

## ADR-001: Modular Monolith in Python 3.12 + FastAPI
- **Context:** Need rapid, type-safe API development, Pydantic v2 validation, and native integration with the official MCP Python SDK on an 8 GB RAM laptop.
- **Decision:** Use Python 3.12 + FastAPI + SQLAlchemy 2.0 (async/sync) + Alembic.
- **Alternatives Rejected:** Microservices (excess RAM/complexity), Go/Rust (slower iteration with MCP Python SDK).
- **Consequences:** Single backend container (~250 MB RAM), easy Pytest testing.

## ADR-002: PostgreSQL 16 with JSONB & GIN Indexes (No Elasticsearch/Kafka)
- **Context:** Must store normalized events, flexible `source_metadata` JSON, and hash-chained records within <= 3.5 GB total stack RAM.
- **Decision:** PostgreSQL 16 single instance with JSONB columns, GIN indexes, and B-tree indexes on `(session_id, original_timestamp)`.
- **Consequences:** Zero JVM overhead; trivial Docker Compose setup; sufficient for MVP scale (100k+ events).

## ADR-003: Next.js (App Router) + TypeScript Investigation UI
- **Context:** Investigators need a responsive timeline, provenance inspector, and report exporter.
- **Decision:** Next.js + TypeScript + Tailwind CSS communicating strictly via FastAPI REST endpoints.

## ADR-004: Pin Official MCP Python SDK v1.x Behind Adapter
- **Context:** `modelcontextprotocol/python-sdk` v2 is in alpha (`2.0.0a2`) with breaking changes (SRC-006).
- **Decision:** Pin `mcp>=1.2,<2.0` and isolate all SDK imports inside `backend/app/mcp_server/adapter.py`.

## ADR-005: Per-Investigation SHA-256 Hash Chain (Tamper-Evidence, Not Non-Repudiation)
- **Context:** Forensic evidence must detect post-ingestion modification.
- **Decision:** Compute `record_hash = SHA256(prev_hash || canonical_json(event))` per investigation/stream.
- **Limitation:** Hash chaining without an external trusted timestamping authority or HSM-backed HMAC proves *internal consistency/tamper-evidence* against casual DB edits, NOT cryptographic non-repudiation against a compromised DB admin.

## ADR-006: Payload Digest-Only Default for Privacy
- **Context:** Raw tool arguments/responses frequently contain PII or secrets.
- **Decision:** Compute and store `payload_sha256` + structural metadata (`arg_keys`, `byte_size`) by default; raw redacted snippets require explicit opt-in flag `STORE_REDACTED_SNIPPETS=false` (default `false`).

## ADR-007: Deterministic Core Without Mandatory LLM
- **Context:** Owner develops on 8 GB RAM, no GPU; security/evidence must never depend on probabilistic LLM outputs.
- **Decision:** All ingestion, redaction, correlation, rule detection, and report generation are 100% deterministic Python.
