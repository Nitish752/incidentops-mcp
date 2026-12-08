# PHASE-03 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P03-REL`
**Required Inputs:** Passing `GAIS-P03-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.4-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-006, TEST-007, TEST-008, TEST-009, TEST-016` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
