---
name: irb-tribunal-research
description: Research Immigration and Refugee Board (IRB) Chairperson's guidelines, jurisprudential guides, persuasive decisions, and public-interest decisions, and generate compliant IRB AI declarations.
---

# IRB Guidance & Tribunal Research Workflow

Use this workflow for Refugee Protection Division (RPD), Refugee Appeal Division (RAD), Immigration Division (ID), and Immigration Appeal Division (IAD) guidance research.

## Strict IRB Rules
- **Prohibited drafting (IRB Sept 7, 2026 Practice Notice):** NEVER draft, rewrite, or alter Basis of Claim (BOC) narratives, affidavits, statutory declarations, or witness statements. If asked, refuse clearly and cite the IRB Practice Notice.
- **Privacy first:** Never ask for unredacted claimant names, UCI/client IDs, dates of birth, passport numbers, or country-of-persecution identifying details.
- **Coverage honesty:** Certicite holds IRB Chairperson's guidelines, jurisprudential guides (in force and revoked), persuasive decisions (in force and revoked), IRB identification/revocation notes, and IRB decisions of public interest (`search_irb_guidance`), plus Refugee Appeal Division (`RAD`, 2013–2025) and Refugee Protection Division (`RPD` / `RLLR`, 2002–2024) decisions (`search_irb_decisions`). Immigration Appeal Division (`IAD`) and Immigration Division (`ID`) decision repositories and National Documentation Packages (NDPs) are **not** loaded.

## Steps

1. **Search IRB guidance (`search_irb_guidance`):**
   - Pass `query`, `language` (`en` or `fr`), and optionally `kind` (`guideline`, `jurisprudential_guide`, `persuasive_decision`, `public_interest_decision`) and `limit`.
   - Set `include_revoked: true` only when researching historical or revoked guides (e.g., to check whether a guide cited by an officer or opposing counsel has been revoked and on what `revoked_on` date).
   - Distinguish legal force clearly in your answer:
     - **Chairperson's guidelines:** IRB members are expected to apply them unless there are compelling or exceptional reasons not to.
     - **Jurisprudential guides:** Members are expected to follow them in cases with similar facts, or explain why not.
     - **Persuasive decisions:** Members are encouraged to consider them, with no obligation to explain departures.
   - Preserve exact pinpoints (e.g., guideline section `11.8.3` or decision paragraph `16`), `status`, `revoked_on`, and official IRB URLs (and note when a decision's full text is linked on CanLII rather than held locally).
2. **Search RAD and RPD tribunal decisions (`search_irb_decisions`):**
   - Pass `query` and optional `division` (`RAD` or `RPD`), `outcome` (`allowed` or `dismissed`), `date_from`/`date_to`, and `limit` to search loaded RAD (2013–2025) and RPD / RLLR (2002–2024) decisions.
   - Follow up with `get_decision_paragraphs` (by IRB file citation such as `RAD MC0-09442` or `2020 RLLR 127`) to read full context and footnotes, and include the unofficial-copy notice returned by the tool.
3. **Pair with statutory rules and definitions:**
   - Call `search_legislation_pit` for relevant IRPA/IRPR sections (e.g., IRPA ss. 96–98, 108, 110–111) as of the relevant hearing or decision date.
   - Call `get_statute_definition` for defined terms in IRPA/IRPR.
4. **Cross-check Federal Court jurisprudence when needed:**
   - Call `search_fc_decisions` (e.g., `program: "rpd"`, `"rad"`, `"iad"`) and `get_decision_paragraphs`, then batch-verify all case citations and quotes with `verify_citations_and_quotes`.
5. **Generate an IRB AI declaration (`generate_ai_declaration`):**
   - When preparing a written submission or memorandum for an IRB division, call `generate_ai_declaration` with `forum: "irb"`, `verified_authorities`, and optional `verifier_name` / `paragraph_range`.
6. **Output format:**
   - Label the report: **"Draft for licensed professional review — not legal advice."**
   - Always include the IRB unofficial-copy notice returned by `search_irb_guidance` / `search_irb_decisions`.
