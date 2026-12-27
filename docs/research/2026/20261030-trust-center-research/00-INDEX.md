# Trust Center Research Corpus — Index

Point-in-time background research compiled on `2026-07-20` (committed to this repository on `2026-10-30`) to inform Onetime Secret (OTS) policy and trust-centre decisions. For how dated research runs fit into the repository, see [docs/research/README.md](../../README.md).

**Scope and status:** These files are internal background notes and verbatim external source excerpts, not OTS policy text or published site content. All substantive quotes include their source URL and access date (`2026-07-20`); unverified search-snippet items are flagged inline.

**Where to start:** Read [05-clause-patterns.md](./05-clause-patterns.md) first for the cross-cutting synthesis, time-window table, and verified quotes, then follow links into files `01`–`04` for full source excerpts.

## Files

| File | Contents | Coverage |
|---|---|---|
| [00-INDEX.md](./00-INDEX.md) | Scope, file map, quick answers, decision hooks, and gaps | Index |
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
- **Public correction of an incomplete subprocessor list:** Only Buttondown (March 16, 2026 blog post; see [03-subprocessor-practices.md](./03-subprocessor-practices.md#buttondown) and Section 4 of [05-clause-patterns.md](./05-clause-patterns.md)).
- **Clauses handling site-vs-DPA conflicts or subprocessor-list errors:** None found anywhere; documented as an industry-wide gap (see the errors/omissions section of [03-subprocessor-practices.md](./03-subprocessor-practices.md) and the white-space list in [05-clause-patterns.md](./05-clause-patterns.md)).
- **Good-faith language sources:** VDP safe harbors (disclose.io CC0-1.0 texts) and DPA objection-resolution clauses; never applied to a vendor's own published trust-center content (see [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md#good-faith) and Section 3 of [05-clause-patterns.md](./05-clause-patterns.md)).
- **Quantified correction and response SLAs:** AFFiNE 7 days for verified editorial errors (verified), Plausible 1 business day for vendor-review inquiries, and CISA 3 business days for VDP acknowledgment; no hosted trust center states a content-correction SLA (see Section 5 of [05-clause-patterns.md](./05-clause-patterns.md) and the corrections section of [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md)).
- **Trust-center accuracy and audit-fabrication precedent:** March 2026 Delve whistleblower and TechCrunch reporting (full quotes in the Delve section of [01-tooling-landscape.md](./01-tooling-landscape.md)).
- **Open-source options:** Probo (full Governance, Risk, and Compliance (GRC) platform with a Compliance Page module) and Comp AI (open-core AGPLv3/commercial); single-purpose alternatives had fewer than 60 stars as of `2026-07-20` (see the Probo and Comp AI sections of [01-tooling-landscape.md](./01-tooling-landscape.md)).

## Relevance to open OTS decisions

This corpus maps to open items tracked in [REMAINING_DECISIONS.md](../../../../REMAINING_DECISIONS.md) and related compliance work:

- **Live subprocessors page:** Informed by [03-subprocessor-practices.md](./03-subprocessor-practices.md) (page-as-authoritative-list mechanics, subscribe buttons, Stripe's "Summary of Changes" pattern, 37signals' GitHub-subscription mechanism, and OpenProject's 14-day EU Standard Contractual Clauses fill-in).
- **VDP acknowledgment SLA specificity:** Informed by [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md) (3-business-day CISA standard vs. A&O Shearman's 5/10-business-day tiered model; disclose.io CC0-1.0 safe harbor).
- **Terms and DPA canonical-source clause:** Informed by the three precedence patterns in Section 4 of [05-clause-patterns.md](./05-clause-patterns.md) and the `github/site-policy` public pull-request model in [04-goodfaith-transparency-corrections.md](./04-goodfaith-transparency-corrections.md#freshness-mechanisms).
- **Describe-and-evidence framing:** Matches Lev's accuracy/precedence note and CTO intro (in [02-trust-center-terms.md](./02-trust-center-terms.md)) and the separation of self-attested vs. independently audited controls highlighted by the Delve fallout (in [01-tooling-landscape.md](./01-tooling-landscape.md)).

## Confidence and gaps

- **Spot-verified (`2026-07-20`, 4 of 4 passed):** Secureframe Website Terms, Lev "A note on this documentation", Stripe service-providers page, and AFFiNE Editorial Policy — see [05-clause-patterns.md](./05-clause-patterns.md#verification-status).
- **Client-rendered JavaScript shells:** Vanta-hosted and some Conveyor/Wolfia portals (Anthropic, Snowflake, Notion's hosted portal, Deltek, Scytale, Oneleet) returned empty bodies to plain HTTP fetch; body text could not be captured without a headless browser.
- **Secondary or dated sources:** Anthropic's subprocessor terms rest on a September 2023 DPA PDF; Microsoft's 6-month/30-day split is quoted via PPC Land reporting rather than Microsoft's primary DPA page; Treviya and fremforge post-mortem windows and comparison-page correction clauses come from smaller sites and should be treated as pattern evidence rather than authority; no public Tuta subprocessor notice text was found.
- **Per-file gap logs:** Each source file (`01`–`04`) ends with a `Not found / gaps` section listing every unverified snippet and failed fetch.
