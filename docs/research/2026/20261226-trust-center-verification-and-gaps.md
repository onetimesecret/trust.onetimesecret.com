# Trust Center Research Corpus — Verification Pass `V2` and Gap-Closure Report `G2`

**Date:** `2026-12-26`
**Baseline corpus:** [`20261030-trust-center-research/00-INDEX.md`](./20261030-trust-center-research/00-INDEX.md) (compiled `2026-07-20`, files `01`–`05`)
**Method:**
1. Repeated the `2026-07-20` `V1` direct HTTP re-fetch across all four baseline sources (`secureframe.com/websiteterms`, `lev.com/docs/learn/trust`, `stripe.com/legal/service-providers`, `affine.pro/editorial-policy`).
2. Rendered nine client-side JavaScript-shell trust portals (`G1.1`) using local headless Chromium (`chrome-headless-shell --virtual-time-budget=10000 --dump-dom`).
3. Fetched and parsed primary HTML, `.docx` (`word/document.xml`), and `.pdf` (`pdfplumber`) legal documents to replace secondary/dated citations (`G1.2`), verify search-snippet-only quotes (`G1.3`), and resolve niche or previously unlocated targets (`G1.4`).

Per [`docs/research/README.md`](../README.md), files `01`–`05` remain immutable `2026-07-20` point-in-time records; this file is the standalone `2026-12-26` verification and gap-closure record linked from [`00-INDEX.md`](./20261030-trust-center-research/00-INDEX.md#verification-confidence-and-gaps).

---

## Executive summary and material deltas vs. `2026-07-20`

All four tracked gap categories (`G1.1`–`G1.4`) are closed against primary public sources. Five substantive updates affect claims or figures in the `2026-07-20` synthesis ([`05-clause-patterns.md`](./20261030-trust-center-research/05-clause-patterns.md)):

1. **AFFiNE withdrew its 7-day content-correction SLA and fixed review schedule (`V1` repeat).** On `2026-10-20`, `affine.pro/editorial-policy` removed *"We correct verified errors within 7 days"* and its monthly/quarterly/semi-annual review cadence, replacing them with *"This policy does not promise a response or correction deadline"* and *"No fixed testing period or universal update schedule should be inferred from this policy."*
2. **Anthropic's live primary DPA uses a 15-day subprocessor objection window, not 10 days or 30 days (`G1.2`).** `anthropic.com/legal/data-processing-addendum` (`Effective Feb 24, 2025`) supersedes the September 2023 third-party-CDN PDF (`10 days`) and refutes the March 2026 Hacker News comment (`30 days`). Advance notice remains *"reasonable notice"* prior to access, with a **15-day** objection window (§C.3) and a **48-hour** breach-notice cap (§G.1).
3. **`trust.fathom.video` belongs to Fathom Video (`fathom.ai`), while Fathom Analytics (`usefathom.com`) commits to 14 days' subprocessor notice in a BC-law DPA (`G1.2`).** The September 2025 Trust Center update quoted under Fathom Analytics in `03-subprocessor-practices.md` is a Vanta-hosted Fathom Video entry. Fathom Analytics (Conva Ventures Inc., governed by British Columbia law) publishes its own DPA at `usefathom.com/dpa` (`Last updated: June 20, 2025`) specifying **14 days' notice** and termination as the sole objection remedy (§6).
4. **fremforge (`frem.sh`) provides a second, systematic public correction precedent alongside Buttondown (`G1.4`).** While the July runbook snippet URL (`docs.frem.sh/runbooks/post-mortem-template/`) now returns HTTP `404`, fremforge's primary SLA (`frem.sh/legal/sla/`, v1.18, `2026-11-05`) confirms the **14-day** post-mortem commitment (§9), and its Trust page (`frem.sh/trust/`, v1.18, `2026-12-23`) maintains a public versioned correction log narrating removals of inaccurate subprocessor certifications (Bunny CDN SOC 2; Visma Dinero ISO 27001), wrong vendor legal entity details (`updown.io`), overstated WAF claims, code-mismatched cookie lifetimes, and backup-location misstatements.
5. **Tuta gates its GDPR DPA ("Order Processing Agreement") inside authenticated paid accounts (`G1.4`).** No public subprocessor notice window exists on `tuta.com`: `tuta.com/support/howto` confirms the agreement is executed in-app under `Settings -> Subscription`, while public `tuta.com/terms` §4.5 reserves an unrestricted right to use third-party services and `tuta.com/privacy-policy` (`Nov 13, 2025`) states all user data resides on Tutao's own servers in Germany with third-party sharing limited to payment processors.

---

## 1. `V2` Repeat of `V1` Baseline Sources

All four sources verified in `V1` (`2026-07-20`) were independently re-fetched over direct HTTP on `2026-12-26`. Result: **3/4 operative clauses confirmed verbatim; 1/4 materially revised (`AFFiNE`).**

| Source | URL | `2026-07-20` stamp | `2026-12-26` stamp | Outcome |
|---|---|---|---|---|
| Secureframe Website Terms | `https://secureframe.com/websiteterms` | `5/1/2023` | `5/1/2023` | **Unchanged verbatim** |
| Lev Trust Center | `https://www.lev.com/docs/learn/trust` | `Updated December 2025` | `Updated 2026-10-22T20:29:39.545332+00:00` | **Operative clauses unchanged verbatim**; timestamp refreshed to ISO 8601 |
| Stripe Sub-Processors List | `https://stripe.com/legal/service-providers` | `Last updated: December 20, 2025` | `Last updated: September 27, 2026` | **Operative clauses unchanged verbatim**; vendor table and 12-item `Summary of Changes` updated |
| AFFiNE Editorial Policy | `https://affine.pro/editorial-policy` | `Last updated June 2026 · Reviewed quarterly` | `Last updated October 20, 2026` | **Materially revised** — 7-day correction SLA and fixed review cadences retracted |

### Detail on `V1` repeat items

- **Secureframe (`secureframe.com/websiteterms`):** Unchanged word-for-word, including *"Any Sites designated as 'powered by Secureframe,' such as our Trust Center pages, are operated and controlled solely by third parties and not Secureframe. Secureframe has no control over the information or content contained on such Sites, does not check the veracity or accuracy of such content, and disclaims all responsibility and liability therefore."*
- **Lev (`lev.com/docs/learn/trust`):** Page timestamp now appears twice as `Updated 2026-10-22T20:29:39.545332+00:00` (with new LLM actions: `Copy as Markdown`, `View as Markdown`, `llms.txt`). Both *"A note on this documentation"* and CTO Alberto Sheinfeld's first-person note remain verbatim identical to [`02-trust-center-terms.md`](./20261030-trust-center-research/02-trust-center-terms.md#lev--trust-center-smallindie-b2b-saas--commercial-real-estate-deal-platform-found-via-generic-search-strongest-precedence-and-accuracy-caveat-found).
- **Stripe (`stripe.com/legal/service-providers`):** The `Summary of Changes` lead-in (*"We’ve updated this page because we strive to be clear about our use of Personal Data and the third party service providers we engage. The below outlines a few highlights of the changes we made, so please review this page carefully."*) and the `Updates to this Page` 30-day objection-from-page-update + deemed-acceptance paragraph remain verbatim identical to [`03-subprocessor-practices.md`](./20261030-trust-center-research/03-subprocessor-practices.md#stripe). The `September 27, 2026` diff narrates 12 entity/provider changes (removal of `Stripe, Inc.`; addition of `Stripe Italy S.r.l.`, `Metronome Technologies, Inc.`, Microsoft Azure, Snowflake, a new Data Pipeline section, and `Sold Through Link, LLC` fka LemonSqueezy).
- **AFFiNE (`affine.pro/editorial-policy`, revised `October 20, 2026`):** Retracted every quantified time window cited in `00-INDEX.md`, `04-goodfaith-transparency-corrections.md`, and `05-clause-patterns.md` §5. Verbatim replacement text:
  > **Updates and review scope:** "Review claims when the underlying evidence changes. Product releases, pricing changes, license changes, and verified reader feedback are reasons to revisit affected passages. **No fixed testing period or universal update schedule should be inferred from this policy.**"
  >
  > **Corrections and reader feedback:** "Reports should be assessed against the relevant sources; material corrections should be recorded on the affected article. **This policy does not promise a response or correction deadline.**"
  >
  > **Revision footer:** "October 20, 2026 revision: clarified documentation-based comparisons, article-specific test evidence, commercial disclosures, and version-specific licensing; **removed blanket testing and update-time promises.**"

---

## 2. `G1.1` Closure — Client-Rendered JavaScript Shells

Rendered full post-hydration DOMs via headless Chromium across all six portals named in `G1.1` plus the three additional JS-shell portals noted in the per-file gap sections of `01` and `02`.

**Cross-portal structural result:** **0 of 9** rendered portals display standalone static visitor-facing "Trust Center Terms of Use" or accuracy/precedence clauses in their public DOM or footers. Public visitors see only links to the host company's general Privacy Policy or corporate `/legal` hub; confidentiality terms execute only inside authenticated `"Request access"` / clickwrap NDA modals.

| Portal | URL(s) rendered | Platform | Public legal / footer links | Key rendered content captured (`2026-12-26`) |
|---|---|---|---|---|
| Anthropic | `https://trust.anthropic.com/` (`/subprocessors`, `/updates`) | Vanta | `anthropic.com/legal/privacy` | Product compliance matrix (SOC 2 Type 2, ISO 27001/27018/27701/42001, CSA STAR, HIPAA, NIST 800-171; AWS/GCP managed tracks marked `In-Process Q2 2027`). 22 listed subprocessors (`anthropic.com/subprocessors` redirects here). Updates feed active through `Tue, Dec 22, 2026` (updated ISO/HIPAA/SOC 3 certificates) and `Wed, Oct 14, 2026` (subprocessor additions: `Parallel Web Systems` for web search and `hCaptcha (Intuition Machines, Inc.)` for bot detection across non-Government products). |
| Snowflake | `https://trust.snowflake.com/` | Vanta | `snowflake.com/en/privacy-policy` | Branded *"Snowflake Compliance Center"*. Public catalog of gated artifacts: 2026 SOC 2 Type 2, quarterly 2026 SOC 1 Type II reports (April/July/October), ISO 27001/27017/27018/42001/9001/22301, PCI-DSS 4.0.1 AoC & SRM, FedRAMP High/DoD IL5, HITRUST, DORA, NIS2, DTIA (`2025.05.01`), and Oct 2026 Cyber COI. |
| Notion | `https://trustcenter.notion.com/` | Wolfia | `notion.so/notion/Privacy-Policy-...`, `Data-Processing-Addendum-...`, `Notion-s-List-of-Subprocessors-...` | *"Trust center by Wolfia"*; exposes `Get access`, `Connect via MCP`, `Subscribe to updates`, and `Ask AI`. Latest Updates feed through `Dec 22, 2026` (Data Residency White Paper), `Nov 9, 2026` (Slack Connector Security Feature Guidebook), and `Nov 3, 2026` (MCP and AI Security White Paper). |
| Deltek | `https://trust.deltek.com/faq` | Vanta | `deltek.com` Privacy Policy; `trustcenter@deltek.com` | Full 5-question *"Trust Center NDA"* FAQ rendered and verified verbatim (see §4 `G1.3` below). |
| Scytale | `https://trust.scytale.ai/` | Scytale (`Powered by Scytale.ai`) | None (no standalone visitor ToU link) | 30+ public control summaries, SOC 2 Type II / ISO 27001:2022 / GDPR / CSA Star / ISO 42001 badges, and 12 public FAQs. FAQ statements: *"Our DPA is part of our T&Cs"*; *"We publish our current sub-processor list in this Trust Center. We give advance notice before adding or replacing a sub-processor, and you can object"* (no day count on portal); breach notification *"as soon as possible... ahead of the 72 hours GDPR requires."* |
| Oneleet | `https://trust.oneleet.com/`, `https://security.oneleet.com/` | Oneleet (`Monitored and Powered by [Oneleet] Trust Center`) | `oneleet.com`, `status.oneleet.com`, `security@oneleet.com` | Both subdomains serve the identical portal (`Updated 27 minutes ago` relative stamp). Lists `ISO 27001: Certified`, `SOC 2 Type 2: In progress` (`Oneleet, Inc. SOC 2 Type 1` gated behind `Request access`), VDP tab, and control checklist. No visitor ToU link. |
| Figma | `https://compliance.figma.com/` | Conveyor | `figma.com/legal`, `figma.com/legal/privacy/` | 24 documents, 16 badges; explicitly scopes policies to both core Figma Platform and standalone `Figma Weave`. Directs visitors to *"reviewing the relevant terms Privacy Policy at Figma Legal before getting started."* |
| MongoDB | `https://trust.mongodb.com/` | Conveyor | MongoDB TOMs, `mongodb.com/legal/privacy`, `.../trust/subprocessors` | *"MongoDB Trust Portal"*; 15 documents, 20 badges; announcements feed (`Jul 13, 2026` pointer to standalone VoyageAI Trust Portal; `Oct 21, 2025` F5 BIG-IP non-impact notice). |
| Vanta | `https://trust.vanta.com/` | Vanta | `vanta.com/privacy` (`grc@vanta.com`) | 73 resources, 35 controls, 41 subprocessors, 14 FAQs, 21 updates (badges include `SOC 2 Type II`, `FedRAMP 20x`, `ISO 27001:2022`, `ISO/IEC 42001:2023`, `ISO 27701`). Notably does not link `vanta.com/legal/external-user-terms` in the unauthenticated landing footer. |

---

## 3. `G1.2` Closure — Secondary or Dated Legal Texts

### 3.1 Anthropic Data Processing Addendum (primary live contract)

- **Source:** `https://www.anthropic.com/legal/data-processing-addendum` — **Effective: Feb 24, 2025** (fetched directly in full on `2026-12-26`; supersedes the Sept 22, 2023 third-party CDN PDF cited in `03-subprocessor-practices.md`).
- **Precedence (Preamble & §I.3):** *"If there is any conflict between the terms of this DPA and the Agreement, the conflicting terms in this DPA will govern."* Where transfers are subject to SCCs (§I.3): `(i) the SCCs; (ii) this DPA; and (iii) the Agreement` (with Swiss Addendum §C.2 applying whichever provision *"provide[s] the most protection to data subjects"*).
- **Subprocessors (§C.3 & Schedule 4) — verbatim:**
  > **C.3.** In the event that Anthropic wishes to appoint an additional Subprocessor: (a) Anthropic will provide Customer reasonable notice of the new Subprocessor prior to giving the Subprocessor access to Customer Personal Data; and (b) Customer may, on the basis of reasonable data privacy or data security concerns, object to Anthropic’s use of such Subprocessor by providing Anthropic with written notice of the objection **within fifteen (15) days** of the date of such notice, or Customer is deemed to consent to the new Subprocessor. In the event Customer objects to Anthropic’s use of a new Subprocessor, Customer and Anthropic will work together in good faith to find a mutually acceptable resolution to address any objection raised by Customer.
  >
  > **Schedule 4 - Subprocessors:** Anthropic’s list of subprocessors is available at https://www.anthropic.com/subprocessors [redirects to `https://trust.anthropic.com/subprocessors`].
- **Security Breach window (§G.1):** *"without undue delay, but in any event within 48 hours, after becoming aware of any Security Breach."*

### 3.2 Microsoft Products and Services Data Protection Addendum (primary `.docx` editions)

- **Sources:** Downloaded directly from `https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA` and parsed from `word/document.xml`:
  1. `MicrosoftProductandServicesDPA(WW)(English)(May2026)(CR).docx` (**May 22, 2026**)
  2. `MicrosoftProductandServicesDPA(WW)(English)(November_2026)(CR).docx` (**November 1, 2026** — latest published edition as of `2026-12-26`)
- **Verification result:** Every word quoted via PPC Land in `03-subprocessor-practices.md` matches the May 22, 2026 `.docx` verbatim, including the changelog entry (*"05/22/2026 – Added clarification of subprocessors that support artificial intelligence functionality in the Notice and Controls on use of Subprocessors section"*), and **remains unchanged verbatim in the November 1, 2026 edition**:
  > From time to time, Microsoft may engage new Subprocessors. Microsoft will give Customer notice and, as applicable, update the website and provide Customer with a mechanism to obtain notice of that update of any new Subprocessor **at least 6 months in advance** of providing that Subprocessor with access to Customer Data **or for subprocessors that support artificial intelligence functionality, 30 days’ notice with the ability to disable use of that subprocessor until at least 6 months after notice.** Additionally, Microsoft will give Customer notice and, as applicable, update the website and provide Customer with a mechanism to obtain notice of that update of any new Subprocessor **at least 30 days in advance** of providing that Subprocessor with access to Professional Services Data or Personal Data other than that which is contained in Customer Data.
  >
  > If Customer does not approve of a new Subprocessor for an Online Service or Professional Services, then Customer may terminate any subscription for the affected Online Service or the applicable Statements of Service for the applicable Professional Service, respectively, without penalty or termination fee by providing, before the end of the relevant notice period, written notice of termination... **If the affected Product is part of a suite (or similar single purchase of services), then any termination will apply to the entire suite.**

### 3.3 Fathom Analytics (`usefathom.com`) vs. Fathom Video (`trust.fathom.video`)

- **`https://trust.fathom.video/` (rendered via headless Chromium):** Confirmed to belong exclusively to **Fathom Video** (`fathom.video` / `fathom.ai`, the AI meeting-recording product), **not** Fathom Analytics. Contact is `trust@fathom.video`, privacy link is `https://fathom.video/privacy`, and subprocessors (e.g., ElevenLabs) carry meeting-data tags (*"Handles Meeting Content Data · Forbidden from training AI on Fathom Customer Data"*). The quote in `03-subprocessor-practices.md` L349 (*"We will use this section to notify customers of any changes to our subprocessors..."*, `Published Tue, Sep 9, 2025`) appears in Fathom Video's Vanta `Updates` tab.
- **`https://usefathom.com/dpa` & `https://usefathom.com/compliance` (fetched directly):** **Fathom Analytics** (operated by **Conva Ventures Inc.**, governed by the laws of **British Columbia, Canada** per §9; compliance hub updated `September 8, 2026`, DPA `Last updated: June 20, 2025`) publishes its actual subprocessor notice commitment in DPA §6:
  > **6. Use of Sub-processor:** "...We currently use the sub-processors listed in Appendix 1, which you provide us with your prior and specific authorization to do. You also provide us with your general written authorisation to change an existing or add a new sub-processor. **We will provide 14 days notice of any plans to change an existing or add a new sub-processor. You are entitled to object to such an addition or change, and must do so by terminating your use of the Service.**"
  - Appendix 1 lists two subprocessors: `BunnyWay d.o.o.` (Slovenia — CDN / EU Isolation SHA-256 IP hashing) and `Amazon Web Services, Inc. (AWS)` (USA — non-EEA data subjects only).

---

## 4. `G1.3` Closure — Search-Snippet-Only Quotes

All six snippet-sourced items were fetched or rendered in full from primary vendor domains.

### 4.1 Harness DPA (`https://www.harness.io/legal/dpa`)

- **Version:** `August 24, 2026` (`Status: Current`; updated since the `2025-11-04` search-index date in `02-trust-center-terms.md`).
- **Verbatim clauses confirmed:**
  - **Preamble (precedence):** *"In the event of a conflict between any terms in this DPA and those in the Master Subscription Agreement, the terms of this DPA shall prevail."* (Annex I.A(d) places `Standard Contractual Clauses` above both the MSA and DPA.)
  - **§1 Definition:** *“Trust Center” means the Harness Trust Center at trust.harness.io to which Customer undertakes to subscribe for updates.*
  - **§4 Subprocessors:** *"The Subprocessors listed at harness.io/legal/subprocessors are hereby pre-approved by the Customer, Customer shall have the opportunity to object to a new Subprocessor following notice of such Subprocessor by sending an email to privacy@harness.io **within ten (10) calendar days of the notice**, provided that such objection is based on reasonable grounds relating only to Applicable Data Protection Laws and the failure to provide such notice within the objection period shall constitute approval of the new Subprocessor.. **To receive such notice(s), Customer must subscribe to the Trust Center and activate notifications.** In the event of a valid objection, the Parties will discuss such concerns in good faith with a view to achieving resolution. If the Parties cannot agree on a resolution, Harness shall be entitled to perform the affected Services without using the rejected additional Subprocessor or, where this is not commercially or technically feasible, either party may as its sole remedy terminate the affected Services under the applicable Master Subscription Agreement and this DPA."* (Double period `Subprocessor..` in original; no advance-notice floor stated in §4.)

### 4.2 L2L DPA (`https://www.l2l.com/dpa`)

- **Version:** Undated online template (`Effective Date` defined as date of last signature; references `L2L SOC 2 2025 Audit report`).
- **Verbatim clauses confirmed:**
  - **Preamble (precedence):** *"In the event of a conflict between this DPA and the Agreement, the terms and conditions of this DPA shall take precedence."* (§11(f) places SCCs above the DPA for GDPR/UK GDPR data.)
  - **§4(b)–(d) Subprocessors:** *"At least **ten (10) days** before enabling any third party other than existing Authorized Sub-Processor to access or participate in the processing of Customer Personal Data, L2L will notify Customer via email. Customer may object to such an engagement by informing L2L **within ten (10) days** of receipt of the aforementioned notice by Customer, provided such objection is in writing and based on reasonable grounds relating to data protection... If Customer reasonably objects... and L2L cannot provide a commercially reasonable alternative within a reasonable period of time, Customer may discontinue the use of the affected Services by providing written notice to L2L. If Customer does not object... within ten (10) days of notice by L2L, that third party will be deemed approved..."*
  - **Exhibit A (live Drata URL pointer, retaining `"in on"` typo from snippet):** *"A current list of subprocessors is provided in on the L2L Trust Center website https://app.drata.com/trust/9cbbb9fe-0c38-11ee-865f-029d78a187d9."*

### 4.3 LILT DPA (`https://lilt.com/legal/dpa`)

- **Version:** Undated online DPA (`© 2026 LILT, Inc.`).
- **Verbatim clauses confirmed:**
  - **Preamble (precedence — exact match to July snippet):** *"In the event of a conflict between the terms and conditions of this DPA and the Agreement, the terms and conditions of this DPA will supersede and control."* (Repeated in §2.2, with SCCs prevailing over the DPA.)
  - **§5.3 Sub-Processors:** *"LILT will provide Customer with at least **thirty (30) days** prior, written notice of any intended changes concerning the addition or replacement of Sub-Processors thereby giving the Customer the opportunity to object to such changes **within ten (10) days**."*

### 4.4 Deltek Trust Center NDA FAQ (`https://trust.deltek.com/faq`)

Rendered via headless Chromium. All five entries under `Trust Center NDA` are public and confirm both the exact snippet and its previously truncated ending (*"...or service obligations."*):

> **Does accepting the Trust Center clickwrap NDA replace or override our existing NDA with Deltek?**
> No. The Trust Center NDA does not replace, override, or supersede any existing NDA or confidentiality provisions already in place between your organization and Deltek. The NDA explicitly states that it applies solely to the exchange of Confidential Information for the purpose of providing security documents and does not supersede confidentiality obligations in any other agreement between the parties. (`https://trust.deltek.com/faq?s=fw2ssr1vzjxs6ri1o3zj7s`)
>
> **Does the clickwrap NDA change our legal or commercial relationship with Deltek?**
> No. The NDA **does not create any obligation to enter or continue a business relationship**, nor does it grant licenses, rights, or warranties beyond confidentiality. **It is strictly a protective agreement governing how shared materials are handled and does not modify commercial terms, pricing, or service obligations.** (`https://trust.deltek.com/faq?s=uwsn4x1tl5qw27qynt76j2`)

The remaining three FAQs state that the NDA covers SOC reports, pentest materials, and FedRAMP/NIST 800-171/ISO 27001:2022 documentation without expanding confidentiality beyond that purpose, enables self-service downloads without per-request NDA execution, and is mandatory for self-service access.

### 4.5 AWS Data Processing Addendum PDF (`AWS_GDPR_DPA.pdf` / `aws-dpa.pdf`)

- **Sources:** `https://d1.awsstatic.com/legal/aws-gdpr/AWS_GDPR_DPA.pdf` and `https://d1.awsstatic.com/legal/aws-dpa/aws-dpa.pdf` (byte-for-byte identical 29,187-character PDF titled `AWS DATA PROCESSING ADDENDUM`, supplementing the AWS Customer Agreement).
- **Verbatim §6.1 (`Authorized Sub-processors`) — resolves the July objection-remedy gap:**
  > **6.1 Authorized Sub-processors.** Customer provides general authorization to AWS’s use of sub-processors to provide processing activities on Customer Data on behalf of Customer (“Sub-processors”) in accordance with this Section. The AWS website (currently posted at https://aws.amazon.com/compliance/sub-processors/) lists Sub-processors that are currently engaged by AWS. **At least 30 days before AWS engages a Sub-processor, AWS will update the applicable website and provide Customer with a mechanism to obtain notice of that update. To object to a Sub-processor, Customer can: (i) terminate the Agreement pursuant to its terms; (ii) cease using the Service for which AWS has engaged the Sub-processor; or (iii) move the relevant Customer Data to another Region where AWS has not engaged the Sub-processor.**
- **Takeaway:** AWS specifies no negotiation step, no fee refund, and no separate objection deadline; the customer's sole remedies during or after the 30-day advance-notice window are unilateral self-help (ordinary termination under the Agreement, stopping use of the affected Service, or migrating Regions).

### 4.6 OneTrust Trust Center and `my.OneTrust.com` Terms (`onetrust.com/trust/`, `myOtTerms.pdf`)

- **Architecture verified across three live OneTrust surfaces (`2026-12-26`):**
  1. **Public marketing/certificate hub (`https://www.onetrust.com/trust/`):** Server-rendered page offering direct unauthenticated PDF/XLSM downloads (`onetrust.com/content/dam/...`) for ISO 27001/27701/27017/27018, ISO 9001, HITRUST, TISAX, Standard SIG 2025 Core, Security & Architecture Whitepaper v7, 2026 Disaster Recovery/BC memos, and the AI Transparency Report.
  2. **Knowledge/document portal (`https://my.onetrust.com/s/`):** Hosts OneTrust's live `List of Subprocessors` (`https://my.onetrust.com/s/article/List-of-Subprocessors?language=en_US`, dated `09 Oct, 2026`, which also confirms *Tugboat Services* / Certification Automation is now consolidated under **Tech Risk & Compliance**) and `contentdocument` links for PCI DSS, TX-RAMP, ENS, CAIQ v4.0.3, and EcoVadis. Governed by **`https://my.onetrust.com/s/myOtTerms.pdf`** (`my.OneTrust.com Terms of Use`, version stamp `v20210929`, `© 2021 OneTrust LLC`):
     - **§5 Disclaimers (confirmed verbatim):** *"TO THE MAXIMUM EXTENT PERMITTED BY LAW, ONETRUST DISCLAIMS AND EXCLUDES ALL WARRANTIES, CONDITIONS, GUARANTEES, REPRESENTATIONS, OR OTHER TERMS OF ANY KIND... (INCLUDING (A) ANY ERRORS IN OR OMISSIONS FROM THE SITE, INCLUDING BUT NOT LIMITED TO TECHNICAL INACCURACIES AND TYPOGRAPHICAL ERRORS...) (ALL OF WHICH ARE PROVIDED 'AS IS' AND 'AS AVAILABLE' AND WITH ALL FAULTS AND DEFECTS)."*
     - **§6 Liability cap:** Excludes all liability for *"YOUR USE OF THE SITE OR YOUR RELIANCE ON THE INFORMATION CONTAINED IN THE SITE"*, with a fallback cap of **`$1,000.00`** where full exclusion is unenforceable (compare Vanta's `$100.00` External User Terms cap).
     - **§14 Precedence carve-out:** *"provided the Terms do not supersede any preexisting agreement between the parties governing use of, or any right to, OneTrust products, websites, or services granted under such preexisting agreement, which will continue to govern such use and rights."*
  3. **Gated audit-report portal (`https://trustcenter-privacy.my.onetrust.com/trust-center-portal/#/...`):** Clicking *View OneTrust Audit Report* (SOC 2 Type II), *View Certification Automation Audit Report*, *ISO 42001*, or the *2026 Penetration Test Executive Summary* routes to a client-rendered `Trust Center Portal` login screen requiring email authentication before any clickwrap NDA or report is shown; no pre-login visitor ToU link is exposed on that screen.

---

## 5. `G1.4` Closure — Niche or Unlocated Sources

### 5.1 Treviya and fremforge post-mortem commitments

- **Treviya (`https://treviya.com/trust/audits`):** Fetched directly in full; footer version stamp remains `v2026.04 · ledger consistent`. Confirms verbatim the **72-hour** written status-page post-mortem commitment for material incidents, 12-month public incident history for minor incidents, and `RTO ≤ 4 hours` / `RPO ≤ 15 minutes` targets quoted in [`04-goodfaith-transparency-corrections.md`](./20261030-trust-center-research/04-goodfaith-transparency-corrections.md#status-page--postmortem-publication-commitments).
- **fremforge (`https://docs.frem.sh/runbooks/post-mortem-template/` → `https://www.frem.sh/legal/sla/` & `https://www.frem.sh/trust/`):**
  - The July snippet URL (`docs.frem.sh/runbooks/post-mortem-template/`) now returns **HTTP `404`**, even though fremforge's own live SLA §5.4 still cites that URL as public (a live doc-vs-contract link rot discrepancy).
  - Direct fetch of fremforge's primary **Service Level Agreement** (`https://www.frem.sh/legal/sla/`, **Version 1.18, Last updated: `2026-11-05`**, fremverk ApS, Denmark) confirms the **14-day** post-mortem SLA in **§9 Incident communication** (and extends the SLA credit-claim deadline from 30 to 90 days under §8.2 when a post-mortem is published):
    > **§9 Incident communication:** "Post-mortem publication on the status page **within 14 days** of resolution of any incident affecting Customer data or availability, documenting timeline, root cause, and corrective actions."
  - Direct fetch of fremforge's **Trust page** (`https://www.frem.sh/trust/`, **Version 1.18, Last updated: `2026-12-23`**) confirms 30-day advance subprocessor notice (*"Any change is announced 30 days in advance to the security mailing list and on this page"*), a 14-day incident-disclosure mirror, and a **public correction changelog** recording self-audited accuracy fixes across its Trust page, SLA, and DPA:
    - `Trust v1.8` (`2026-08-05`) & `v1.9` (`2026-08-05`): Audited cookie table against application code; corrected `session` cookie lifetime (`Session` → persistent `7 days`) and `lang` cookie (`1 year` → effectively permanent `Max-Age=2147483647`), plus removed an inaccurate `"WAF"` role from Bunny CDN's subprocessor row.
    - `Trust v1.11` (`2026-10-04`): Corrected false statement that static-site pullzones ran Bunny Shield Advanced CRS WAF (*"since 2026-05-09, before go-live, every fremforge pull zone has run with the WAF disabled"*).
    - `Trust v1.15` (`2026-11-05`): **"Bunny CDN certification corrected."** Removed `"SOC 2 Type II (2023)"` from the subprocessor table (*"The SOC 2 report belongs to an unrelated company of a similar name, not to BunnyWay d.o.o."*) and corrected ISO 27001 initial year (`2025` → `2024`).
    - `Trust v1.16` (`2026-11-05`): **"Visma Dinero certification corrected."** Withdrew `"ISO 27001"` from Visma Dinero ApS after supplier review found Visma's group certificate did not cover Dinero.
    - `SLA v1.17` & `v1.18` (`2026-11-05`): Corrected third-line probe operator identity for `updown.io` (*"Adrien Rey-Jarthon, a French sole trader (EI)... '87 Seconds SARL' and its SIRET were wrong"*) and non-EU PoP scope before replacing `updown.io` with `Phare` (`Lightkeeper OÜ`, Estonia).
    - `Trust v1.18` (`2026-12-23`): **"Location of backup copies corrected."** Corrected `.sh` TLD note from *"no backups leave `eu-de`"* to *"Copies of backups go to `eu-nl` (Netherlands), as DPA Annex A.9 says."*

### 5.2 Comparison-page and directory correction clauses

Directly fetched five cited pages from `04-goodfaith-transparency-corrections.md` to verify exact wording beyond search snippets:

| Source | URL | Status on `2026-12-26` | Verified verbatim text |
|---|---|---|---|
| Classlist | `https://www.classlist.com/whatsapp-vs-classlist-for-pta-communication-in-2026` | `200 OK` (`Page last reviewed: April 2026`) | *"If you believe any information on this page is inaccurate or out of date, please contact hello@classlist.com. We review comparison pages quarterly and act promptly on factual corrections."* |
| One Step GPS | `https://www.onestepgps.com/blog/verizon-connect-vs-one-step-gps` | `200 OK` (`Mar 30, 2026`; dataset reviewed `January 9, 2026`) | *"If you believe any information on this page is inaccurate or out of date, we encourage providers and users to report it to us so it can be reviewed and corrected."* (Completes July `[corrected]` bracket.) |
| Merchynt | `https://www.merchynt.com/ai-seo-tool-comparison-paige-vs-soci` | `200 OK` (`Feature information checked October 8, 2026`) | *"Corrections: If you believe any information on this page is inaccurate, outdated, or unfair, please contact us at hello@merchynt.com and we will review and update the content promptly."* (Completes July `[correct]` bracket.) |
| RobinGO Tours | `https://robingo.co.uk/en/pages/security-centre` | `200 OK` | *"If you believe any information on this page is inaccurate, or if you are the legitimate owner of a listed website or social media account, please contact us. We will review the information and make any necessary corrections or removals as soon as possible."* |
| Operators Weekly | `https://operatorsweekly.com/methodology/` | `HTTP 525` (SSL handshake failed at origin) | Unreachable on `2026-12-26`; treat as offline/ephemeral small-site example. |

### 5.3 Tuta (`tuta.com`) subprocessor and DPA posture

Directly fetched `https://tuta.com/business`, `https://tuta.com/terms` (`As of February 23, 2022`), `https://tuta.com/privacy-policy` (`Status: November 13, 2025`), and `https://tuta.com/security` (`tuta.com/gdpr` and `tuta.com/blog/tutanota-data-processing-agreement` return `404`), and rendered client-hydrated FAQs at `https://tuta.com/support/security` and `https://tuta.com/support/howto`:

- **Why no public DPA or subprocessor notice window was found in July:** Tuta (Tutao GmbH, Hanover, Germany) provides a GDPR Art. 28 **"Order Processing Agreement"** (literal translation of *Auftragsverarbeitungsvertrag*, advertised on `tuta.com/business` as *"GDPR data processing agreement"* and on `tuta.com/security` as *"an Order Processing Agreement with legally binding data protection guarantees"*), **but makes it available only inside authenticated paid accounts**:
  > *"Under Settings -> Subscription, you can also sign the 'Order processing agreement' if you need to comply with the GDPR, switch your 'Payment interval' from monthly to yearly, and check your price per year."* — `https://tuta.com/support/howto` (rendered `2026-12-26`)
- **Public third-party / subprocessor posture:**
  - `tuta.com/terms` §4.5: *"Tutao has the right to use services of third parties for the service provision at any time and in any amount."* (General T&Cs also use a **1-month** deemed-consent / objection / cancellation window for non-material contract alterations under §4.3.)
  - `tuta.com/privacy-policy` (`Status: November 13, 2025`): States all user data is stored end-to-end encrypted on Tutao's own servers in ISO 27001-certified data centers in Germany, no third-party analytics tools are used, and *"With the exception of payment data as stated above [authorized credit institution for direct debit; PayPal (Europe) for PayPal or credit card], we will not disclose your personal data including your email address to third parties."*

---

## 6. `G2` Post-Verification Confidence Assessment and Residual Boundaries

Following `V2`, all four initial gap clusters (`G1.1`–`G1.4`) are resolved. Two narrow boundaries remain for readers consulting this corpus:

| ID | Category | Scope | Handling |
|---|---|---|---|
| `G2.1` | Authenticated clickwrap and in-app contracts | Post-login NDA clickwrap modals inside SafeBase/Drata, Vanta, Conveyor, Wolfia, and OneTrust (`trustcenter-privacy.my.onetrust.com`); Tuta's in-app Order Processing Agreement (`Settings -> Subscription`) | Non-public by vendor design; cannot be captured without active customer/requester credentials. Public DOMs, public DPAs, and platform visitor ToUs (Drata, Vanta `$100` cap, OneTrust `myOtTerms.pdf` `$1,000` cap, Deltek's public 5-FAQ NDA summary) are verified. |
| `G2.2` | Source drift against immutable `2026-07-20` files | AFFiNE's `2026-10-20` withdrawal of its 7-day correction SLA and fixed review schedule; Anthropic's `2025-02-24` DPA 15-day objection window (vs. 10-day 2023 PDF); Fathom Video vs. Fathom Analytics (`14-day` DPA) attribution; fremforge's `docs.frem.sh` runbook `404` vs. live SLA §9 and public correction log; `operatorsweekly.com` `HTTP 525` | Files `01`–`05` are preserved unmodified as `2026-07-20` point-in-time records. Cross-check time windows and citations against this `2026-12-26` report before citing in policy rationale or legal review notes. |
