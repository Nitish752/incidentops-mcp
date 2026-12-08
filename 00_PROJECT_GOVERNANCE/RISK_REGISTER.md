# Risk Register

| Field | Value |
|---|---|
| **Doc ID** | `GOV-004` |
| **Owner** | Application Security Architect |
| **Status** | Active |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | THREAT_MODEL |

## Risk Register

| Risk ID | Category | Description | Likelihood (1-5) | Impact (1-5) | Score | Mitigation | Owner | Test / Gate |
|---|---|---|---|---|---|---|---|---|
| RISK-001 | Market | Overlap with gateways (ContextForge/agentgateway/Pipelock) | 4 | 4 | 16 | Execute 15-interview Gate 1 validation before full build | Product Manager | GATE-001 |
| RISK-002 | Security | Secret/token/PII persistence from raw MCP logs | 4 | 5 | 20 | Pre-persistence regex+entropy redaction + default digest-only payloads | AppSec Architect | SEC-001, TEST-SEC-001 |
| RISK-003 | Data/Forensics | Missing correlation/session IDs across stdio & HTTP | 5 | 3 | 15 | Deterministic heuristic linker tagged `INFERRED` + explicit `MISSING` nodes | MCP Engineer | TEST-CORR-002 |
| RISK-004 | Infra | 8 GB RAM WSL2 OOM during Docker Compose run | 3 | 4 | 12 | Container mem limits (`<=3.5GB` total), lean Alpine/slim images, no JVM/ES | DevSecOps | TEST-PERF-001 |
| RISK-005 | Security | Prompt injection via untrusted MCP log text in UI or MCP tools | 4 | 4 | 16 | Strict output encoding, untrusted-data framing, read-only MCP tools | AppSec Architect | TEST-SEC-003 |
| RISK-006 | Integrity | False confidence in hash-chain as cryptographic non-repudiation | 3 | 4 | 12 | Explicit docs/UI disclaimers; optional HMAC/external anchor in future | AppSec Architect | EVIDENCE_INTEGRITY_SPEC |
| RISK-007 | Ecosystem | MCP Python SDK v2 breaking changes | 3 | 3 | 9 | Pin v1.x stable + isolate behind `app/mcp_server/adapter.py` | MCP Engineer | ADR-004 |
| RISK-008 | Security | Unauthorized evidence export or cross-tenant access | 3 | 5 | 15 | Server-side RBAC + tenant/case scoping + audited export endpoint | AppSec Architect | TEST-SEC-002 |
