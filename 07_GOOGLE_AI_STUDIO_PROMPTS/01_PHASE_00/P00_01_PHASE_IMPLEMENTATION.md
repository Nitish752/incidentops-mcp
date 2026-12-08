# PHASE-00 Implementation Prompt — Repository Foundation & Engineering Environment
**Prompt ID:** `GAIS-P00-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`None (Initial Repo)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-00 — Repository Foundation & Engineering Environment. Target Release Tag: v0.0.1-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 06_IMPLEMENTATION_AND_RELEASE/REPOSITORY_STRUCTURE.md, 03_SYSTEM_ARCHITECTURE/DEPLOYMENT_ARCHITECTURE.md, 06_IMPLEMENTATION_AND_RELEASE/DEVELOPMENT_GUIDE.md
4. REQUIRED PREVIOUS-PHASE RELEASE: None (Initial Repo) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-001
6. MILESTONES: MS-001, MS-002
7. TASKS IN SCOPE: TASK-001, TASK-002, TASK-003, TASK-004
8. USER STORIES: N/A (Infra)
9. REQUIREMENT IDS: REQ-019, REQ-024
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-001, TASK-002, TASK-003, TASK-004. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: pyproject.toml, .github/workflows/ci.yml, docker-compose.yml, backend/Dockerfile, frontend/Dockerfile, backend/app/main.py (/healthz)
15. TEST REQUIREMENTS: Write & execute tests covering TEST-PERF-001, TEST-REL-002.
16. ACCEPTANCE CRITERIA: Satisfy AC-018.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-01 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
