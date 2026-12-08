# Security Requirements

| Field | Value |
|---|---|
| **Doc ID** | `SEC-002` |
| **Owner** | Application Security Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | REQ-003, REQ-009, REQ-012, REQ-014, REQ-021 |

## Mandatory Security Controls
- `SEC-REQ-01`: Pre-persistence secret redaction (`Bearer`, `sk-*`, `ghp_*`, `AKIA*`, PEM blocks, JWTs, high-entropy tokens) MUST run before any DB write; failure MUST fail-closed.
- `SEC-REQ-02`: Zero raw credentials/tokens stored in `normalized_events`; `auth_context` stores `token_fingerprint` (salted SHA-256) only.
- `SEC-REQ-03`: All SQL queries via SQLAlchemy ORM/Core parameterized statements; zero string-interpolated SQL.
- `SEC-REQ-04`: Strict Pydantic v2 input validation with `extra="forbid"` on API/MCP inputs and bounded string lengths.
- `SEC-REQ-05`: Non-root Docker containers, pinned base image digests/versions, `pip-audit` & `npm audit` in CI (fail on Critical/High).
- `SEC-REQ-06`: Safe error handling—never return stack traces, SQL errors, or internal paths in HTTP 4xx/5xx or MCP error responses.
- `SEC-REQ-07`: Immutable `audit_logs` table recording login, ingest, case create/update, integrity verify, export, and retention purge.
