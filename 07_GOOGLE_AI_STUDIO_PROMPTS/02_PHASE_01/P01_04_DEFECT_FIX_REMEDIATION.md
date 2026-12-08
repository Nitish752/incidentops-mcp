# PHASE-01 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P01-FIX`
**Required Inputs:** Defect list from `GAIS-P01-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P01-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-001, TEST-002, TEST-003` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
