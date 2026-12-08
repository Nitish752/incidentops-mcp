# PHASE-10 Implementation Prompt — Open-Source Release & Developer Experience
**Prompt ID:** `GAIS-P10-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.1.0-rc1 (PHASE-09)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-10 — Open-Source Release & Developer Experience. Target Release Tag: v0.1.0.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 06_IMPLEMENTATION_AND_RELEASE/RELEASE_PLAN.md, 06_IMPLEMENTATION_AND_RELEASE/README.md, 06_IMPLEMENTATION_AND_RELEASE/LICENSE
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.1.0-rc1 (PHASE-09) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-009
6. MILESTONES: MS-021, MS-022
7. TASKS IN SCOPE: TASK-093, TASK-094, TASK-095
8. USER STORIES: All Stories
9. REQUIREMENT IDS: REQ-018, REQ-024
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-093, TASK-094, TASK-095. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: README.md, DEVELOPMENT_GUIDE.md, CONTRIBUTING.md, LICENSE, SECURITY.md, CHANGELOG.md, git tag v0.1.0
15. TEST REQUIREMENTS: Write & execute tests covering TEST-REL-002.
16. ACCEPTANCE CRITERIA: Satisfy AC-018.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement COMPLETE (GA) features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
