# Telemetry Specification

| Field | Value |
|---|---|
| **Doc ID** | `MCP-003` |
| **Owner** | AI Infrastructure Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | SRC-003, SRC-004, REQ-001 |

## OpenTelemetry & Structured JSON Alignment
- **OTel GenAI MCP Attributes Supported:** `mcp.method.name`, `mcp.protocol.version`, `mcp.session.id`, `mcp.resource.uri`, `gen_ai.tool.name`, `gen_ai.operation.name`, `jsonrpc.request.id`, `error.type`, `rpc.response.status_code`.
- **Trace Context:** Extracts W3C `traceparent` / `tracestate` from `params._meta` (SEP-414) or HTTP headers when present.
- **Internal Service Telemetry:** IncidentOps emits structured JSON logs (zero secrets) and `/metrics` (Prometheus format, optional) for `ingest_events_total`, `redaction_masks_total`, `correlation_duration_ms`, and `hash_chain_verifications_total`.
