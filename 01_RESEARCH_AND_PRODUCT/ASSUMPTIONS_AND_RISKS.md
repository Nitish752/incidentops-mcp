# Assumptions and Risks

| Field | Value |
|---|---|
| **Doc ID** | `PROD-004` |
| **Owner** | Engineering Program Manager |
| **Status** | Active |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L3 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | RISK-001..RISK-012 |

## Key Assumptions
- `[ASSUMPTION-01]` Target users can export or forward sanitized JSONL, OTel, or gateway logs into a local Docker Compose stack.
- `[ASSUMPTION-02]` An 8 GB RAM Windows 11 + WSL2 Ubuntu host can comfortably run PostgreSQL 16 + FastAPI + Next.js + MCP Server if memory limits are capped (`<= 3.5 GB` total container footprint) and heavyweight brokers (Kafka/Elasticsearch) are excluded.
- `[ASSUMPTION-03]` Deterministic rule-based detection + timeline correlation delivers high value even when no external LLM is connected.
- `[ASSUMPTION-04]` MCP Python SDK v1.x remains stable for production use while v2.0.0aN is in alpha (SRC-006).

## Top Product & Technical Risks (Summary; full register in `00_PROJECT_GOVERNANCE/RISK_REGISTER.md`)
- `RISK-001` (High): Market differentiation overlaps with gateways (ContextForge/agentgateway/Pipelock) -> Mitigated by Gate 1 validation interviews.
- `RISK-002` (High): Secret/PII leakage in ingested MCP logs -> Mitigated by pre-persistence redaction pipeline + default payload-hash-only mode.
- `RISK-003` (Medium): Missing correlation IDs across stdio & HTTP servers -> Mitigated by explicit `INFERRED` / `MISSING` / `UNVERIFIED` epistemic model.
- `RISK-004` (Medium): 8 GB RAM exhaustion on WSL2 -> Mitigated by lean FastAPI/Postgres/Next.js stack, container memory limits, and no Kafka/ES.
