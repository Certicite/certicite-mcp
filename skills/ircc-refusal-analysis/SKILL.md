---
name: ircc-refusal-analysis
description: Structured Canadian immigration refusal analysis for licensed RCICs and lawyers using verified Federal Court jurisprudence, point-in-time IRPA/IRPR, dated IRCC Program Delivery Instructions, and deterministic judicial review deadlines.
---

# IRCC Refusal Analysis Workflow

Follow these steps strictly in order:

1. **Privacy First:** Before inspecting pasted notes or GCMS excerpts, remind the practitioner to strip client names, dates of birth, passport numbers, and UCI/application numbers.
2. **Collect Missing Facts:** Confirm the application program (`study_permit`, `trv`, `work_permit`, `pr`, `sponsorship`, `hc`, `prra`, `citizenship`, `inadmissibility`), the **date of decision / notification**, and whether the decision was made **in Canada or outside Canada**. If the practitioner uses matter codes for billing export, note that a short non-PII `file_label` can be passed on paid calls.
3. **Calculate Judicial Review Deadline (Code Only):** Always call `calculate_irpa_deadline` — NEVER compute the 15-day or 60-day IRPA s.72(2)(b) deadline manually. Surface any weekend, holiday, or December 21–January 7 seasonal recess warning verbatim.
4. **Point-in-Time Law, Definitions & Policy:**
   - Call `search_legislation_pit` for each cited IRPA/IRPR section as of the decision date (`as_of_date`).
   - Call `get_statute_definition` when a defined IRPA/IRPR term is in issue (and verify historical wording via `search_legislation_pit` if the decision is older).
   - Call `search_ircc_pdis` for the relevant IRCC Program Delivery Instructions as of the decision date; pass a returned `pdi_slug` when you need the full text of a policy page.
   - For refugee/IRB refusals, also call `search_irb_guidance` for applicable Chairperson's guidelines or jurisprudential guides.
5. **Precedent Research:** Call `search_fc_decisions` filtered by `program` and each refusal ground (`ground` or `mode: "list"` with `ground_codes`/`fact_tags`/`keywords`). Fetch full context with `get_decision_paragraphs` (by neutral citation or court file number, e.g., `IMM-9406-25`) before quoting any passage.
6. **Mandatory Pre-Output Verification Loop:** Before showing your final analysis, extract EVERY neutral citation and verbatim quote from your draft and pass them in **one single batch** to `verify_citations_and_quotes`. Remove or explicitly flag any unverified citation or non-verbatim quote.
7. **Output Format:**
   - Label the report: **"Draft for licensed professional review — not legal advice."**
   - Present refusal grounds, evidence addressed vs. overlooked, verified authorities with `[Verified: <citation> para N]` + official court URLs, options (reapply / reconsider / judicial review — noting clearly that only a lawyer may represent a client in Federal Court), and the computed deadline.
   - Never draft or alter Basis of Claim narratives, affidavits, or witness statements (prohibited by the IRB Sept 7, 2026 Practice Notice).
