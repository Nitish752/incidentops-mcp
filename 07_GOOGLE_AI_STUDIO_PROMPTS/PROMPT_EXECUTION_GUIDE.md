# Google AI Studio Prompt Execution Guide

## How to Run Each Phase Without Drift
1. **Start Every Session:** Paste `GAIS-MASTER-00` (`PROMPT_00_MASTER_DEVELOPMENT.md`) and `GAIS-CTX-01` (`PROMPT_01_PROJECT_CONTEXT_AND_RULES.md`) as system/context instructions.
2. **Step 1–2 (Implement):** Run `PXX_01_PHASE_IMPLEMENTATION.md` (or `PXX_02_MILESTONE_IMPLEMENTATION.md` for smaller chunks).
3. **Step 3–4 (Review & Fix):** Open a fresh review turn/chat with `PXX_03_PHASE_REVIEW.md`, then remediate with `PXX_04_DEFECT_FIX_REMEDIATION.md`.
4. **Step 5–6 (Harden & Test):** Run `PXX_05_SECURITY_HARDENING.md` and `PXX_06_REGRESSION_AND_ACCEPTANCE.md`.
5. **Step 7–10 (Release, Gate & Handoff):** Run `PXX_07_RELEASE_PREP_AND_VERIFY.md`, obtain Project Owner gate approval, then generate `PXX_08_NEXT_PHASE_HANDOFF.md` before starting `PHASE-(XX+1)`.
