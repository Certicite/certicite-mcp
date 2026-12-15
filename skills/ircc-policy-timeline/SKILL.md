---
name: ircc-policy-timeline
description: Compare point-in-time IRPA/IRPR sections, defined terms, and dated IRCC Program Delivery Instructions between an application date, refusal decision date, and today.
---

# IRCC Point-in-Time Policy Timeline

1. **Privacy First:** Remind the practitioner not to paste client names, UCIs, SINs, passport numbers, or application numbers.
2. **Confirm Key Dates & Scope:** Confirm the **application date**, **decision date**, language (`en` or `fr`), and relevant program (`study_permit`, `trv`, `work_permit`, `biometrics`, `pr`, `hc`, `sponsorship`) or statutory section.
3. **Check Statute Text & Definitions:**
   - Call `search_legislation_pit` for each IRPA/IRPR section at the application date, decision date, and today (`as_of_date`).
   - If the practitioner does not know which section applies, find it first with `search_legislation_text` (`act_code: "IRPA"` or `"IRPR"`).
   - Call `get_statute_definition` for key defined terms (remembering it returns current wording only; verify earlier dates via `search_legislation_pit`).
4. **Check Dated IRCC Policy (`search_ircc_pdis`):**
   - Call `search_ircc_pdis` for each relevant date (`as_of_date`) using a few exact topic words and `program`.
   - Pass a returned `pdi_slug` when you need the full text of a policy page as it stood on a specific date.
5. **Highlight Changes & Warnings:**
   - Summarize exact substantive changes between dates in chronological order.
   - Explicitly surface any `LAW_CHANGED_SINCE_DECISION` or `PDI_PRE_COVERAGE_DATE` warnings returned in `limitations` (PDI snapshots start 2026-12-01; earlier policy wording cannot be verified from snapshots).
   - Always link to the official Justice Laws and canada.ca pages (short excerpts only) and label the output **"Draft for licensed professional review — not legal advice."**
