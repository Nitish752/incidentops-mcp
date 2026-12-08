# Observability Plan

| Field | Value |
|---|---|
| **Doc ID** | `QA-006` |
| **Owner** | DevSecOps Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | MCP-003, REQ-023 |

## Self-Observability of IncidentOps
- **Health Endpoints:** `/healthz` (DB ping + migration head check) on Backend and MCP Server; `/api/health` on Next.js.
- **Structured JSON Logs:** `timestamp`, `level`, `request_id`, `actor_id`, `action`, `duration_ms`, `status`. Zero raw event payloads or tokens in logs.
