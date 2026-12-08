# MCP Integration Specification

| Field | Value |
|---|---|
| **Doc ID** | `MCP-001` |
| **Owner** | Senior MCP Protocol Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ADR-004, REQ-001, REQ-013 |

## 1. Protocol & SDK Baseline
- **Protocol Target:** Model Context Protocol (`2025-11-25` and `2026-07-28` compatible JSON-RPC 2.0 semantics, SRC-001/002).
- **SDK:** Official MCP Python SDK (`mcp>=1.2,<2.0`, SRC-005) isolated behind `backend/app/mcp_server/adapter.py`.
- **Transports:** `stdio` (for local Claude Code / Cursor / MCP Inspector CLI) and `streamable-http` (localhost-bound `:8001` with bearer token auth).

## 2. Inbound Source Adapter Contracts (Collection)
1. `native_v1`: Direct `NormalizedEventV1` JSON/JSONL.
2. `otel_genai_mcp`: Maps OpenTelemetry MCP spans (`mcp.method.name`, `gen_ai.tool.name`, `mcp.session.id`, `mcp.resource.uri`, `params._meta.traceparent`, SRC-003/004).
3. `gateway_jsonl`: Maps structured JSONL from Docker MCP Gateway, `agentgateway`, or IBM ContextForge.
4. `pipelock_receipt`: Maps Pipelock mediator-signed action receipts (SRC-012), preserving receipt signature metadata in `provenance`.
5. `approval_idp`: Maps external approval/IdP decision logs (`GRANTED`, `DENIED`, `TIMEOUT`) to `approval_context`.

## 3. Compatibility & Failure Modes
- Unknown fields are preserved only if non-sensitive and size-bounded (`<= 4 KB`), otherwise hashed.
- Missing `session_id` or `correlation_id` never causes silent synthetic IDs; `completeness_status` is downgraded to `PARTIAL` or `MINIMAL`.
