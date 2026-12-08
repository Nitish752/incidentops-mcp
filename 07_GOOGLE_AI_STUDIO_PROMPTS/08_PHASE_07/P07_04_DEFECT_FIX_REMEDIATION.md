# PHASE-07 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P07-FIX`
**Required Inputs:** Defect list from `GAIS-P07-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P07-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-012, TEST-015, TEST-SEC-002` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
