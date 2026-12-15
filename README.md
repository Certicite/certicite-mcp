# Certicite Plugin for AI Assistants

Certicite connects your AI assistant to verified Canadian legal sources — federal, Ontario, Alberta, and New Brunswick statutes and regulations, Federal Court and provincial court decisions, IRCC Program Delivery Instructions, and IRB guidance — with deterministic citation, quote, and deadline verification.

## Remote MCP Endpoint

- **URL:** `https://certicite.com/mcp`
- **Access:** Free statute and deadline lookups work immediately. Case search, policy search, citation verification, and proposition auditing require a verified practitioner account (Canadian lawyer, Quebec notary, licensed paralegal, RCIC, or eligible diploma student). Sign up at `https://certicite.com/signup`.

## Included Skills

| Skill | Focus | Tools Covered |
|---|---|---|
| `canadian-legislation-research` | Federal (including Constitution & Charter), Ontario, Alberta, and New Brunswick Acts and regulations | `find_legislation`, `search_legislation_text`, `search_legislation_pit`, `get_statute_definition` |
| `canadian-court-research` | Federal Court immigration jurisprudence and loaded provincial appellate decisions | `search_fc_decisions`, `search_provincial_decisions`, `get_decision_paragraphs`, `get_case_treatment`, `report_error` |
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
- **Support:** `hello@certicite.com`

## License

The plugin manifests, skills, icons, and documentation in this repository are licensed under the [MIT License](LICENSE). Use of the remote Certicite service (`https://certicite.com/mcp`) and its legal texts is governed by [Certicite Terms of Use](https://certicite.com/terms) and the applicable official notices of the issuing courts and governments.
