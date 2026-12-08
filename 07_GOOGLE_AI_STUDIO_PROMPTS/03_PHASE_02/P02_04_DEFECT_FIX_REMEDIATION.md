# PHASE-02 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P02-FIX`
**Required Inputs:** Defect list from `GAIS-P02-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P02-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-004, TEST-005, TEST-016, TEST-SEC-001` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
