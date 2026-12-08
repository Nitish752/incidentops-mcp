# Database Design

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-006` |
| **Owner** | Database Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ARCH-007, REQ-004, REQ-009 |

## Entity-Relationship Diagram
```mermaid
erDiagram
    USERS ||--o{ INVESTIGATIONS : owns
    INVESTIGATIONS ||--o{ TIMELINE_NODES : contains
    INVESTIGATIONS ||--o{ RULE_HITS : triggers
    INVESTIGATIONS ||--o{ ANALYST_NOTES : has
    NORMALIZED_EVENTS ||--o{ TIMELINE_NODES : backs
    USERS ||--o{ AUDIT_LOGS : generates

    NORMALIZED_EVENTS {
        uuid id PK
        varchar tenant_id
        varchar source_id
        varchar source_type
        varchar source_event_id
        varchar schema_version
        timestamptz original_timestamp
        timestamptz ingested_at
        varchar session_id
        varchar correlation_id
        varchar method_name
        varchar tool_name
        varchar epistemic_status
        varchar completeness_status
        jsonb auth_context
        jsonb approval_context
        jsonb payload_metadata
        varchar raw_event_hash
        varchar prev_hash
        varchar record_hash
    }
```

## Key Constraints & Indexes
- **Idempotency:** `UNIQUE (tenant_id, source_id, source_event_id)` on `normalized_events`.
- **Append-Only Guard:** DB trigger / service-layer rule prevents `UPDATE`/`DELETE` on `normalized_events` and `audit_logs` outside authorized retention purge.
- **Indexes:** B-tree on `(tenant_id, session_id, original_timestamp)`, `(correlation_id)`, `(tool_name)`; GIN on `payload_metadata`.
