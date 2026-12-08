# Competitor Analysis

| Field | Value |
|---|---|
| **Doc ID** | `RES-002` |
| **Owner** | Market & Competitor Analyst |
| **Status** | Verified (Secondary) |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001, PROD-001 |

## Purpose
Objective, source-backed comparison of existing gateways, observability platforms, security proxies, and MCP incident tools against the proposed MCP IncidentOps scope.

## Competitor Comparison Matrix

| Product | Category | Core Users | Primary Use Cases | MCP-Specific Functionality | Event Collection | Correlation & Investigation | Evidence Integrity | Open Source & Deployment | Key Limitations vs. IncidentOps | Overlap |
|---|---|---|---|---|---|---|---|---|---|---|
| **PagerDuty** (SRC-013) | Incident Management | SRE, On-call | Alerting, on-call routing, incident response | Official `pagerduty-mcp-server` lets AI agents manage PD incidents/services | PD webhooks/events (not MCP-native) | General incident timelines; no MCP tool/approval reconstruction | Audit logs (SaaS) | Closed SaaS (MCP server is OSS) | Does not ingest/correlate raw MCP JSON-RPC, stdio, or approval records | Low (complementary) |
| **Sentry** (SRC-014) | Error Tracking | App Developers | Exception tracking, stack traces, perf | `sentry-mcp-stdio` / `mcp.sentry.dev` for coding agents to query errors | App SDK errors/traces | App-level trace correlation; not MCP session forensics | Standard SaaS logs | Fair-source / SaaS (MCP server OSS) | Focused on app exceptions, not multi-server MCP security/approval forensics | Low |
| **Datadog** (SRC-015) | Enterprise Observability & SIEM | SRE, SecOps, AI Teams | Unified logs, APM, LLM Obs, Cloud SIEM | Datadog MCP Server (`llmobs` toolset for trace RCA & session classification) | Datadog Agent, OTLP, `ddtrace` | Strong trace RCA inside Datadog ecosystem | Tamper-resistant audit trail (Enterprise SaaS) | Proprietary SaaS | Requires Datadog SaaS lock-in; costly; not a lightweight self-hosted forensic workbench | Medium (for Datadog shops) |
| **Grafana** (SRC-016) | Metrics/Logs/Traces UI | Platform, SRE | Dashboards, Prometheus/Loki/Tempo | Community MCP Server Observability Dashboard (#25252) | Prometheus / OTel / Loki | Metrics & trace visualization; no built-in MCP approval/provenance model | Storage-dependent | OSS (AGPLv3) + Cloud | Dashboarding only; lacks MCP-specific normalization, epistemic status, or forensic export | Medium-Low |
| **Docker MCP Gateway** (SRC-009) | Local/Self-Hosted MCP Gateway | Developers, Platform | Tool curation, secret injection in Docker Desktop | Native MCP proxy, per-profile tool enable/disable | Built-in call tracing & logging | Basic call logs for routed traffic | Standard logs | MIT, Local/Docker | Only sees traffic routed through Docker MCP Gateway; no cross-source forensics | Medium |
| **agentgateway** (SRC-010, SRC-011) | Agentic AI Proxy (LF/AAIF) | Platform, AI Infra | Routing, JWT/OAuth auth, rate limiting, DLP | Native MCP & A2A proxy, tool allow/deny, analytics | Proxy-level telemetry & metrics | Proxy-level request metrics | Standard logs | Apache-2.0, Binary/K8s | Inline proxy only; blind to unproxied stdio/client/IdP logs; no forensic report engine | Medium |
| **IBM ContextForge** (SRC-008, SRC-009) | Enterprise MCP Gateway | Enterprise AI Infra | Governed MCP aggregation, REST-to-MCP, RBAC | Virtual servers, RBAC, OTel to OTLP backends | Gateway logs + OTLP export | Admin UI logs + external OTLP backend | Enterprise audit trail | Apache-2.0, PyPI/Helm/Docker | Heavyweight gateway control plane; assumes all traffic traverses ContextForge | Medium |
| **Pipelock** (SRC-012) | AI Agent Firewall | Security Engineers | Egress DLP, SSRF, prompt injection blocking | Scans HTTP, MCP, A2A, WebSocket traffic; fail-closed SSE | Inline proxy inspection | Per-event/cross-event DLP alerts | **Mediator-signed action receipts** | Open Source, Self-hosted | Only covers Pipelock-mediated traffic; no multi-source post-hoc correlation or MCP investigation server | Medium (high synergy) |
| **incident-copilot-mcp** (SRC-017) | Incident Copilot MCP | DevOps / SRE | Assisting responders via MCP tools | Exposes incident tools to an LLM client | Queries external tools | LLM-driven triage | None documented | Community OSS | Copilot wrapper, not a deterministic forensic evidence store or timeline reconstructor | Low |

## Strategic Conclusion (Hypothesis)
A clear **unfilled niche** exists for a **gateway-independent, self-hosted, open-source forensic investigation platform** that:
1. Ingests heterogeneous MCP evidence (OTel, gateway logs, Pipelock receipts, client/server JSONL, IdP/approval logs) *without* requiring inline proxying.
2. Enforces strict epistemic honesty (`OBSERVED`, `INFERRED`, `MISSING`, `UNVERIFIED`).
3. Exposes deterministic, read-only investigation primitives via both a UI and an MCP server.
