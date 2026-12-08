# Component Design

| Field | Value |
|---|---|
| **Doc ID** | `ARCH-003` |
| **Owner** | Principal Software Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | ARCH-001 |

## Backend Modules (`backend/app/`)
1. `adapters/`: Source-specific parsers (`native_v1`, `otel_genai_mcp`, `gateway_jsonl`, `pipelock_receipt`, `approval_idp`).
2. `security/redactor.py`: Pre-persistence secret/PII masking engine (regex + Shannon entropy check + allowlist) with fail-closed behavior.
3. `normalization/normalizer.py`: Maps adapter output to `NormalizedEventV1` Pydantic contract.
4. `integrity/hash_chain.py`: Canonical JSON serializer (RFC 8785-style sorted keys) + SHA-256 chain computation and verifier.
5. `correlation/correlator.py`: Deterministic grouping (`session_id`, `correlation_id`), request/response pairing, clock-skew detection, and `INFERRED`/`MISSING` node emission.
6. `rules/engine.py`: YAML rule loader and deterministic evaluator (`RULE-001`..`RULE-005`).
7. `cases/service.py`: Investigation case CRUD, analyst notes, status transitions.
8. `reports/generator.py`: Deterministic Markdown & JSON forensic report builder + audited ZIP exporter.
9. `mcp_server/`: Read-only MCP server exposing tools, resources, and prompts over `stdio` / Streamable HTTP.
