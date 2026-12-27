# Trust Center Research Corpus — Index

Point-in-time background research compiled on `2026-07-20` (committed to this repository on `2026-10-30`) to inform Onetime Secret (OTS) policy and trust-centre decisions. For how dated research runs fit into the repository, see [docs/research/README.md](../../README.md).

**Scope and status:** These files are internal background notes and verbatim external source excerpts, not OTS policy text or published site content. All substantive quotes include their source URL and access date (`2026-07-20`); unverified search-snippet items are flagged inline.

**Where to start:** Read the [July synthesis and time-window table](./05-clause-patterns.md), then follow links into files `01`–`04` for source excerpts. Before citing a finding, check the [December 26 citation guide](../20261226-trust-center-verification-and-gaps.md#citation-guide) for corrections, replacement sources and open questions.

## Files

| File | Contents | Coverage |
|---|---|---|
| [00-INDEX.md](./00-INDEX.md) | Scope, file map, quick answers, decision hooks, verification log, and gap reports | Index |
| [01-tooling-landscape.md](./01-tooling-landscape.md) | Commercial trust-center platforms (SafeBase/Drata, Conveyor, Vanta, Secureframe, Whistic, OneTrust, TrustCloud, Sprinto, Scytale, Anecdotes, HyperComply, Oneleet, Thoropass, Delve), open-source options (Probo, Comp AI, Kodus, sbomify, opentrust, verity, bounded-systems), and the March 2026 Delve scandal | 15 commercial, 7 OSS/DIY |
| [02-trust-center-terms.md](./02-trust-center-terms.md) | Verbatim terms, disclaimers, and precedence language from live trust centers and platform Terms of Use (OpenAI, Salesforce, Atlassian, GitLab, Datadog, Zoom, Slack, Stripe, Cloudflare, Twilio, HashiCorp, Notion, PagerDuty, Vercel, PostHog, Palo Alto Networks, Drata, Vanta, Secureframe, ZenGRC, Lev, 37signals, Fathom Analytics, Plausible, Buttondown, Bear Blog) | ~30 organizations |
| [03-subprocessor-practices.md](./03-subprocessor-practices.md) | Data Processing Agreement (DPA) subprocessor clauses and list pages: notice windows, objection rights, deemed consent, emergency carve-outs, GDPR Art. 28(2) text, and errors/omissions findings | ~27 organizations |
| [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md) | Vulnerability Disclosure Policy (VDP) safe-harbor texts (disclose.io, CISA, DOJ, HackerOne, GitHub), transparency practices (GitLab, Buffer, PostHog, Mozilla, Cloudflare, Proton, Mailfence), warrant canaries, breach windows, VDP SLAs, corrections policies (AFFiNE), RFC 9116, and the `github/site-policy` PR process | ~40 sources |
| [05-clause-patterns.md](./05-clause-patterns.md) | **Start here.** Cross-cutting synthesis across five research questions, master time-window table, undocumented market gaps, and spot-verification results | Synthesis |

## Quick answers

- **Best trust-center precedence and accuracy clause in the wild:** Lev (see Section 1 of [05-clause-patterns.md](./05-clause-patterns.md) and the Lev entry in [02-trust-center-terms.md](./02-trust-center-terms.md); verified verbatim).
- **Only standalone visitor-facing trust-center Terms of Use documents:** Drata and Vanta (see Section 1 of [05-clause-patterns.md](./05-clause-patterns.md) and [01-tooling-landscape.md](./01-tooling-landscape.md)). Vanta caps external visitor liability at `$100.00`.
- **Whether posting to a subprocessor page counts as notice:** Explicitly yes at Stripe and Sitecore; GitLab treats its subscription email as formal written notice and commits not to engage a new subprocessor until the 30-day window expires (see Section 4 of [05-clause-patterns.md](./05-clause-patterns.md) and [03-subprocessor-practices.md](./03-subprocessor-practices.md)).
- **Subprocessor notice-window market range:** 7 days to 6 months, with 30 days as the dominant convention (full table in [03-subprocessor-practices.md](./03-subprocessor-practices.md#notice-windows-found) and Section 5 of [05-clause-patterns.md](./05-clause-patterns.md)). GDPR Art. 28(2) sets no day count (see the GDPR Art. 28(2) section of [03-subprocessor-practices.md](./03-subprocessor-practices.md)).
- **Public corrections to subprocessor lists:** [Buttondown](./03-subprocessor-practices.md#buttondown) added missing entries (March 16, 2026). The December follow-up also found [fremforge's corrections to vendor certification claims](../20261226-trust-center-verification-and-gaps.md#51-treviya-and-fremforge).
- **Clauses handling site-vs-DPA conflicts or subprocessor-list errors:** None found anywhere; documented as an industry-wide gap (see the errors/omissions section of [03-subprocessor-practices.md](./03-subprocessor-practices.md) and the white-space list in [05-clause-patterns.md](./05-clause-patterns.md)).
- **Good-faith language sources:** VDP safe harbors (disclose.io CC0-1.0 texts) and DPA objection-resolution clauses; never applied to a vendor's own published trust-center content (see [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md#good-faith) and Section 3 of [05-clause-patterns.md](./05-clause-patterns.md)).
- **Quantified correction and response SLAs:** AFFiNE [withdrew its seven-day editorial correction promise](../20261226-trust-center-verification-and-gaps.md#1-repeat-check-of-four-july-sources) on October 20, 2026. The [July table](./05-clause-patterns.md#5-correction-guarantees-and-time-windows--master-table) records Plausible's 1 business day for vendor-review inquiries and CISA's 3 business days for VDP acknowledgment. The July search found no content-correction SLA on a hosted trust center.
- **Trust-center accuracy and audit-fabrication precedent:** March 2026 Delve whistleblower and TechCrunch reporting (full quotes in the Delve section of [01-tooling-landscape.md](./01-tooling-landscape.md)).
- **Open-source options:** Probo (full Governance, Risk, and Compliance (GRC) platform with a Compliance Page module) and Comp AI (open-core AGPLv3/commercial); single-purpose alternatives had fewer than 60 stars as of `2026-07-20` (see the Probo and Comp AI sections of [01-tooling-landscape.md](./01-tooling-landscape.md)).

## Relevance to open OTS decisions

This corpus maps to open items tracked in [REMAINING_DECISIONS.md](../../../../REMAINING_DECISIONS.md) and related compliance work:

- **Live subprocessors page:** Informed by [03-subprocessor-practices.md](./03-subprocessor-practices.md) (page-as-authoritative-list mechanics, subscribe buttons, Stripe's "Summary of Changes" pattern, 37signals' GitHub-subscription mechanism, and OpenProject's 14-day EU Standard Contractual Clauses fill-in).
- **VDP acknowledgment SLA specificity:** Informed by [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md) (3-business-day CISA standard vs. A&O Shearman's 5/10-business-day tiered model; disclose.io CC0-1.0 safe harbor).
- **Terms and DPA canonical-source clause:** Informed by the three precedence patterns in Section 4 of [05-clause-patterns.md](./05-clause-patterns.md) and the `github/site-policy` public pull-request model in [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md#freshness-mechanisms).
- **Describe-and-evidence framing:** Matches Lev's accuracy/precedence note and CTO intro (in [02-trust-center-terms.md](./02-trust-center-terms.md)) and the separation of self-attested vs. independently audited controls highlighted by the Delve fallout (in [01-tooling-landscape.md](./01-tooling-landscape.md)).

## Verification, confidence, and gaps

Append new verification passes and gap/confidence reports chronologically below rather than overwriting prior entries. Standalone follow-up reports belong in new dated files under `docs/research/YYYY/` or `docs/reviews/` (see [docs/research/README.md](../../README.md)) and should be linked in these tables.

### Verification log

| ID | Date | Scope and method | Result | Record |
|---|---|---|---|---|
| `V1` | `2026-07-20` | Independent direct HTTP re-fetch of 4 cited sources: Secureframe Website Terms, Lev "A note on this documentation", Stripe `service-providers` page, and AFFiNE Editorial Policy | 4/4 confirmed verbatim | [05-clause-patterns.md](./05-clause-patterns.md#verification-status) |
| `V2` | `2026-12-26` | Repeated the four `V1` checks, rendered nine public trust portals and examined vendor HTML, Word and PDF documents across `G1.1`–`G1.4` | Three sources retained the wording checked. AFFiNE withdrew its correction deadline and fixed schedule. All four gap categories were investigated; some claims remain unverified. | [December verification and citation guide](../20261226-trust-center-verification-and-gaps.md) |

### Confidence and gap reports

| ID | Date | Scope | Summary | Location |
|---|---|---|---|---|
| `G1` | `2026-07-20` | Initial compilation baseline across files `01`–`05` | Flags snippet-only citations, JS-shell fetch failures, dated/secondary legal sources, and unlocated targets | Per-file `Not found / gaps` sections in [01](./01-tooling-landscape.md), [02](./02-trust-center-terms.md), [03](./03-subprocessor-practices.md), [04](./04-goodfaith-transparency-corrections.md); synthesis in [05](./05-clause-patterns.md#verification-status) |
| `G2` | `2026-12-26` | Evidence and remaining gaps after `V2` | Anthropic allows 15 days to object; Fathom Analytics gives 14 days' notice. The fremforge SLA replaces an unavailable runbook for citation. Tuta's notice period, Operators Weekly's wording and authenticated agreements remain unverified. | [Remaining gaps and citation limits](../20261226-trust-center-verification-and-gaps.md#6-remaining-gaps-and-citation-limits) |

#### Tracked gaps

Update `Status` to reference the resolving pass or report ID (for example, `Resolved (V2)` or `Superseded (G2)`) as follow-up work lands.

| Gap ID | Report | Category | Affected items | Constraint / handling | Status |
|---|---|---|---|---|---|
| `G1.1` | `G1` | Client-rendered JavaScript shells | Anthropic, Snowflake, Notion, Deltek, Scytale and Oneleet | [Nine public portals](../20261226-trust-center-verification-and-gaps.md#2-public-trust-portals) rendered, including Figma, MongoDB and Vanta. No conclusion about authenticated pages. | Public rendering resolved (`V2`) |
| `G1.2` | `G1` | Secondary or dated legal texts | Anthropic's 2023 template, Microsoft's notice periods via PPC Land, Fathom Analytics vs. Fathom Video | [Vendor documents](../20261226-trust-center-verification-and-gaps.md#3-replacing-secondary-or-dated-sources) replace the template and secondary account and correct the product attribution. | Resolved (`V2`) |
| `G1.3` | `G1` | Search snippets | Harness, L2L, LILT, Deltek NDA FAQ, AWS objection options and OneTrust terms | [Public sources](../20261226-trust-center-verification-and-gaps.md#4-checking-search-snippets-against-primary-sources) include Deltek's FAQ and the my.OneTrust.com terms, not the agreements presented after sign-in. | Public texts checked (`V2`); see `G2.1` |
| `G1.4` | `G1` | Niche or unlocated sources | Treviya and fremforge post-mortem windows, correction and review policies, Tuta subprocessor notice | [Source-by-source results](../20261226-trust-center-verification-and-gaps.md#5-incident-reports-corrections-and-missing-sources): Treviya confirmed; fremforge SLA available instead of runbook; four of five correction and review pages retrieved. Operators Weekly and Tuta's notice period remain unverified. | Partially resolved (`V2`) |
| `G2.1` | `G2` | Agreements not inspected | SafeBase/Drata, Vanta, Conveyor, Wolfia and OneTrust authenticated flows; Tuta's Order Processing Agreement | [Public evidence](../20261226-trust-center-verification-and-gaps.md#6-remaining-gaps-and-citation-limits) does not establish post-login terms. Tuta documents where to sign, not the notice period or whether access is exclusive. | Not verified (`G2`) |
| `G2.2` | `G2` | Changed, corrected or unavailable sources | AFFiNE, Anthropic, the two Fathom products, fremforge's missing runbook (HTTP 404) and Operators Weekly (HTTP 525) | Files `01`–`05` remain July snapshots. Use the [December citation guide](../20261226-trust-center-verification-and-gaps.md#citation-guide) for revised wording, alternatives and limits. | Documented (`G2`) |
