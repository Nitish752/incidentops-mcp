# PHASE-07 Implementation Prompt — Dashboard & Evidence Export
**Prompt ID:** `GAIS-P07-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.7-dev (PHASE-06)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-07 — Dashboard & Evidence Export. Target Release Tag: v0.0.8-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 03_SYSTEM_ARCHITECTURE/API_SPECIFICATION.md, 02_PRODUCT_REQUIREMENTS/PERSONAS_AND_USER_JOURNEYS.md, 04_MCP_AND_SECURITY/EVIDENCE_INTEGRITY_SPEC.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.7-dev (PHASE-06) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-008
6. MILESTONES: MS-015, MS-016
7. TASKS IN SCOPE: TASK-070, TASK-071, TASK-072, TASK-073
8. USER STORIES: STORY-009
9. REQUIREMENT IDS: REQ-011, REQ-012, REQ-015
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-070, TASK-071, TASK-072, TASK-073. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: frontend/src/app/sessions/, frontend/src/app/investigations/, backend/app/reports/{generator,exporter}.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-012, TEST-015, TEST-SEC-002.
16. ACCEPTANCE CRITERIA: Satisfy AC-011, AC-012, AC-015.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-08 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
