# PHASE-05 Release Preparation & Verification Prompt
**Prompt ID:** `GAIS-P05-REL`
**Required Inputs:** Passing `GAIS-P05-TEST` report.

```text
1. Prepare release notes, `CHANGELOG.md` entry, Alembic migration notes, rollback steps, and Known Limitations for `v0.0.6-dev`.
2. Verify from a clean Docker Compose build (`docker compose up -d --build`) that services are healthy, migrations run, and `TEST-008, TEST-010, TEST-011` pass.
3. Assign Exit Gate status (`PASS`, `PASS WITH APPROVED LIMITATIONS`, `BLOCKED`, or `FAIL`) for Project Owner approval.
```
