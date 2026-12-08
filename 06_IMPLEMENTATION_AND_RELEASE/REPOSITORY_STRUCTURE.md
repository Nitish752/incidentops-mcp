# Repository Structure

| Field | Value |
|---|---|
| **Doc ID** | `REL-003` |
| **Owner** | Principal Software Architect |
| **Status** | Approved Baseline |
| **Version** | 1.0.0 |
| **Last Updated** | 2026-12-08 |
| **Depth Level** | L2 |
| **Handling** | Internal / Open-Source Draft |
| **Related IDs** | PHASE-00 |

```text
mcp-incidentops/
├── backend/
│   ├── app/
│   │   ├── adapters/          # native_v1, otel_genai_mcp, gateway_jsonl, pipelock, approval_idp
│   │   ├── api/v1/            # FastAPI routers
│   │   ├── correlation/       # Session grouping, pairing, epistemic tagging
│   │   ├── db/                # SQLAlchemy models & Alembic migrations
│   │   ├── integrity/         # Canonical JSON + SHA-256 hash chain
│   │   ├── mcp_server/        # Read-only MCP Python SDK server
│   │   ├── normalization/     # NormalizedEventV1 validator & mapper
│   │   ├── reports/           # Deterministic Markdown/JSON + ZIP export
│   │   ├── rules/             # YAML rule engine
│   │   └── security/          # Pre-persistence redactor, RBAC, audit logger
│   ├── tests/                 # unit/, integration/, security/, scenarios/, mcp/
│   ├── Dockerfile
│   └── pyproject.toml
├── frontend/                  # Next.js + TypeScript + Tailwind
├── rules/                     # Default YAML suspicious-pattern rules
├── fixtures/                  # Sanitized Use Case A, B, C datasets
├── docs/                      # Project documentation
├── docker-compose.yml
├── .github/workflows/ci.yml
├── LICENSE                    # Apache-2.0
├── SECURITY.md
└── README.md
```
