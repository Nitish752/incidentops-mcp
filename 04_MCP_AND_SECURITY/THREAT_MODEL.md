# Threat Model (STRIDE)

| Field | Value |
|---|---|
| **Doc ID** | `SEC-001` |
| **Owner** | Application Security Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | RISK-001..008, SEC-002..006 |

## Trust Boundaries
1. **TB-1:** Untrusted external logs -> FastAPI Ingest & Pre-Persistence Redactor.
2. **TB-2:** FastAPI / Correlator -> PostgreSQL 16 (append-only evidence + hash chain).
3. **TB-3:** Investigator / MCP Client -> FastAPI REST & MCP Server (RBAC boundary).
4. **TB-4:** Export Bundle Generator -> Host Filesystem / Browser Download (Path traversal boundary).

## STRIDE Analysis Matrix
| ID | Threat | Category | Affected Boundary | Mitigation | Verification |
|---|---|---|---|---|---|
| `THREAT-01` | Malicious log payload injects secrets/PII into DB | Information Disclosure | TB-1 | Fail-closed pre-persistence redactor + default payload-digest-only | `TEST-SEC-001` |
| `THREAT-02` | Prompt injection inside untrusted MCP tool output hijacks investigator's LLM client | Tampering / EoP | TB-3 | Wrap untrusted fields in explicit data-only schema + read-only MCP tools | `TEST-SEC-003` |
| `THREAT-03` | Compromised `viewer` exports restricted evidence or accesses another tenant | EoP / Info Disclosure | TB-3 | Server-side RBAC + `tenant_id` WHERE scoping + audit log | `TEST-SEC-002` |
| `THREAT-04` | Post-ingestion tampering of timeline events in DB | Tampering / Repudiation | TB-2 | Append-only DB guard + SHA-256 hash chain + `verify_integrity` | `TEST-SEC-004` |
| `THREAT-05` | Oversized JSONL batch causes 8 GB WSL2 OOM DoS | Denial of Service | TB-1 | Max request body 10 MB, max 1,000 events/batch, streaming parser, container mem limits | `TEST-PERF-001` |
| `THREAT-06` | Path traversal in export/report filename (`../../etc/passwd`) | Info Disclosure | TB-4 | UUID-based export filenames + `Path.resolve()` jail check | `TEST-SEC-003` |
