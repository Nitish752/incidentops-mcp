# PHASE-05 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P05-FIX`
**Required Inputs:** Defect list from `GAIS-P05-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P05-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-008, TEST-010, TEST-011` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
