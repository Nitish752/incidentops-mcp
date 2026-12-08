# Data Privacy and Retention Policy

| Field | Value |
|---|---|
| **Doc ID** | `SEC-004` |
| **Owner** | Application Security Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | ADR-006, REQ-003, REQ-017 |

## 1. PII Minimization & Payload Defaults
- **Default Mode (`STORE_REDACTED_SNIPPETS=false`):** Tool arguments and responses are hashed (`SHA-256`) in memory after redaction; only structural keys (`arg_keys`) and digest are persisted.
- **Opt-In Mode:** Even when enabled for local debugging, all values pass through `redactor.py` and are truncated to 512 chars.

## 2. Retention & Safe Deletion
- Configurable `EVENT_RETENTION_DAYS` (default `90`) and `CLOSED_CASE_RETENTION_DAYS` (default `365`).
- `POST /api/v1/admin/retention/purge` deletes expired records in a transaction and writes a permanent `RETENTION_PURGE` record to `audit_logs` (preserving count and timestamp, zero PII).
