# PHASE-00 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P00-REL`
**Required Inputs:** Passing `GAIS-P00-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.1-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-PERF-001, TEST-REL-002` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
