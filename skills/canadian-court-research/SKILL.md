---
name: canadian-court-research
description: Search Federal Court immigration decisions and loaded provincial appellate decisions, read exact numbered paragraphs, inspect later citing cases, and flag data issues with Certicite.
---

# Canadian Court Case Research Workflow

Use this workflow when researching Federal Court immigration jurisprudence or provincial appellate case law loaded in Certicite.

## Coverage & Rules
- **Privacy first:** Never ask the user to paste unredacted client names, UCIs, SINs, passport numbers, or application numbers. Remind them to redact PII before sharing facts.
- **Loaded courts:** Federal Court immigration decisions (`FC` / `CF`, 2020 to present) via `search_fc_decisions`, and loaded provincial/territorial courts (currently `NLCA`) via `search_provincial_decisions`. **Supreme Court of Canada (`SCC`) and Federal Court of Appeal (`FCA`) decisions are not loaded.**
- **Credit discipline:** Batch all citations and quotes into a single `verify_citations_and_quotes` call rather than calling it once per case. Pass `file_label` (a short non-PII matter code, never a client name) if the practitioner tracks usage by client file.

## Steps

1. **Choose the right search tool and mode:**
   - **Federal Court immigration decisions (`search_fc_decisions`):**
     - Use `mode: "search"` (default) for semantic + keyword authority ranking with optional filters (`program`, `outcome`, `ground`, `date_from`, `date_to`, `language`, `limit`).
     - Use `mode: "list"` when the practitioner needs a **complete count or exhaustive list** matching filters (`program`, `outcome`, `ground_codes`, `fact_tags`, `keywords`, `date_from`, `date_to`, `language`, `page`). Note: reason codes can occasionally be missing on a decision, so for exhaustive counts also combine a `keywords` list call with exact phrase variants (e.g., `["IRGC", "Revolutionary Guard", "Revolutionary Guards"]`).
     - Note `program: "mandamus"` matches delay / `no_refusal_yet` cases across all programs.
   - **Provincial/territorial decisions (`search_provincial_decisions`):**
     - Search loaded provincial courts (check `court` / `province` parameters, e.g., `province: "NL"`, `court: "NLCA"`). Do not claim coverage for unloaded provincial courts.
2. **Read full context before quoting (`get_decision_paragraphs`):**
   - Pass a neutral citation (`"2025 FC 1837"`, `"2012 NLCA 8"`) or a Federal Court file number (`"IMM-9406-25"`).
   - Start at `para_start: 1` when you need the cover page (court file, decision date, judge, parties, and any **publication ban notice** — always preserve publication bans!).
   - To jump directly to relevant paragraphs in a long decision, call `get_decision_paragraphs` with `query` (returns matching paragraph numbers and passages).
   - If a court file number returns a list of multiple decisions, pick the right citation and call again.
3. **Check later citing decisions (`get_case_treatment`):**
   - Call `get_case_treatment` with any `FC`, `FCA`, or `SCC` citation to list later Federal Court decisions in the corpus that cite it, with citing paragraph numbers and snippets.
   - **Important limitation:** `get_case_treatment` lists citing Federal Court cases only — it does **not** determine whether a case was followed, distinguished, or overturned, and FCA/SCC appeals are not loaded. Always read the citing paragraphs and remind the practitioner to check appeals and treatment in a citator.
4. **Verify before presenting (`verify_citations_and_quotes`):**
   - Before presenting your final research memo, call `verify_citations_and_quotes` **once** with every neutral citation, style of cause, paragraph number, verbatim quote, and claimed outcome in your draft.
   - Remove or explicitly flag any unverified citation, wrong paragraph, or non-verbatim quote.
5. **Flag confirmed data discrepancies (`report_error`):**
   - If a practitioner identifies a genuine citation, quote, outcome, treatment, point-in-time law, or deadline error in Certicite's corpus, call `report_error` with `citation_or_id`, `error_class`, and a redacted `note` (no client PII).
6. **Output format:**
   - Label the report: **"Draft for licensed professional review — not legal advice."**
   - Cite authorities as `[Verified: <citation> para N]` with official court URLs, `as_of_date`, and any publication-ban or coverage notices returned in `limitations`.
