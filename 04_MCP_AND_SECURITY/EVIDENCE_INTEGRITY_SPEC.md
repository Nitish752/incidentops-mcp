# Evidence Integrity Specification

| Field | Value |
|---|---|
| **Doc ID** | `SEC-005` |
| **Owner** | Application Security Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | ADR-005, REQ-009 |

## 1. Hash-Chain Design
- Events are chained per `(tenant_id, source_id)` stream (and snapshotted into investigation bundles).
- **Genesis `prev_hash`:** `0` * 64 (64-char hex zero).
- **Canonical Serialization:** UTF-8 JSON with sorted keys, no whitespace (`separators=(",", ":")`), covering `event_id`, `source_id`, `source_event_id`, `original_timestamp`, `ingested_at`, `raw_event_hash`, `payload_metadata`, `epistemic_status`.
- **`record_hash`:** `SHA256(prev_hash + ":" + canonical_json)`.

## 2. Explicit Security Limitations (Mandatory Disclosure)
> **Important:** Hash chaining detects accidental corruption and casual post-ingestion modification of rows or exported bundles. **Hash chaining alone does NOT prove cryptographic authenticity or non-repudiation** against an attacker who holds database write privileges and recomputes the entire chain, nor does it prove the original external log source was uncompromised prior to ingestion.
