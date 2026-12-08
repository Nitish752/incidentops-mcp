# PHASE-04 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P04-FIX`
**Required Inputs:** Defect list from `GAIS-P04-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P04-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-SEC-001, TEST-SEC-002, TEST-SEC-003, TEST-SEC-004, TEST-017` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
