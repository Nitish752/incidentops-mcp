# Release Verification Checklist — [vX.Y.Z]
- [ ] Clean-room `docker compose up --build` succeeds within `<= 3,584 MB` RAM
- [ ] `alembic upgrade head` & `alembic downgrade -1` verified
- [ ] `pytest` (unit + integration + security + MCP Inspector) 100% pass
- [ ] `pip-audit`, `npm audit`, `bandit`, `gitleaks` show 0 Critical/High issues
- [ ] `CHANGELOG.md`, known limitations, and rollback steps updated
- [ ] Project Owner sign-off recorded in `RELEASE_EVIDENCE_REGISTER.md`
