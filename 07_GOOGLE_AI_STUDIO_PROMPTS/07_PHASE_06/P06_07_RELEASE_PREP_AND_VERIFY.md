# PHASE-06 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P06-REL`
**Required Inputs:** Passing `GAIS-P06-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.7-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-013, TEST-014, TEST-SEC-002` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
