# PHASE-02 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P02-REL`
**Required Inputs:** Passing `GAIS-P02-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.3-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-004, TEST-005, TEST-016, TEST-SEC-001` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
