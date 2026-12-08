# PHASE-06 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P06-FIX`
**Required Inputs:** Defect list from `GAIS-P06-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P06-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-013, TEST-014, TEST-SEC-002` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
