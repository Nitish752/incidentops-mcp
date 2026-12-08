# PHASE-09 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P09-REL`
**Required Inputs:** Passing `GAIS-P09-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.1.0-rc1`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-SEC-001..004, TEST-REL-002` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
