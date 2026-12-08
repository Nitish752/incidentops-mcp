# PHASE-08 Implementation Prompt — Integration, End-to-End Testing & Performance
**Prompt ID:** `GAIS-P08-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.8-dev (PHASE-07)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-08 — Integration, End-to-End Testing & Performance. Target Release Tag: v0.0.9-dev.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 05_TESTING_AND_EVALUATION/TEST_STRATEGY.md, 05_TESTING_AND_EVALUATION/EVALUATION_FRAMEWORK.md, 05_TESTING_AND_EVALUATION/PERFORMANCE_REQUIREMENTS.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.8-dev (PHASE-07) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-009
6. MILESTONES: MS-017, MS-018
7. TASKS IN SCOPE: TASK-080, TASK-081, TASK-082, TASK-083
8. USER STORIES: STORY-001..STORY-010
9. REQUIREMENT IDS: REQ-018, REQ-019, REQ-020, REQ-023
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-080, TASK-081, TASK-082, TASK-083. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: fixtures/scenarios/, backend/app/cli.py, tests/perf/benchmark.py, tests/reliability/test_faults.py
15. TEST REQUIREMENTS: Write & execute tests covering TEST-018, TEST-PERF-001, TEST-PERF-002, TEST-REL-001.
16. ACCEPTANCE CRITERIA: Satisfy AC-018.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-09 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
