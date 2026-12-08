# Normalized Event Schema (v1.0)

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-007` |
| **Owner** | Senior MCP Protocol Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-002, REQ-004, REQ-006 |

## Normalized Event Contract (`schema_version: "1.0"`)
```json
{
  "schema_version": "1.0",
  "event_id": "uuid-v4",
  "tenant_id": "default",
  "source_id": "gateway-prod-01",
  "source_type": "otel_genai_mcp | gateway_jsonl | pipelock_receipt | mcp_server_jsonl | approval_idp | native_v1",
  "source_event_id": "evt-98765",
  "original_timestamp": "2026-12-08T04:10:12.345Z",
  "timestamp_precision": "ms | s | estimated | missing",
  "ingested_at": "2026-12-08T04:10:15.100Z",
  "correlation_id": "trace-abc-123",
  "session_id": "sess-xyz-789",
  "jsonrpc_id": "42",
  "mcp_method": "tools/call",
  "tool_name": "read_customer_record",
  "resource_uri": null,
  "client_identity": {"name": "cursor-agent", "version": "1.2"},
  "server_identity": {"name": "crm-mcp", "transport": "streamable_http"},
  "auth_context": {"actor_id": "usr_123", "auth_method": "oauth2_jwt", "token_fingerprint": "sha256:9f8e..."},
  "approval_context": {"status": "MISSING | GRANTED | DENIED | TIMEOUT", "approver_id": null, "approval_event_id": null},
  "outcome": {"status": "ok | error | is_error | unknown", "error_code": null},
  "payload_metadata": {"args_sha256": "sha256:...", "arg_keys": ["customer_id"], "redacted_fields_count": 1},
  "provenance": {"normalization_version": "1.0.0", "adapter": "otel_genai_mcp", "raw_event_hash": "sha256:..."},
  "completeness_status": "COMPLETE | PARTIAL | MINIMAL"
}
```
