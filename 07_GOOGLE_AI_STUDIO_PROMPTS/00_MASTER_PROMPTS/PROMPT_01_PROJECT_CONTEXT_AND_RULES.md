# PROMPT_01_PROJECT_CONTEXT_AND_RULES
**Prompt ID:** `GAIS-CTX-01`
**Required Inputs:** Attach or paste alongside any Phase/Review/Hardening prompt.

```text
PROJECT CONTEXT — MCP INCIDENTOPS:
- Tagline: Investigate. Reconstruct. Verify.
- Stack: Python 3.12 + FastAPI + SQLAlchemy 2.0 + Alembic + PostgreSQL 16 (JSONB) + Official MCP Python SDK (`mcp>=1.2,<2.0`) + Next.js (TypeScript).
- Target Environment: Local/self-hosted Docker Compose on Windows 11 + WSL2 Ubuntu (8 GB RAM, CPU-only). Total container RAM ceiling <= 3,584 MB.
- Epistemic Rules: Every finding MUST be tagged `OBSERVED`, `INFERRED`, `MISSING`, or `UNVERIFIED`. Missing approval evidence is NEVER proof of bypass—tag as `MISSING`.
- Security Non-Negotiables: Pre-persistence secret redaction (`TASK-041`), payload-digest-only default (`STORE_REDACTED_SNIPPETS=false`), server-side RBAC outside any LLM, read-only MCP server tools, SHA-256 hash chaining (explicitly documented as tamper-evidence, NOT non-repudiation).
- Engineering Principle #01: Trace every change to `REQ-xxx`, `TASK-xxx`, `AC-xxx`, and `TEST-xxx`.
```
