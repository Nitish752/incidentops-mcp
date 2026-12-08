# PHASE-05 Implementation Prompt — Investigation Engine & Rule-Based Detection
**Prompt ID:** `GAIS-P05-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.5-dev (PHASE-04)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-05 — Investigation Engine & Rule-Based Detection. Target Release Tag: v0.0.6-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 03_SYSTEM_ARCHITECTURE/COMPONENT_DESIGN.md, 03_SYSTEM_ARCHITECTURE/API_SPECIFICATION.md, 02_PRODUCT_REQUIREMENTS/USER_STORIES.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.5-dev (PHASE-04) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-006
6. MILESTONES: MS-011, MS-012
7. TASKS IN SCOPE: TASK-050, TASK-051, TASK-052, TASK-053
8. USER STORIES: STORY-005, STORY-007
9. REQUIREMENT IDS: REQ-006, REQ-008, REQ-010
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-050, TASK-051, TASK-052, TASK-053. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: backend/app/rules/{loader,engine}.py, rules/default_rules.yaml, backend/app/cases/service.py, backend/app/api/v1/cases.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-008, TEST-010, TEST-011.
16. ACCEPTANCE CRITERIA: Satisfy AC-006, AC-008, AC-010.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-06 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
