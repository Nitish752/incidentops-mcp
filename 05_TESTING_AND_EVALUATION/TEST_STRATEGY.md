# Test Strategy

| Field | Value |
|---|---|
| **Doc ID** | `QA-001` |
| **Owner** | QA & Test Architect |
| **Status** | Provisional Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Restricted / Security Review |
| **Related IDs** | REQ-001..REQ-024 |

## Test Pyramid & Tooling
1. **Unit Tests (`pytest`):** Schema validation, redaction patterns, canonical hash-chain math, correlation heuristics, YAML rule evaluator.
2. **Integration Tests (`pytest` + real PostgreSQL 16):** Full ingestion -> redaction -> DB -> correlation -> report pipeline; Alembic up/down migrations.
3. **MCP Compatibility Tests (`@modelcontextprotocol/inspector --cli` + Python SDK client):** Verify all 5 tools, 3 resources, and 2 prompts over `stdio` and HTTP.
4. **Security & Regression Tests:** 200-pattern secret corpus, 40-vector RBAC/IDOR/SQLi/path-traversal suite, 20-mutation tampering suite.
5. **E2E & Performance Tests:** Docker Compose clean-room Use Cases A, B, C + `docker stats` RAM ceiling check (`<= 3,584 MB`).
