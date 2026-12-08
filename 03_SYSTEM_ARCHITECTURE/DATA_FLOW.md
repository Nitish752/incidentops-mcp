# Data Flow & Lifecycle

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-004` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ARCH-001, ARCH-007 |

## End-to-End Ingestion & Investigation Flow
```mermaid
sequenceDiagram
    autonumber
    participant Src as Untrusted Source Adapter
    participant API as FastAPI Ingest
    participant Red as Pre-Persistence Redactor
    participant HC as Hash Chain Engine
    participant DB as PostgreSQL 16
    participant Corr as Correlator & Rules

    Src->>API: POST /api/v1/ingest/batch (source_type, events[])
    API->>API: Validate size limits & Pydantic schema (422 on fail)
    API->>Red: Redact secrets/PII + hash payloads (fail-closed)
    Red-->>API: Sanitized NormalizedEventV1[]
    API->>HC: Compute prev_hash -> record_hash
    API->>DB: INSERT events (ON CONFLICT DO NOTHING) + audit_log
    API-->>Src: 202 Accepted (ingested, deduplicated, rejected)
    Corr->>DB: Correlate session_id / correlation_id -> emit OBSERVED/INFERRED/MISSING
    Corr->>DB: Evaluate YAML rules -> store rule_hits
```
