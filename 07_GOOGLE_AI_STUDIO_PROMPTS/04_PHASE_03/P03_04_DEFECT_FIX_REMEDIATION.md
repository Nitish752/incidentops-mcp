# PHASE-03 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P03-FIX`
**Required Inputs:** Defect list from `GAIS-P03-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P03-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-006, TEST-007, TEST-008, TEST-009, TEST-016` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
