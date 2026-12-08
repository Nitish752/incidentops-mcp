# PHASE-09 Implementation Prompt — Production Hardening & Release Candidate
**Prompt ID:** `GAIS-P09-IMPL`
**Required Inputs:** `PROMPT_00_MASTER_DEVELOPMENT`, `PROMPT_01_PROJECT_CONTEXT_AND_RULES`, previous handoff (`v0.0.9-dev (PHASE-08)`), current repo state.

```text
1. PHASE IDENTITY & OBJECTIVE: PHASE-09 — Production Hardening & Release Candidate. Target Release Tag: v0.1.0-rc1.
2. REQUIRED PROJECT CONTEXT: Apply GAIS-MASTER-00 and GAIS-CTX-01 strictly.
3. DOCUMENTATION TO READ FIRST: 05_TESTING_AND_EVALUATION/SECURITY_TEST_PLAN.md, 05_TESTING_AND_EVALUATION/RELEASE_ACCEPTANCE_CRITERIA.md, 04_MCP_AND_SECURITY/THREAT_MODEL.md
4. REQUIRED PREVIOUS-PHASE RELEASE: v0.0.9-dev (PHASE-08) (verify Handoff Report PASS before starting).
5. RELEVANT EPICS: EPIC-009
6. MILESTONES: MS-019, MS-020
7. TASKS IN SCOPE: TASK-090, TASK-091, TASK-092
8. USER STORIES: All Stories
9. REQUIREMENT IDS: REQ-014, REQ-021, REQ-024
10. ARCHITECTURE CONSTRAINTS: Stay within approved modular FastAPI + PostgreSQL 16 + Next.js + MCP Python SDK (`mcp>=1.2,<2.0`) architecture. Keep total Docker Compose RAM <= 3,584 MB.
11. SECURITY REQUIREMENTS: Enforce pre-persistence redaction, parameterized SQL, RBAC outside LLM, and untrusted-data framing.
12. DATA & API CONTRACTS: Follow `EVENT_SCHEMA.md` v1.0 and `API_SPECIFICATION.md`.
13. IMPLEMENTATION INSTRUCTIONS:
    Step 1: Inspect repo (`git status`, directory tree, existing tests). Output implementation plan.
    Step 2: Implement ONLY TASK-090, TASK-091, TASK-092. Keep changes scoped; add/update Alembic migrations and unit/integration tests.
14. EXPECTED FILES / MODULES: Dockerfiles (non-root hardening), .github/workflows/security.yml, artifacts/rc1_verification/
15. TEST REQUIREMENTS: Write & execute tests covering TEST-SEC-001..004, TEST-REL-002.
16. ACCEPTANCE CRITERIA: Satisfy AC-003, AC-009, AC-014, AC-018.
17. EXPECTED DELIVERABLES: Working scoped code, passing tests, updated docs/migrations.
18. EVIDENCE TO PRODUCE: Actual `pytest` / CI output, git diff summary, RAM/health check output.
19. PROHIBITED ACTIONS: Do NOT implement PHASE-10 features, add Kafka/ES/K8s, or fabricate test outputs.
20. COMPLETION REPORT FORMAT: Use `08_TEMPLATES_AND_CHECKLISTS/IMPLEMENTATION_STATUS_TEMPLATE.md`.
```
