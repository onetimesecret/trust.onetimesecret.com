# Trust Center Research Corpus — Index

Point-in-time background research compiled on `2026-07-20` (committed to this repository on `2026-10-30`) to inform Onetime Secret (OTS) policy and trust-centre decisions. For how dated research runs fit into the repository, see [docs/research/README.md](../../README.md).

**Scope and status:** These files are internal background notes and verbatim external source excerpts, not OTS policy text or published site content. All substantive quotes include their source URL and access date (`2026-07-20`); unverified search-snippet items are flagged inline.

**Where to start:** Read [05-clause-patterns.md](./05-clause-patterns.md) first for the cross-cutting synthesis, time-window table, and verified quotes, then follow links into files `01`–`04` for full source excerpts.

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

## Verification, confidence, and gaps

Append new verification passes and gap/confidence reports chronologically below rather than overwriting prior entries. Standalone follow-up reports belong in new dated files under `docs/research/YYYY/` or `docs/reviews/` (see [docs/research/README.md](../../README.md)) and should be linked in these tables.

### Verification log

| ID | Date | Scope and method | Result | Record |
|---|---|---|---|---|
| `V1` | `2026-07-20` | Independent direct HTTP re-fetch of 4 cited sources: Secureframe Website Terms, Lev "A note on this documentation", Stripe `service-providers` page, and AFFiNE Editorial Policy | 4/4 confirmed verbatim | [05-clause-patterns.md](./05-clause-patterns.md#verification-status) |
| `V2` | `2026-12-26` | Repeated `V1` direct HTTP re-fetch (4 baseline sources), rendered 9 JS-shell trust portals via headless Chromium (`G1.1`), and fetched/parsed primary HTML, `.docx`, and `.pdf` legal sources across `G1.2`–`G1.4` | `V1` repeat: 3/4 verbatim unchanged, 1/4 materially revised (AFFiNE retracted its 7-day correction SLA and fixed review schedule on `2026-10-20`); `G1.1`–`G1.4` closed against primary sources | [20261226-trust-center-verification-and-gaps.md](../20261226-trust-center-verification-and-gaps.md) |

### Confidence and gap reports

| ID | Date | Scope | Summary | Location |
|---|---|---|---|---|
| `G1` | `2026-07-20` | Initial compilation baseline across files `01`–`05` | Flags snippet-only citations, JS-shell fetch failures, dated/secondary legal sources, and unlocated targets | Per-file `Not found / gaps` sections in [01](./01-tooling-landscape.md), [02](./02-trust-center-terms.md), [03](./03-subprocessor-practices.md), [04](./04-goodfaith-transparency-corrections.md); synthesis in [05](./05-clause-patterns.md#verification-status) |
| `G2` | `2026-12-26` | Post-`V2` gap closure and drift assessment across `G1.1`–`G1.4` | Closes all crawlable `G1` gaps (Anthropic 15d DPA, Microsoft May/Nov 2026 `.docx` DPA, Fathom Video vs. Fathom Analytics 14d DPA, AWS/Harness/L2L/Lilt/Deltek/OneTrust primary texts, fremforge SLA & public correction log, Tuta in-app DPA gate); logs authenticated-only boundaries and post-July source drift | [20261226-trust-center-verification-and-gaps.md](../20261226-trust-center-verification-and-gaps.md#6-g2-post-verification-confidence-assessment-and-residual-boundaries) |

#### Tracked gaps

Update `Status` to reference the resolving pass or report ID (for example, `Resolved (V2)` or `Superseded (G2)`) as follow-up work lands.

| Gap ID | Report | Category | Affected items | Constraint / handling | Status |
|---|---|---|---|---|---|
| `G1.1` | `G1` | Client-rendered JavaScript shells | Vanta-hosted and select Conveyor/Wolfia portals (Anthropic, Snowflake, Notion's hosted portal, Deltek, Scytale, Oneleet) | Plain HTTP fetch returned empty bodies; requires headless-browser rendering to capture body text | Resolved (`V2`) |
| `G1.2` | `G1` | Secondary or dated legal texts | Anthropic subprocessor terms (Sept 2023 DPA PDF); Microsoft 6-month/30-day split (quoted via PPC Land); Fathom Analytics vs. `trust.fathom.video` domain attribution | Re-fetch primary contract/domain before citing in policy or legal text | Resolved (`V2`) |
| `G1.3` | `G1` | Search-snippet-only quotes | Harness, L2L, Lilt, Deltek NDA, AWS GDPR DPA objection detail, OneTrust visitor terms | Captured from search snippets without full-page fetch; verify verbatim text before relying on wording | Resolved (`V2`) |
| `G1.4` | `G1` | Niche or unlocated sources | Treviya and fremforge post-mortem windows; comparison-page correction clauses; Tuta subprocessor notice text (not found) | Treat smaller sites as pattern evidence rather than authority; check Tuta enterprise pages directly | Resolved (`V2`) |
| `G2.1` | `G2` | Authenticated clickwrap and in-app contracts | Post-login NDA modals (SafeBase/Drata, Vanta, Conveyor, Wolfia, OneTrust `trustcenter-privacy.my.onetrust.com`) and Tuta's in-app Order Processing Agreement (`Settings -> Subscription`) | Non-public without active customer/requester credentials; rely on verified public visitor ToUs, public DPAs, and Deltek's public NDA FAQ | Accepted boundary (`G2`) |
| `G2.2` | `G2` | Post-baseline source drift vs. immutable `01`–`05` files | AFFiNE `2026-10-20` withdrawal of 7-day correction SLA; Anthropic `2025-02-24` DPA 15-day window; Fathom Video vs. Fathom Analytics `14-day` DPA split; fremforge `docs.frem.sh` runbook `404` vs. live SLA §9 & correction log; `operatorsweekly.com` `HTTP 525` | Files `01`–`05` remain unmodified `2026-07-20` snapshots; cross-check citations against the `2026-12-26` `V2`/`G2` report | Documented (`V2`) |
