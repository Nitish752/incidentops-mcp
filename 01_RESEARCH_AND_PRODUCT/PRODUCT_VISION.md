# Product Vision

| Field | Value |
|---|---|
| **Doc ID** | `PROD-002` |
| **Owner** | Senior Product Manager |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PROD-001, PROD-003 |

## Vision Statement
**MCP IncidentOps: Investigate. Reconstruct. Verify.**
Provide every MCP developer, platform engineer, and security responder with a lightweight, open-source, gateway-independent forensic workbench that turns fragmented MCP telemetry into tamper-evident, provenance-backed incident timelines—usable locally on an 8 GB laptop without cloud lock-in or mandatory LLMs.

## Core Design Pillars
1. **Gateway-Independent Ingestion:** Collect from OTel, gateway logs, Pipelock receipts, client/server JSONL, and IdP/approval exports via explicit source adapters.
2. **Epistemic Rigor:** Every finding is explicitly classified as `OBSERVED`, `INFERRED`, `MISSING`, or `UNVERIFIED`. Never fabricate links.
3. **Security & Privacy First:** Redact secrets/credentials *before* persistence; hash-chain evidence records; enforce RBAC and read-only MCP investigation tools outside any LLM.
4. **Lean Self-Hosted Footprint:** Run deterministically via Docker Compose on PostgreSQL + FastAPI + Next.js within a Windows 11 / WSL Ubuntu 8 GB RAM constraint.
