# Personas and User Journeys

| Field | Value |
|---|---|
| **Doc ID** | `PRD-002` |
| **Owner** | Senior Product Manager |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | STORY-001..STORY-018 |

## Personas
1. **Priya — AI Security Engineer (Primary):** Investigates suspected data exfiltration or approval bypasses across Cursor/Claude Code and internal MCP servers. Needs `OBSERVED` vs `MISSING` proof and tamper-evident exports.
2. **Devon — Platform / AI Infra Engineer:** Operates Docker Compose / gateways (`agentgateway`, ContextForge, Pipelock). Needs to correlate gateway logs with backend MCP server logs without SaaS lock-in.
3. **Sam — MCP Server Developer:** Builds Python/TS MCP servers. Needs to inspect why a tool call sequence failed or looped across sessions using MCP Inspector or the IncidentOps UI.

## Core User Journey: Investigating an Approval Bypass (Use Case C)
1. **Ingest:** Devon exports sanitized gateway JSONL, server stderr JSONL, and IdP/approval logs into IncidentOps (`POST /api/v1/ingest/batch` or CLI).
2. **Normalize & Redact:** IncidentOps redacts bearer tokens/API keys before DB write, assigns `evidence_completeness` (`PARTIAL` if approval log absent), and appends to the hash chain.
3. **Correlate & Detect:** Correlation engine pairs `tools/call` with `session_id` / `correlation_id` and flags `RULE-002` (High-risk tool executed with `MISSING` approval evidence).
4. **Investigate (UI or MCP):** Priya opens the case in the Next.js Timeline view (or queries `incidentops_get_timeline` via MCP) and sees the exact gap tagged `MISSING`—never falsely labeled "bypass confirmed".
5. **Report & Export:** Priya generates a deterministic Markdown/JSON forensic report and exports the hash-manifested evidence bundle.
