# Certicite Plugin for AI Assistants

Certicite connects your AI assistant to verified Canadian legal sources — federal statutes and regulations, all ten provinces (Ontario, Quebec, British Columbia, Alberta, Saskatchewan, Manitoba, Nova Scotia, New Brunswick, Newfoundland and Labrador, Prince Edward Island), Yukon, and Northwest Territories, Federal Court, Federal Court of Appeal, Supreme Court and provincial court decisions, IRCC Program Delivery Instructions, and IRB guidance — with deterministic citation, quote, and deadline verification.

## Install

- **Claude:** open **Settings → Connectors → Add custom connector** and paste `https://certicite.com/mcp`.
- **ChatGPT and Microsoft Copilot:** paste the same address. The steps are on `https://certicite.com/#connect`.

Then ask, for example:

- "Quote section 216 of the Immigration and Refugee Protection Regulations as in force today, with the official link."
- "Check every citation and quote in this draft against the official text."

## Remote MCP Endpoint

- **URL:** `https://certicite.com/mcp`
- **Access:** All 16 tools require sign-in. Enter your email when connecting to create a free account (50 statute and deadline calls a week). Case search, policy search, citation verification, proposition auditing and higher limits require a confirmed Canadian legal licence (lawyer, Quebec notary, licensed paralegal, RCIC, or eligible diploma student) and a paid plan. Confirm your licence at `https://certicite.com/signup`.

## Included Skills

| Skill | Focus | Tools Covered |
|---|---|---|
| `canadian-legislation-research` | Federal (including Constitution & Charter) and provincial/territorial (ON, QC, BC, AB, SK, MB, NS, NB, NL, PE, YT, NT) Acts and regulations | `find_legislation`, `search_legislation_text`, `search_legislation_pit`, `get_statute_definition` |
| `canadian-court-research` | Federal courts (FC, FCT, FCA, SCC/SCR, TCC, CMAC), 13 federal tribunals, IRB refugee decisions (RAD, RPD), loaded provincial/territorial courts, and 20 Ontario tribunals | `search_fc_decisions`, `search_provincial_decisions`, `search_irb_decisions`, `get_decision_paragraphs`, `get_case_treatment`, `report_error` |
| `ircc-brief-audit` | Batch citation, quote, outcome, and proposition-support verification plus AI declarations | `verify_citations_and_quotes`, `get_case_treatment`, `audit_proposition_support`, `generate_ai_declaration`, `report_error` |
| `ircc-refusal-analysis` | Structured immigration refusal analysis with deterministic JR deadlines and point-in-time law/policy | `calculate_irpa_deadline`, `search_legislation_pit`, `get_statute_definition`, `search_ircc_pdis`, `search_fc_decisions`, `get_decision_paragraphs`, `verify_citations_and_quotes` |
| `ircc-policy-timeline` | Point-in-time comparison of IRPA/IRPR and dated IRCC Program Delivery Instructions | `search_legislation_pit`, `search_ircc_pdis`, `get_statute_definition` |
| `irb-tribunal-research` | IRB Chairperson's guidelines, jurisprudential guides, persuasive decisions, and IRB AI declaration compliance | `search_irb_guidance`, `search_legislation_pit`, `get_statute_definition`, `generate_ai_declaration` |

## Core Verification Rules

1. **No PII in queries:** Never ask the user to paste unredacted client names, UCIs, SINs, passport numbers, or application numbers.
2. **Deterministic deadlines:** Never compute IRPA s.72(2)(b) judicial review deadlines in prose — always call `calculate_irpa_deadline`.
3. **Batch verification before output:** Call `verify_citations_and_quotes` once with all citations and quotes in a draft before showing authorities to the practitioner.
4. **IRB Practice Notice compliance:** Never draft or alter Basis of Claim (BOC) narratives, affidavits, or witness statements.
5. **Research aid only:** Certicite is a verification and research aid for licensed legal professionals, not legal advice. Practitioners remain responsible for confirming authorities against official sources before filing.

## Privacy, Terms & Support

- **Privacy & Compliance:** `https://certicite.com/privacy` (`https://certicite.com/trust`)
- **Terms of Use:** `https://certicite.com/terms`
- **Quebec Law 25 PIA Template:** `https://certicite.com/law25-pia`
- **Support:** `https://certicite.com/support` (`hello@certicite.com`)

## License

The plugin manifests, skills, icons, and documentation in this repository are licensed under the [MIT License](LICENSE). Use of the remote Certicite service (`https://certicite.com/mcp`) and its legal texts is governed by [Certicite Terms of Use](https://certicite.com/terms) and the applicable official notices of the issuing courts and governments.
