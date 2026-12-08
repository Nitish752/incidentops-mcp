# PHASE-04 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P04-REL`
**Required Inputs:** Passing `GAIS-P04-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.5-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-SEC-001, TEST-SEC-002, TEST-SEC-003, TEST-SEC-004, TEST-017` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
