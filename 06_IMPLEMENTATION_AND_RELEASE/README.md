# MCP IncidentOps

**Investigate. Reconstruct. Verify.**

MCP IncidentOps is an open-source, gateway-independent incident investigation and forensics platform for Model Context Protocol (MCP) environments.

## Key Features
- **Gateway-Independent Collection:** Ingest JSONL, OpenTelemetry GenAI MCP spans, Gateway logs, Pipelock receipts, and IdP/approval logs.
- **Epistemic Honesty:** Every timeline node is tagged `OBSERVED`, `INFERRED`, `MISSING`, or `UNVERIFIED`.
- **Security-First:** Pre-persistence secret redaction, payload-digest-only default, RBAC, and SHA-256 hash-chained evidence.
- **Read-Only MCP Server:** Investigate incidents directly from Cursor, Claude Code, or MCP Inspector.
- **Lean Local Footprint:** Runs in Docker Compose on an 8 GB RAM laptop without GPUs or mandatory LLMs.

## Quickstart
```bash
cp .env.example .env
docker compose up -d --build
```
*(Note: Software implementation follows Phases 00–10; this README is the target repository blueprint.)*
