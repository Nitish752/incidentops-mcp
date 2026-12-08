# MCP Tool, Resource & Prompt Specification

| Field | Value |
|---|---|
| **Doc ID** | `MCP-002` |
| **Owner** | Senior MCP Protocol Engineer |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | REQ-013, SEC-005 |

## Strictly Read-Only Policy
**Zero** state-mutating, remediation, or admin-purge tools are registered on the MCP server. All tools require `viewer` or `investigator` RBAC scope enforced in Python *before* DB query execution.

## 1. Read-Only MCP Tools
| Tool Name | Input Schema | Output | Epistemic Guarantee |
|---|---|---|---|
| `incidentops_list_sessions` | `{tenant_id?, tool_name?, start_time?, end_time?, limit<=50}` | Paginated session summaries | `OBSERVED` counts only |
| `incidentops_get_timeline` | `{session_id, include_inferred: bool=true}` | Chronological nodes + edges | Each node tagged `OBSERVED`/`INFERRED`/`MISSING`/`UNVERIFIED` |
| `incidentops_search_events` | `{query?, tool_name?, source_type?, limit<=50}` | Redacted normalized events | Includes `source_id`, `source_event_id`, `raw_event_hash` |
| `incidentops_get_case_report` | `{investigation_id, format: "markdown"|"json"}` | Deterministic forensic report | 100% cited event IDs |
| `incidentops_verify_integrity` | `{investigation_id}` | `{status: "PASS"|"TAMPERED", checked_count, broken_event_id?}` | Deterministic hash-chain check |

## 2. Read-Only MCP Resources
- `incidentops://investigations/{id}/summary` (`application/json`)
- `incidentops://investigations/{id}/timeline` (`application/json`)
- `incidentops://rules/active` (`application/yaml`)

## 3. MCP Prompts
- `investigate-approval-gap`: Guides an MCP client to call `incidentops_get_timeline` and summarize `OBSERVED` vs `MISSING` approval evidence without asserting bypass unless `DENIED` or explicit override is `OBSERVED`.
- `triage-suspicious-session`: Guides structured read-only triage using `incidentops_list_sessions` + `incidentops_verify_integrity`.
