# PHASE-10 Defect Fix & Remediation Prompt
**Prompt ID:** `GAIS-P10-FIX`
**Required Inputs:** Defect list from `GAIS-P10-REV`.

```text
Fix ALL Blocker and High-severity defects from `GAIS-P10-REV`.
For each defect:
1. Apply minimal, scoped fix.
2. Add a dedicated regression test.
3. Re-run `TEST-REL-002` and paste actual output.
4. Record any remaining Medium/Low defects honestly as Known Limitations.
```
