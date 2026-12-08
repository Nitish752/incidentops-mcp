# PHASE-01 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P01-REL`
**Required Inputs:** Passing `GAIS-P01-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.2-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-001, TEST-002, TEST-003` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
