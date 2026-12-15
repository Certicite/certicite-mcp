---
name: ircc-brief-audit
description: Audit a draft Canadian legal submission, reconsideration letter, or Federal Court memorandum for fabricated citations, mismatched styles of cause, altered quotes, unsupported propositions, and AI declaration compliance.
---

# Legal Brief & Citation Audit Workflow

1. **Privacy First:** Remind the practitioner to redact client identifiers (names, UCIs, SINs, passport numbers, application numbers) before pasting a draft. If they track usage per client file, pass a short non-PII `file_label` on paid calls.
2. **Extract All Authorities:** Parse every neutral citation (EN `FC`/`FCA`/`SCC`/provincial codes such as `NLCA` or FR `CF`/`CAF`/`CSC`), style of cause, paragraph number, verbatim quotation, and stated outcome from the user's draft. Also note any statutory provisions quoted in the draft.
3. **Batch Deterministic Verification (`verify_citations_and_quotes`):**
   - Send **all** extracted citations and quotes in **one single call** to `verify_citations_and_quotes` (up to 250 items per call — never call once per citation).
   - For statutory quotes in the draft, verify the exact wording with `search_legislation_pit` (using `find_legislation` first for non-IRPA/IRPR Acts).
   - **Treatment caveat:** Certicite does not determine legal treatment (followed, distinguished, or overturned) and does not hold SCC or FCA decisions. Mark treatment as `Not Checked` for each authority and remind the practitioner to check appeals and later treatment in a citator. Offer `get_case_treatment` as a starting point to list later Federal Court decisions that cite an authority.
4. **Optional Proposition Support Audit (`audit_proposition_support`, Pro / 5 credits per proposition):**
   - For high-stakes legal propositions, call `audit_proposition_support` to check whether the cited verbatim paragraph actually supports the proposition claimed in the draft.
5. **Never Rewrite Silently:** Present a clear Audit Table showing each authority's verdict (`Verified`, `Style Mismatch`, `Outcome Mismatch`, `Wrong Para`, `Quote Not Verbatim`, `Not Found in Corpus`, `Unloaded Court`), the draft text beside the verbatim official text, and the official court URL.
6. **Flag Corpus Discrepancies (`report_error`):** If an authority check reveals a suspected corpus error (rather than a draft error), offer to log it with `report_error` (no client PII).
7. **AI Declaration (`generate_ai_declaration`):** Ask whether the filing is for the **Federal Court** (May 7, 2024 Notice) or **IRB** (Sept 7, 2026 Practice Notice), then call `generate_ai_declaration` with the verified authorities list and human verifier placeholder.
8. **Output Label:** Mark the audit **"Draft for licensed professional review — not legal advice."**
