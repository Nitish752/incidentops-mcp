# Product Scope

| Field | Value |
|---|---|
| **Doc ID** | `PROD-003` |
| **Owner** | Senior Product Manager |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PRD-001, MVP-001 |

## Purpose
Define exact MVP boundaries, in-scope capabilities, and explicit exclusions.

## In-Scope MVP Capabilities (15 Core Areas)
1. **MCP Event Collection:** Multi-source ingestion API + CLI/batch importer (JSONL, OTel JSON, Gateway/Pipelock adapters, Approval/Identity adapters).
2. **Event Normalization:** Versioned Normalized Event Contract (`v1.0`) preserving source identity, timestamps, correlation/session IDs, provenance, and completeness status.
3. **Session Reconstruction:** Deterministic grouping and timeline ordering with explicit clock-drift and missing-link handling.
4. **Tool Execution Tracing:** Request/response/error pairing (`tools/call`, `resources/read`, `prompts/get`) without storing sensitive payloads by default.
5. **Approval Evidence Tracking:** Correlating approval requests, grants, denials, timeouts, or `MISSING` states.
6. **Identity & Auth Evidence Correlation:** Linking client/user/token-claim metadata (hashed/redacted, never raw tokens).
7. **Configurable Suspicious-Pattern Detection:** Deterministic YAML/JSON rule engine (no mandatory LLM).
8. **Evidence Preservation:** Append-only PostgreSQL records with SHA-256 hash-chaining per investigation/stream.
9. **Incident Investigation:** Case management, session search, filtering, and investigator notes.
10. **Incident Timeline Generation:** Chronological, epistemic-tagged (`OBSERVED`/`INFERRED`/`MISSING`/`UNVERIFIED`) timelines.
11. **Forensic Report Generation:** Deterministic Markdown & JSON forensic reports with full provenance.
12. **Evidence Export:** Access-controlled, audited export bundles (JSON/Markdown + hash manifest).
13. **Read-Only MCP Investigation Server:** Official MCP Python SDK server exposing strictly read-only tools, resources, and prompts.
14. **MCP Tools, Resources, and Prompts:** Documented contracts for external MCP clients (e.g., Claude Code, Cursor, MCP Inspector).
15. **Investigation Dashboard:** Lean Next.js + TypeScript UI for timeline inspection, rule hits, evidence provenance, and exports.

## Explicit MVP Exclusions (Out of Scope)
- Replacing MCP gateways (Docker MCP Gateway, ContextForge, agentgateway) or SIEMs (Datadog, Splunk).
- Autonomous production remediation, automatic MCP server shutdown, or automatic credential revocation.
- General-purpose DevOps incident paging/on-call scheduling (PagerDuty domain).
- Mandatory cloud hosting, paid subscriptions, or external LLM/GPU dependencies.
- Default collection of raw LLM prompts or sensitive tool payloads.
