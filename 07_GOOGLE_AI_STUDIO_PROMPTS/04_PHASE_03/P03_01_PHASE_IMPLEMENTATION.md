# PHASE-03 Implementation Prompt — Session Correlation & Execution Reconstruction
**Prompt ID:** `GAIS-P03-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.3-dev (PHASE-02)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-03 — Session Correlation & Execution Reconstruction. Target Release Tag: v0.0.4-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 03_SYSTEM_ARCHITECTURE/COMPONENT_DESIGN.md, 02_PRODUCT_REQUIREMENTS/USE_CASES.md, 02_PRODUCT_REQUIREMENTS/USER_STORIES.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.3-dev (PHASE-02) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-004
6. MILESTONES: MS-007, MS-008
7. TASKS IN SCOPE: TASK-030, TASK-031, TASK-032, TASK-033
8. USER STORIES: STORY-003, STORY-004
9. REQUIREMENT IDS: REQ-005, REQ-006, REQ-007, REQ-016
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-030, TASK-031, TASK-032, TASK-033. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: backend/app/correlation/{session_grouper,call_pairer,epistemic,auth_approval_linker}.py, backend/app/api/v1/sessions.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-006, TEST-007, TEST-008, TEST-009, TEST-016.
16. ACCEPTANCE CRITERIA: Satisfy AC-005, AC-006, AC-007, AC-016.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-04 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
