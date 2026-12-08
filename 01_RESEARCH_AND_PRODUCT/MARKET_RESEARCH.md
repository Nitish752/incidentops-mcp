# Market Research

| Field | Value |
|---|---|
| **Doc ID** | `RES-001` |
| **Owner** | Market & Competitor Analyst |
| **Status** | Draft - Pending Primary Validation |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | EPIC-001, VAL-001 |

## Purpose
Synthesize verified secondary research on the Model Context Protocol (MCP) ecosystem, observability standards, security tooling, and auditability gaps as of December 2026.

## 1. MCP Ecosystem & Protocol Capabilities
- **Protocol Maturity:** The Model Context Protocol (latest spec `2026-07-28`, SRC-001) standardizes JSON-RPC 2.0 communication between Hosts (LLM apps), Clients (connectors), and Servers exposing **Tools**, **Resources**, and **Prompts** across `stdio` and Streamable HTTP transports.
- **SDK Reality:** The official MCP Python SDK (`modelcontextprotocol/python-sdk`, MIT, SRC-005) has a stable v1 line and an active v2 alpha (`2.0.0a2`, SRC-006) targeting the `2026-07-28` spec with breaking changes. **Architectural implication:** Pin stable v1 or abstract behind an internal adapter layer until v2 reaches GA.
- **Testing Tooling:** `@modelcontextprotocol/inspector` (v2, SRC-007) provides deterministic Web/CLI/TUI testing for individual MCP servers, but is a developer debugging tool—not a multi-server incident forensics platform.

## 2. MCP Auditability & Observability Challenges
- **Fragmented Telemetry:** In multi-server deployments, a single user task spans an MCP host/client, one or more MCP gateways or local stdio processes, multiple MCP servers, identity providers (OAuth/JWT/API keys), and downstream APIs.
- **OpenTelemetry MCP Semantic Conventions:** OpenTelemetry maintains MCP semantic conventions in `semantic-conventions-genai` (Status: **Development**, updated 2026-11-26, SRC-003, SRC-004). It defines `mcp.method.name`, `mcp.protocol.version`, `mcp.resource.uri`, `mcp.session.id`, and W3C `traceparent` propagation via `params._meta` (SEP-414). However, because status is *Development* and many `stdio` or legacy servers do not emit OTel spans, **relying exclusively on OTel creates blind spots**.
- **Attribution & Approval Gaps (SRC-018):** Without unified capture of client identity, delegated OAuth/user context, and human-in-the-loop approval decisions, teams cannot reliably answer *who* triggered a tool call, *whether* approval was granted or skipped, or *what* sequence of tool calls occurred during an incident.

## 3. Existing Market Categories
1. **MCP Gateways & Firewalls:** Docker MCP Gateway, IBM ContextForge (SRC-008), Linux Foundation `agentgateway` (SRC-010, SRC-011), Pipelock (SRC-012). Focus on **inline mediation, routing, auth, and runtime blocking**. Pipelock notably emits "mediator-signed action receipts" for mediated traffic, but requires traffic to flow through Pipelock.
2. **General Observability & Incident Platforms:** Datadog (SRC-015), Sentry (SRC-014), Grafana (SRC-016), PagerDuty (SRC-013). They either expose *their own* telemetry via an MCP server for coding/ops agents, or monitor single-server metrics—none provide a **gateway-independent, forensic-grade MCP evidence reconstruction platform** with hash-chained evidence preservation and explicit `OBSERVED / INFERRED / MISSING / UNVERIFIED` epistemic tagging.

## 4. Research Limitations
- All findings in this document are derived from **secondary sources** (official specs, repositories, documentation, and technical articles) as of 2026-12-08.
- **Primary user validation (15 target interviews) has NOT been conducted.** Product differentiation remains a **hypothesis** until Gate 1 validation completes (`01_RESEARCH_AND_PRODUCT/VALIDATION_PLAN.md`).
