# PHASE-01 Implementation Prompt — Core Domain, Event Contracts & Database Foundation
**Prompt ID:** `GAIS-P01-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.1-dev (PHASE-00)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-01 — Core Domain, Event Contracts & Database Foundation. Target Release Tag: v0.0.2-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 03_SYSTEM_ARCHITECTURE/EVENT_SCHEMA.md, 03_SYSTEM_ARCHITECTURE/DATABASE_DESIGN.md, 02_PRODUCT_REQUIREMENTS/FUNCTIONAL_REQUIREMENTS.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.1-dev (PHASE-00) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-002
6. MILESTONES: MS-003, MS-004
7. TASKS IN SCOPE: TASK-010, TASK-011, TASK-012, TASK-013
8. USER STORIES: STORY-001
9. REQUIREMENT IDS: REQ-002, REQ-004, REQ-022
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-010, TASK-011, TASK-012, TASK-013. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: backend/app/normalization/schemas.py, backend/app/normalization/versions.py, backend/app/db/models.py, backend/alembic/versions/, backend/tests/unit/test_schemas.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-001, TEST-002, TEST-003.
16. ACCEPTANCE CRITERIA: Satisfy AC-002, AC-004.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-02 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
