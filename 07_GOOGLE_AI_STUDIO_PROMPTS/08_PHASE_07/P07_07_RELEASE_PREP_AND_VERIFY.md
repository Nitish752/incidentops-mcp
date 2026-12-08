# PHASE-07 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P07-REL`
**Required Inputs:** Passing `GAIS-P07-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.8-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-012, TEST-015, TEST-SEC-002` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
