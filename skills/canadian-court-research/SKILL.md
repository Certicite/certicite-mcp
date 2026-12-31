---
name: canadian-court-research
description: Search Federal Court, Federal Court of Appeal and Supreme Court immigration decisions, IRB refugee decisions (RAD and RPD) and loaded provincial and territorial court decisions, read exact numbered paragraphs, inspect later citing cases, and flag data issues with Certicite.
---

# Canadian Court Case Research Workflow

Use this workflow when researching Federal Court immigration jurisprudence or provincial appellate case law loaded in Certicite.

## Coverage & Rules
- **Privacy first:** Never ask the user to paste unredacted client names, UCIs, SINs, passport numbers, or application numbers. Remind them to redact PII before sharing facts.
- **Loaded courts:** Federal Court (`FC` / `CF`, immigration from August 2019 with extracted reasons plus general decisions from 2003), Federal Court Trial Division (`FCT` / `CFPI`, 2001–2003), Federal Court of Appeal (`FCA` / `CAF`, from 2001), Supreme Court of Canada (`SCC` / `CSC`, from 1877 including historical `SCR`), Tax Court of Canada (`TCC` / `CCI`), Court Martial Appeal Court (`CMAC` / `CACM`), and 13 federal tribunals (`SST`, `CITT`, `TMOB`, `FPSLREB` and predecessors, `CHRT`, `CIRB`, `OHSTC`, `CT`, `TATC`, `CART`, `OIC`, `SCT`, `PSDPT`) via `search_fc_decisions` (pass `scope`: `federal_courts`, `immigration`, `federal_tribunals`, or `all`, or filter with `court`); loaded provincial/territorial courts (NL, BC, ON, NS, YT, NB, MB) and 20 Ontario tribunals (`ONTRIB`, including `ONLTB`, `ONSBT`, `ONLSTH`, `ONHRTO`, `ONLAT`, `ONLSTA`: the tool description lists all court codes) via `search_provincial_decisions`; IRB Refugee Appeal Division and Refugee Protection Division decisions (`RAD`, `RPD`) via `search_irb_decisions`. **Only immigration `FC` decisions carry extracted refusal reasons, and `mode: "list"` covers immigration `FC`/`FCA`/`SCC` only.**
- **Credit discipline:** Batch all citations and quotes into a single `verify_citations_and_quotes` call rather than calling it once per case. Pass `file_label` (a short non-PII matter code, never a client name) if the practitioner tracks usage by client file.

## Steps

1. **Choose the right search tool and mode:**
   - **Federal courts & tribunals (`search_fc_decisions`):**
     - Use `scope: "federal_courts"` (default: `FC`, `FCT`, `FCA`, `SCC`, `TCC`, `CMAC`), `scope: "immigration"` (immigration `FC`/`FCA`/`SCC` only), `scope: "federal_tribunals"` (13 federal tribunals), or `scope: "all"`.
     - Use `mode: "search"` (default) for semantic + keyword authority ranking with optional filters (`program`, `outcome`, `ground`, `date_from`, `date_to`, `language`, `limit`).
     - Use `mode: "list"` when the practitioner needs a **complete count or exhaustive list** of immigration `FC`/`FCA`/`SCC` decisions matching filters (`program`, `outcome`, `ground_codes`, `fact_tags`, `keywords`, `date_from`, `date_to`, `language`, `page`). Note: reason codes can occasionally be missing on a decision, so for exhaustive counts also combine a `keywords` list call with exact phrase variants (e.g., `["IRGC", "Revolutionary Guard", "Revolutionary Guards"]`).
     - Note `program: "mandamus"` matches delay / `no_refusal_yet` cases across all programs.
   - **Provincial/territorial decisions (`search_provincial_decisions`):**
     - Search loaded provincial courts (check `court` / `province` parameters, e.g., `province: "NL"`, `court: "NLCA"`). Do not claim coverage for unloaded provincial courts.
   - **IRB refugee decisions (`search_irb_decisions`):**
     - Search RAD and RPD decisions (`division`, `outcome`, `date_from`, `date_to`). For RPD, `outcome: "allowed"` means the claim was accepted. The text is the IRB's English version, and names of parties are replaced with XXXX.
2. **Read full context before quoting (`get_decision_paragraphs`):**
   - Pass a neutral citation (`"2025 FC 1837"`, `"2012 NLCA 8"`), a Federal Court file number (`"IMM-9406-25"`), or an IRB citation (`"RAD MC0-09442"`, `"2020 RLLR 127"`) or file number (`"MC0-09442"`).
   - Start at `para_start: 1` when you need the cover page (court file, decision date, judge, parties, and any **publication ban notice** — always preserve publication bans!).
   - To jump directly to relevant paragraphs in a long decision, call `get_decision_paragraphs` with `query` (returns matching paragraph numbers and passages).
   - If a court file number returns a list of multiple decisions, pick the right citation and call again.
3. **Check later citing decisions (`get_case_treatment`):**
   - Call `get_case_treatment` with a citation from the federal courts (`FC`, `FCT`, `FCA`, `SCC` including historical `SCR`, `TCC`, `CMAC`), federal tribunals, loaded provincial/territorial courts and Ontario tribunals, or IRB (`RAD`, `RPD`, `RLLR`) to list later decisions in that corpus that cite it, with citing paragraph numbers and snippets. Federal court lookups merge immigration and general federal court decisions; tribunal and provincial lookups search their own database only.
   - **Important limitation:** `get_case_treatment` does **not** determine whether a case was followed, distinguished, or overturned, and citations from other jurisdictions or unloaded courts are not included. Always read the citing paragraphs and remind the practitioner to check appeals and treatment in a citator.
4. **Verify before presenting (`verify_citations_and_quotes`):**
   - Before presenting your final research memo, call `verify_citations_and_quotes` **once** with every neutral citation, style of cause, paragraph number, verbatim quote, and claimed outcome in your draft.
   - Remove or explicitly flag any unverified citation, wrong paragraph, or non-verbatim quote.
5. **Flag confirmed data discrepancies (`report_error`):**
   - If a practitioner identifies a genuine citation, quote, outcome, treatment, point-in-time law, or deadline error in Certicite's corpus, call `report_error` with `citation_or_id`, `error_class`, and a redacted `note` (no client PII).
6. **Output format:**
   - Label the report: **"Draft for licensed professional review — not legal advice."**
   - Cite authorities as `[Verified: <citation> para N]` with official court URLs, `as_of_date`, and any publication-ban or coverage notices returned in `limitations`.
