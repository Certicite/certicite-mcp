---
name: canadian-legislation-research
description: Research exact statutory and regulatory provisions across federal Canadian law (including the Constitution Acts and Charter), all ten provinces, Yukon, and Northwest Territories using Certicite's official legislation tools.
---

# Canadian Legislation Research Workflow

Use this workflow whenever a practitioner asks for the text, meaning, or cross-references of a Canadian Act, regulation, rule of court, code of practice, or constitutional provision.

## Coverage & Limits
- **Loaded jurisdictions:** Federal (`CA`, including the Constitution Acts, 1867 to 1982 and the Charter), Ontario (`ON`), Quebec (`QC`), British Columbia (`BC`, English only), Alberta (`AB`, including Codes of Practice and Regional Plans' Regulatory Details), Saskatchewan (`SK`), Manitoba (`MB`), Nova Scotia (`NS`), New Brunswick (`NB`, including Rules of Court), Newfoundland and Labrador (`NL`, consolidated to 2026-07-07), Prince Edward Island (`PE`), Yukon (`YT`, English and French), and Northwest Territories (`NT`, English and French).
- **Point-in-time history:** Only `IRPA` and `IRPR` store historical past wordings (since 2003-01-01 / 2006-03-22). All other Acts and regulations return their current wording in force (plus Alberta, Manitoba, and Newfoundland and Labrador not-in-force texts explicitly marked `[Not in force]`).
- **Unloaded jurisdictions:** If a practitioner asks for Nunavut (`NU`) legislation, state clearly that it is not loaded in Certicite and do not recite statutory text from memory.

## Steps

1. **Resolve the `act_code` first (`find_legislation`):**
   - For `IRPA` and `IRPR`, you may pass `act_code: "IRPA"` or `"IRPR"` directly.
   - For any other Act or regulation, call `find_legislation` with words of the English or French title or the citation (e.g., `"Criminal Code"`, `"Residential Tenancies Act"`, `"O. Reg. 516/06"`, `"SOR/98-106"`, `"Alta. Reg. 133/2025"`, `"N.B. Reg. 84-295"`), optionally filtered by `jurisdiction` (`CA`, `ON`, `QC`, `BC`, `AB`, `SK`, `MB`, `NS`, `NB`, `NL`, `PE`, `YT`, `NT`) and `kind` (`act` or `regulation`).
2. **Search inside statutory text when the section number is unknown (`search_legislation_text`):**
   - Call `search_legislation_text` with key English or French words (diacritic-insensitive; exact all-word matches rank first ignoring common EN/FR stopwords, and when few substantive Act sections match every word, closely related sections matching key word pairs are included and flagged with `SOME_WORDS` and `partial_match: true`).
   - Filter by `jurisdiction`, `act_code` (to search inside one Act), or `language` (`en` or `fr`) to narrow results.
   - This tool returns excerpts only — always follow up with `search_legislation_pit` to read the complete section before quoting or advising.
3. **Read the exact section (`search_legislation_pit`):**
   - Pass `act_code`, `section_num` (e.g., `"72"`, `"216"`, `"Sched. 2, s. 25"`, `"Sched. 1"`, `"Sched. A, Art. 3, s. 1"` (a section of an Article of a convention in a schedule; `"Sched. A, Art. 3"` is the Article text before its sections), `"Preamble"`, `"Form 301"`, `"Order"`, `"Text"` (a regulation with no numbered section), `"p. 3"` (a page of a Nova Scotia regulation), or `"12 [2]"` (a repeated number)), `language` (`en` or `fr`), and `as_of_date` (`YYYY-MM-DD`, essential for IRPA/IRPR historical lookups).
   - If a long section is paginated, check the returned part count and request subsequent `part` numbers (`2`, `3`, …) as needed before summarizing.
   - For current federal sections, inspect the returned `links` array to see sections that the provision cites and sections that cite it.
   - Always surface any `[Not in force]` marker, `LAW_CHANGED_SINCE_DECISION` warning, `in_force_notes`, and the Crown copyright / unofficial-copy `notice`.
4. **Look up defined terms in IRPA/IRPR (`get_statute_definition`):**
   - When interpreting defined immigration terms (e.g., `"dependent child"`, `"common-law partner"`, `"enfant à charge"`), call `get_statute_definition` to retrieve the exact current definition, section number, and `applies_in` scope.
   - For a past decision date, follow up with `search_legislation_pit` using `as_of_date` to confirm whether the definition differed on that date.
5. **Present the result accurately:**
   - Quote statutory wording verbatim from tool output only, include the `as_of_date`, include the `official_url`, and preserve all copyright and currency notices.
   - Label output: **"Draft for licensed professional review — not legal advice."**
