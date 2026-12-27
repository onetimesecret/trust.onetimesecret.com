# Trust Center Research: Source Verification and Remaining Gaps — December 2026

This report helps Onetime Secret policy writers and legal reviewers decide which findings from the [July 20 research](./20261030-trust-center-research/00-INDEX.md) to cite, correct or set aside. It records what the public sources showed on **December 26, 2026**. It is not Onetime Secret policy.

Three of the four previously checked sources retained the wording examined in July. **AFFiNE withdrew its seven-day correction commitment.** The follow-up also investigated all four tracked gap categories. It found primary sources for several claims, but did not establish Tuta's notice period, verify the Operators Weekly quotation or inspect authenticated agreements. The fremforge deadline comes from its service level agreement (SLA), not the missing runbook.

## Citation guide

Use this table alongside the July [summary of discrepancies](./20261030-trust-center-research/05-clause-patterns.md#4-discrepancy-handling--site-vs-procedures-wrongmissing-subprocessors) and [time-window table](./20261030-trust-center-research/05-clause-patterns.md#5-correction-guarantees-and-time-windows--master-table). **Advance notice** is how early a vendor must notify customers. An **objection period** is how long customers have to respond. Do not substitute one for the other.

| July finding | December evidence | What to cite |
|---|---|---|
| AFFiNE promised corrections within 7 days and scheduled reviews. | **Superseded.** The October 20 revision disclaims a deadline and a universal schedule. | [§1: revised policy](#1-repeat-check-of-four-july-sources). Use the old deadlines only as historical examples. |
| Anthropic allowed 10 days to object in a 2023 template. | **Superseded.** The vendor's data processing addendum (DPA) allows 15 days from notice to object. It requires reasonable notice before access, not a fixed lead time. | [§3.1: DPA §C.3](#31-anthropic). The 30-day figure in a third-party comment is not a contractual term here. |
| A Trust Center subscription notice appeared under Fathom Analytics. | **Corrected.** The notice belongs to Fathom Video. Fathom Analytics separately promises 14 days' notice and requires termination to object. | [§3.3: separate sources for each product](#33-fathom-analytics-and-fathom-video). Do not transfer either company's terms to the other. |
| Buttondown was the only public subprocessor-list correction found. | **Additional example.** Buttondown added missing entries; fremforge withdrew inaccurate certification claims. | [July: Buttondown](./20261030-trust-center-research/03-subprocessor-practices.md#buttondown) and [§5.1: fremforge](#51-treviya-and-fremforge). Distinguish omissions from inaccurate descriptions. |
| A fremforge runbook snippet said 14 days after any SEV-1 incident. | **Alternative source.** SLA §9 says 14 days **from resolution** of an incident affecting customer data or availability. | [§5.1: SLA §9](#51-treviya-and-fremforge). Use the SLA's trigger and scope, not the snippet's severity label. |
| No Tuta subprocessor notice period was found. | **Not verified.** Support describes how to sign an agreement, not its subprocessor terms. | [§5.3: public materials](#53-tuta). Do not assign a notice period. |
| Operators Weekly described an annual review in a search snippet. | **Not verified.** The page returned HTTP 525. | [§5.2: retrieval results](#52-correction-and-review-policies). Do not quote the snippet as confirmed. |

## Scope and method

The [research index](./20261030-trust-center-research/00-INDEX.md#verification-confidence-and-gaps) calls the July verification `V1` and its gap list `G1`. This repeat check is `V2`; [§6](#6-remaining-gaps-and-citation-limits) records the remaining gaps (`G2`). Under the [research convention](../README.md#layout), files `01`–`05` remain July snapshots.

All retrievals below refer to **December 26, 2026**, unless otherwise noted. Dates on vendor pages identify the editions examined, not when this research accessed them.

- **Direct requests:** The pass revisited the four [July spot checks](./20261030-trust-center-research/05-clause-patterns.md#verification-status) over HTTP and retrieved vendor pages and legal documents. A match refers to the cited wording, not the entire page or its linked documents.
- **Rendered pages:** Headless Chromium used `chrome-headless-shell --virtual-time-budget=10000 --dump-dom`. A positive observation means the captured page contained the reported text or links. The time budget does not establish that every component loaded. The pass did not inspect authenticated flows or agreements shown after sign-in.
- **Document extraction:** The pass read `word/document.xml` in Word files and used `pdfplumber` for PDF text. The record does not specify whether comparisons were manual or automated, whether complete captures were retained, or how file identity was tested. Text matches below do not establish byte-for-byte identity.

### How to read the evidence

- **Confirmed verbatim:** The wording matched the earlier quotation.
- **Verified excerpt:** The wording comes from the primary source, but may differ from July.
- **Corrected:** The earlier attribution or reconstructed wording was inaccurate.
- **Superseded:** Use a newer source in place of an older one for citation.
- **Alternative source:** A different document supports the finding. The original remains unverified.
- **Not verified:** The evidence did not establish the claim.

In quotations, bold emphasis and square-bracketed notes are editorial; `[…]` marks omitted text.

## 1. Repeat check of four July sources

The relevant wording matched in **three of four** sources. Page dates, vendor lists and other material could still change.

| Source | Stamp seen in July | Stamp seen in December | Result for the passages checked |
|---|---|---|---|
| [Secureframe Website Terms](https://secureframe.com/websiteterms) | 5/1/2023 | 5/1/2023 | **Confirmed verbatim:** responsibility for third-party Trust Center content. |
| [Lev Trust Center](https://www.lev.com/docs/learn/trust) | December 2025 | October 22, 2026 | **Confirmed verbatim:** documentation note and CTO introduction. |
| [Stripe Sub-processors List](https://stripe.com/legal/service-providers) | December 20, 2025 | September 27, 2026 | **Confirmed verbatim:** objection period and deemed acceptance. The vendor list changed. |
| [AFFiNE Editorial Policy](https://affine.pro/editorial-policy) | June 2026 · Reviewed quarterly | October 20, 2026 | **Superseded:** no fixed correction deadline or universal review schedule. |

### AFFiNE: withdrawn commitments

The [July policy excerpts](./20261030-trust-center-research/04-goodfaith-transparency-corrections.md#corrections-policy-for-websitemarketing-content-if-you-find-an-error-we-will-fix-it-within-x) included a seven-day correction promise, monthly pricing checks, quarterly feature checks and semi-annual reviews. The October revision replaced those commitments. Verified excerpts:

> **Updates and review scope:** Review claims when the underlying evidence changes. Product releases, pricing changes, license changes, and verified reader feedback are reasons to revisit affected passages. **No fixed testing period or universal update schedule should be inferred from this policy.**
>
> **Corrections and reader feedback:** Reports should be assessed against the relevant sources; material corrections should be recorded on the affected article. **This policy does not promise a response or correction deadline.**
>
> **Revision footer:** October 20, 2026 revision: clarified documentation-based comparisons, article-specific test evidence, commercial disclosures, and version-specific licensing; **removed blanket testing and update-time promises.**

### Unchanged passages

- **Secureframe:** The [July disclaimer](./20261030-trust-center-research/02-trust-center-terms.md#secureframe--website-terms-of-use-best-explicit-our-trust-center-pages-are-run-by-third-parties-we-dont-vouch-for-them-clause-found) assigns control to the third parties operating the pages: “Any Sites designated as "powered by Secureframe," such as our Trust Center pages, are operated and controlled solely by third parties and not Secureframe. Secureframe has no control over the information or content contained on such Sites, does not check the veracity or accuracy of such content, and disclaims all responsibility and liability therefore.”
- **Lev:** [“A note on this documentation” and CTO Alberto Sheinfeld's introduction](./20261030-trust-center-research/02-trust-center-terms.md#lev--trust-center-smallindie-b2b-saas--commercial-real-estate-deal-platform-found-via-generic-search-strongest-precedence-and-accuracy-caveat-found) retained their wording. The page showed `Updated 2026-10-22T20:29:39.545332+00:00` twice and added `Copy as Markdown`, `View as Markdown` and `llms.txt` actions.
- **Stripe:** The [July list excerpt](./20261030-trust-center-research/03-subprocessor-practices.md#stripe) allows a business user to object within 30 days **following the page update**, with acceptance deemed if the user does not object. This check covered the list page, not the separate DPA. The “Summary of Changes” introduction remained: “We’ve updated this page because we strive to be clear about our use of Personal Data and the third party service providers we engage. The below outlines a few highlights of the changes we made, so please review this page carefully.” The September summary listed 12 changes, including removal of Stripe, Inc. and additions of Stripe Italy S.r.l., Metronome Technologies, Inc., Microsoft Azure, Snowflake, a Data Pipeline section and Sold Through Link, LLC (formerly LemonSqueezy).

## 2. Public trust portals

On the public pages examined, **none of the nine portals** displayed standalone visitor terms of use, an accuracy disclaimer or a clause stating which agreement takes precedence. The legal links varied. A public FAQ can describe confidentiality obligations without showing the agreement a visitor must accept.

This check covers the six portals tracked under `G1.1` plus Figma, MongoDB and Vanta from the July [tooling gaps](./20261030-trust-center-research/01-tooling-landscape.md#not-found--gaps) and [terms gaps](./20261030-trust-center-research/02-trust-center-terms.md#not-found--gaps). Oneleet's two addresses count as one portal. See [Appendix A](#appendix-a-portal-observations) for the content captured on each.

| Public pages examined | Platform | Public links and relevant observations |
|---|---|---|
| [Anthropic](https://trust.anthropic.com/), [subprocessors](https://trust.anthropic.com/subprocessors), [updates](https://trust.anthropic.com/updates) | Vanta | Privacy policy, subprocessor list and notices. See [the separate DPA](#31-anthropic) for objection rights. |
| [Snowflake Compliance Center](https://trust.snowflake.com/) | Vanta | Privacy policy and a public catalog of restricted documents. |
| [Notion](https://trustcenter.notion.com/) | Wolfia | Privacy policy, DPA and subprocessor list. |
| [Deltek FAQ](https://trust.deltek.com/faq) | Vanta | Privacy policy and `trustcenter@deltek.com`. [Five public answers](#44-deltek-trust-center-nda) describe the nondisclosure agreement (NDA). |
| [Scytale](https://trust.scytale.ai/) | Scytale | No legal footer link observed. The FAQ refers to general terms and advance notice without a day count. |
| [Oneleet Trust](https://trust.oneleet.com/) and [Oneleet Security](https://security.oneleet.com/) | Oneleet | Company site, status page and `security@oneleet.com`. Both addresses showed the same portal. |
| [Figma](https://compliance.figma.com/) | Conveyor | Legal hub and privacy policy. |
| [MongoDB](https://trust.mongodb.com/) | Conveyor | Technical and organizational measures, privacy policy and subprocessors. |
| [Vanta](https://trust.vanta.com/) | Vanta | Privacy policy and `grc@vanta.com`. The public landing footer did not link to the [External User Terms](https://www.vanta.com/legal/external-user-terms). |

## 3. Replacing secondary or dated sources

The July sources for `G1.2` included a dated contract template, secondary reporting and a disputed product attribution. The following findings use the vendors' own documents.

### 3.1 Anthropic

**Source:** [Anthropic Data Processing Addendum](https://www.anthropic.com/legal/data-processing-addendum), effective February 24, 2025. **Superseded for citation:** the [September 2023 template](./20261030-trust-center-research/03-subprocessor-practices.md#anthropic) allowed 10 days to object. The March 2026 comment quoted there discusses 30 days' notice, not the objection period in this DPA.

**Verified excerpt, §C.3:** Notice must precede access. The **15 days** run from the date of notice and apply to written objections.

> **C.3.** In the event that Anthropic wishes to appoint an additional Subprocessor: (a) Anthropic will provide Customer reasonable notice of the new Subprocessor prior to giving the Subprocessor access to Customer Personal Data; and (b) Customer may, on the basis of reasonable data privacy or data security concerns, object to Anthropic’s use of such Subprocessor by providing Anthropic with written notice of the objection **within fifteen (15) days** of the date of such notice, or Customer is deemed to consent to the new Subprocessor. In the event Customer objects to Anthropic’s use of a new Subprocessor, Customer and Anthropic will work together in good faith to find a mutually acceptable resolution to address any objection raised by Customer.

- **Schedule 4:** The [subprocessor list](https://www.anthropic.com/subprocessors) redirected to the [Trust Center list](https://trust.anthropic.com/subprocessors).
- **Precedence:** The preamble says, “If there is any conflict between the terms of this DPA and the Agreement, the conflicting terms in this DPA will govern.” For transfers subject to Standard Contractual Clauses (SCCs), §I.3 ranks the SCCs first, then the DPA, then the agreement. Swiss Addendum §C.2 applies the provision offering the most protection to data subjects.
- **Breach notice, §G.1:** “without undue delay, but in any event within 48 hours, after becoming aware of any Security Breach.”

### 3.2 Microsoft

**Source:** [Microsoft Products and Services Data Protection Addendum](https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA), English worldwide editions:

- May 22, 2026: `MicrosoftProductandServicesDPA(WW)(English)(May2026)(CR).docx`
- November 1, 2026: `MicrosoftProductandServicesDPA(WW)(English)(November_2026)(CR).docx` (latest edition found in this pass)

Both editions support the [July account based on PPC Land](./20261030-trust-center-research/03-subprocessor-practices.md#microsoft). The May change log notes: “05/22/2026 – Added clarification of subprocessors that support artificial intelligence functionality in the Notice and Controls on use of Subprocessors section”. The notice periods depend on the data and the function the subprocessor supports.

**Verified excerpts, Notice and Controls on use of Subprocessors:**

> From time to time, Microsoft may engage new Subprocessors. Microsoft will give Customer notice and, as applicable, update the website and provide Customer with a mechanism to obtain notice of that update of any new Subprocessor **at least 6 months in advance** of providing that Subprocessor with access to Customer Data **or for subprocessors that support artificial intelligence functionality, 30 days’ notice with the ability to disable use of that subprocessor until at least 6 months after notice.** Additionally, Microsoft will give Customer notice and, as applicable, update the website and provide Customer with a mechanism to obtain notice of that update of any new Subprocessor **at least 30 days in advance** of providing that Subprocessor with access to Professional Services Data or Personal Data other than that which is contained in Customer Data.
>
> If Customer does not approve of a new Subprocessor for an Online Service or Professional Services, then Customer may terminate any subscription for the affected Online Service or the applicable Statements of Service for the applicable Professional Service, respectively, without penalty or termination fee by providing, before the end of the relevant notice period, written notice of termination […] **If the affected Product is part of a suite (or similar single purchase of services), then any termination will apply to the entire suite.**

### 3.3 Fathom Analytics and Fathom Video

**Corrected attribution:** The [July Fathom Analytics entry](./20261030-trust-center-research/03-subprocessor-practices.md#fathom-analytics-privacy-first-web-analytics--separate-company-from-fathom-video-above) quoted **Fathom Video**, the meeting recorder listed separately in July as [Fathom.ai](./20261030-trust-center-research/03-subprocessor-practices.md#fathom-fathomai--meeting-recording-ai-notetaker-distinct-from-fathom-analytics). The September 9, 2025 notice beginning “We will use this section to notify customers of any changes to our subprocessors” appeared in the Updates tab of the [Fathom Video Trust Center](https://trust.fathom.video/). The portal listed `trust@fathom.video`, linked to the [Fathom Video privacy policy](https://fathom.video/privacy) and tagged subprocessors such as ElevenLabs with “Handles Meeting Content Data · Forbidden from training AI on Fathom Customer Data”.

**Fathom Analytics:** The [compliance hub](https://usefathom.com/compliance) was updated September 8, 2026. Its [DPA](https://usefathom.com/dpa), updated June 20, 2025, identifies Conva Ventures Inc. and specifies British Columbia law (§9). The **14 days** are advance notice, not a separate objection deadline.

**Verified excerpt, §6, Use of Sub-processor:**

> […] We currently use the sub-processors listed in Appendix 1, which you provide us with your prior and specific authorization to do. You also provide us with your general written authorisation to change an existing or add a new sub-processor. **We will provide 14 days notice of any plans to change an existing or add a new sub-processor. You are entitled to object to such an addition or change, and must do so by terminating your use of the Service.**

Appendix 1 lists BunnyWay d.o.o. (Slovenia; CDN and EU Isolation SHA-256 IP hashing) and Amazon Web Services, Inc. (USA; non-EEA data subjects only).

## 4. Checking search snippets against primary sources

The pass obtained public material for each of the six `G1.3` items. The July [terms research](./20261030-trust-center-research/02-trust-center-terms.md#not-found--gaps) flagged the first four. The public Deltek FAQ and OneTrust portal terms are **not** copies of agreements presented after sign-in.

### 4.1 Harness

**Source:** [Harness DPA](https://www.harness.io/legal/dpa), August 24, 2026, marked “Current”. The July snippet carried a November 4, 2025 search-index date. Use the later text rather than treating the snippet as a complete quotation.

**Verified excerpts:**

- **Preamble:** “In the event of a conflict between any terms in this DPA and those in the Master Subscription Agreement, the terms of this DPA shall prevail.” Annex I.A(d) places the SCCs above both agreements.
- **§1:** “Trust Center” means the Harness Trust Center at trust.harness.io to which Customer undertakes to subscribe for updates.
- **§4:** Customers must subscribe **and activate notifications**. The 10 calendar days apply to objections. This section gives no minimum lead time for advance notice. The double period after “Subprocessor” appears in the source.

> The Subprocessors listed at harness.io/legal/subprocessors are hereby pre-approved by the Customer, Customer shall have the opportunity to object to a new Subprocessor following notice of such Subprocessor by sending an email to privacy@harness.io **within ten (10) calendar days of the notice**, provided that such objection is based on reasonable grounds relating only to Applicable Data Protection Laws and the failure to provide such notice within the objection period shall constitute approval of the new Subprocessor.. **To receive such notice(s), Customer must subscribe to the Trust Center and activate notifications.** In the event of a valid objection, the Parties will discuss such concerns in good faith with a view to achieving resolution. If the Parties cannot agree on a resolution, Harness shall be entitled to perform the affected Services without using the rejected additional Subprocessor or, where this is not commercially or technically feasible, either party may as its sole remedy terminate the affected Services under the applicable Master Subscription Agreement and this DPA.

### 4.2 L2L

**Source:** [L2L DPA](https://www.l2l.com/dpa), undated online template. It defines the effective date as the date of last signature and references the “L2L SOC 2 2025 Audit report”.

**Verified excerpts:**

- **Preamble:** “In the event of a conflict between this DPA and the Agreement, the terms and conditions of this DPA shall take precedence.” Section 11(f) places SCCs above the DPA for GDPR and UK GDPR data.
- **Exhibit A:** “A current list of subprocessors is provided in on the L2L Trust Center website <https://app.drata.com/trust/9cbbb9fe-0c38-11ee-865f-029d78a187d9>.” The wording “in on” appears in the source.

**§4(b)–(d):** The notice and objection periods are both 10 days but have different triggers.

> At least **ten (10) days** before enabling any third party other than existing Authorized Sub-Processor to access or participate in the processing of Customer Personal Data, L2L will notify Customer via email. Customer may object to such an engagement by informing L2L **within ten (10) days** of receipt of the aforementioned notice by Customer, provided such objection is in writing and based on reasonable grounds relating to data protection […] If Customer reasonably objects […] and L2L cannot provide a commercially reasonable alternative within a reasonable period of time, Customer may discontinue the use of the affected Services by providing written notice to L2L. If Customer does not object […] within ten (10) days of notice by L2L, that third party will be deemed approved […]

### 4.3 LILT

**Source:** [LILT DPA](https://lilt.com/legal/dpa), undated online document. The 2026 copyright notice is not an effective date.

**Confirmed verbatim, preamble:** “In the event of a conflict between the terms and conditions of this DPA and the Agreement, the terms and conditions of this DPA will supersede and control.” Section 2.2 repeats this rule, with SCCs prevailing over the DPA.

**Verified excerpt, §5.3:**

> LILT will provide Customer with at least **thirty (30) days** prior, written notice of any intended changes concerning the addition or replacement of Sub-Processors thereby giving the Customer the opportunity to object to such changes **within ten (10) days**.

### 4.4 Deltek Trust Center NDA

**Source:** [Deltek FAQ](https://trust.deltek.com/faq), five public entries under “Trust Center NDA”. The second answer completes the July snippet. These are Deltek's explanations, not the clickwrap text itself.

**Verified excerpts:**

> **[Does accepting the Trust Center clickwrap NDA replace or override our existing NDA with Deltek?](https://trust.deltek.com/faq?s=fw2ssr1vzjxs6ri1o3zj7s)**
>
> No. The Trust Center NDA does not replace, override, or supersede any existing NDA or confidentiality provisions already in place between your organization and Deltek. The NDA explicitly states that it applies solely to the exchange of Confidential Information for the purpose of providing security documents and does not supersede confidentiality obligations in any other agreement between the parties.
>
> **[Does the clickwrap NDA change our legal or commercial relationship with Deltek?](https://trust.deltek.com/faq?s=uwsn4x1tl5qw27qynt76j2)**
>
> No. The NDA **does not create any obligation to enter or continue a business relationship**, nor does it grant licenses, rights, or warranties beyond confidentiality. **It is strictly a protective agreement governing how shared materials are handled and does not modify commercial terms, pricing, or service obligations.**

The other answers say the NDA covers SOC reports, penetration-test materials and FedRAMP, NIST 800-171 and ISO 27001:2022 documentation. Deltek describes the NDA as mandatory for self-service access but says users need not execute it for each download.

### 4.5 AWS

**Sources:** [AWS GDPR DPA PDF](https://d1.awsstatic.com/legal/aws-gdpr/AWS_GDPR_DPA.pdf) and [AWS DPA PDF](https://d1.awsstatic.com/legal/aws-dpa/aws-dpa.pdf). Both yielded the same wording for §6.1 of the AWS Data Processing Addendum. The record gives a character count (29,187) but does not document a byte comparison.

**Verified excerpt, §6.1:** The [July AWS entry](./20261030-trust-center-research/03-subprocessor-practices.md#aws) lacked the objection options.

> **6.1 Authorized Sub-processors.** Customer provides general authorization to AWS’s use of sub-processors to provide processing activities on Customer Data on behalf of Customer (“Sub-processors”) in accordance with this Section. The AWS website (currently posted at <https://aws.amazon.com/compliance/sub-processors/>) lists Sub-processors that are currently engaged by AWS. **At least 30 days before AWS engages a Sub-processor, AWS will update the applicable website and provide Customer with a mechanism to obtain notice of that update. To object to a Sub-processor, Customer can: (i) terminate the Agreement pursuant to its terms; (ii) cease using the Service for which AWS has engaged the Sub-processor; or (iii) move the relevant Customer Data to another Region where AWS has not engaged the Sub-processor.**

The **30 days** apply to advance notice. Section 6.1 lists termination under the agreement, stopping use of the affected service and moving the relevant data to another region. It does not specify a separate objection deadline, negotiation process or refund entitlement. This passage alone does not establish that the options are exclusive or when they expire.

### 4.6 OneTrust

The [July OneTrust entry](./20261030-trust-center-research/01-tooling-landscape.md#onetrust-trust--compliance--certification-automation) distinguished the customer portal from the audit-report portal. The December pass found three separate public entry points:

1. **[Public trust hub](https://www.onetrust.com/trust/):** Direct PDF and XLSM downloads included ISO 27001/27701/27017/27018, ISO 9001, HITRUST, TISAX, Standard SIG 2025 Core, Security & Architecture Whitepaper v7, 2026 disaster recovery and business continuity memos, and the AI Transparency Report.
2. **[Knowledge portal](https://my.onetrust.com/s/):** The [List of Subprocessors](https://my.onetrust.com/s/article/List-of-Subprocessors?language=en_US), dated October 9, 2026, grouped Tugboat Services / Certification Automation under Tech Risk & Compliance. The portal also linked to PCI DSS, TX-RAMP, ENS, CAIQ v4.0.3 and EcoVadis documents.
3. **Audit-report portal:** Links from the public hub to the OneTrust SOC 2 Type II report, Certification Automation audit report, ISO 42001 and the 2026 Penetration Test Executive Summary led to an email sign-in screen. The recorded address is incomplete (`https://trustcenter-privacy.my.onetrust.com/trust-center-portal/#/...`); follow the report links from the public hub. No visitor terms link appeared on that screen. **Not verified:** which terms, if any, visitors must accept after sign-in.

**Source for the knowledge portal only:** [my.OneTrust.com Terms of Use (PDF)](https://my.onetrust.com/s/myOtTerms.pdf), version `v20210929`, © 2021 OneTrust LLC. Do not attribute this document's liability cap to the audit-report portal.

- **§5, verified excerpt:** “TO THE MAXIMUM EXTENT PERMITTED BY LAW, ONETRUST DISCLAIMS AND EXCLUDES ALL WARRANTIES, CONDITIONS, GUARANTEES, REPRESENTATIONS, OR OTHER TERMS OF ANY KIND […] (INCLUDING (A) ANY ERRORS IN OR OMISSIONS FROM THE SITE, INCLUDING BUT NOT LIMITED TO TECHNICAL INACCURACIES AND TYPOGRAPHICAL ERRORS […]) (ALL OF WHICH ARE PROVIDED 'AS IS' AND 'AS AVAILABLE' AND WITH ALL FAULTS AND DEFECTS).”
- **§6, liability:** The terms exclude liability for “YOUR USE OF THE SITE OR YOUR RELIANCE ON THE INFORMATION CONTAINED IN THE SITE”, with a **$1,000** fallback cap where full exclusion is unenforceable. For comparison, the [July Vanta entry](./20261030-trust-center-research/01-tooling-landscape.md#vanta-trust-center-trustpage-acquisition) records a $100 cap in Vanta's External User Terms.
- **§14, verified excerpt:** “provided the Terms do not supersede any preexisting agreement between the parties governing use of, or any right to, OneTrust products, websites, or services granted under such preexisting agreement, which will continue to govern such use and rights.”

## 5. Incident reports, corrections and missing sources

The results for `G1.4` vary by source. In particular, a replacement source can establish a commitment without confirming the wording of a lost page.

### 5.1 Treviya and fremforge

**Treviya:** The [audits and status page](https://treviya.com/trust/audits), stamped `v2026.04 · ledger consistent`, confirmed the [July post-mortem findings](./20261030-trust-center-research/04-goodfaith-transparency-corrections.md#status-page--postmortem-publication-commitments). Treviya promises a written status-page post-mortem within **72 hours** for material incidents and 12 months of public history for minor incidents. It lists a recovery time objective of at most 4 hours for catastrophic failures and a recovery point objective of at most 15 minutes for ledger and account data.

**fremforge — alternative source:** The July runbook URL, `https://docs.frem.sh/runbooks/post-mortem-template/`, returned **HTTP 404** even though SLA §5.4 still referenced it. The [fremforge SLA](https://www.frem.sh/legal/sla/) (fremverk ApS, Denmark; v1.18, November 5, 2026) supports the 14-day figure but specifies a different trigger from the July snippet. Section 8.2 extends the credit-claim deadline from 30 to 90 days when a post-mortem is published.

**Verified excerpt, §9, Incident communication:**

> Post-mortem publication on the status page **within 14 days** of resolution of any incident affecting Customer data or availability, documenting timeline, root cause, and corrective actions.

**Public corrections:** The [fremforge Trust page](https://www.frem.sh/trust/) (v1.18, December 23, 2026) documents how the vendor corrected its own trust claims. It withdrew unsupported certification claims for Bunny CDN and Visma Dinero, a different kind of correction from Buttondown's addition of missing vendors. [Appendix B](#appendix-b-fremforge-correction-history) lists the changes by version. The page also repeats the 14-day incident commitment and states: “Any change is announced 30 days in advance to the security mailing list and on this page” for subprocessor changes.

### 5.2 Correction and review policies

Four of five requests returned text. The July [correction examples](./20261030-trust-center-research/04-goodfaith-transparency-corrections.md#corrections-policy-for-websitemarketing-content-if-you-find-an-error-we-will-fix-it-within-x) and [review-cadence examples](./20261030-trust-center-research/04-goodfaith-transparency-corrections.md#docs-last-reviewed--review-cadence-commitments-standalone-beyond-affine-above) included incomplete snippets. The bracketed words below refer to July reconstructions, not vendor wording.

| Source | Retrieval and page date | Finding and source wording |
|---|---|---|
| [Classlist](https://www.classlist.com/whatsapp-vs-classlist-for-pta-communication-in-2026) | HTTP 200; reviewed April 2026 | **Confirmed verbatim.** “If you believe any information on this page is inaccurate or out of date, please contact hello@classlist.com. We review comparison pages quarterly and act promptly on factual corrections.” |
| [One Step GPS](https://www.onestepgps.com/blog/verizon-connect-vs-one-step-gps) | HTTP 200; March 30, 2026; data reviewed January 9, 2026 | **Verified excerpt.** The page supports July's `[corrected]` ending: “If you believe any information on this page is inaccurate or out of date, we encourage providers and users to report it to us so it can be reviewed and corrected.” |
| [Merchynt](https://www.merchynt.com/ai-seo-tool-comparison-paige-vs-soci) | HTTP 200; features checked October 8, 2026 | **Corrected.** July supplied `[correct]`. The page reads: “Corrections: If you believe any information on this page is inaccurate, outdated, or unfair, please contact us at hello@merchynt.com and we will review and update the content promptly.” |
| [RobinGO Tours](https://robingo.co.uk/en/pages/security-centre) | HTTP 200 | **Verified excerpt.** “If you believe any information on this page is inaccurate, or if you are the legitimate owner of a listed website or social media account, please contact us. We will review the information and make any necessary corrections or removals as soon as possible.” |
| Operators Weekly (`https://operatorsweekly.com/methodology/`) | HTTP 525; TLS handshake failed | **Not verified.** No page text was available from this request. This does not establish permanent removal. |

### 5.3 Tuta

**Not verified:** No subprocessor notice period was found in the public materials examined. The pass did not inspect the Order Processing Agreement. The [July search](./20261030-trust-center-research/03-subprocessor-practices.md#tuta-tutanota) also found no period. Neither search establishes that Tuta has no such term.

Tuta (Tutao GmbH, Hanover, Germany) advertises a “GDPR data processing agreement” on its [business page](https://tuta.com/business) and calls it an “Order Processing Agreement” on its [security page](https://tuta.com/security). The pass rendered the [security FAQ](https://tuta.com/support/security) and [how-to guide](https://tuta.com/support/howto). The guide describes **where to sign**, not who can read the agreement or whether another copy is available.

> Under Settings -> Subscription, you can also sign the 'Order processing agreement' if you need to comply with the GDPR, switch your 'Payment interval' from monthly to yearly, and check your price per year.

Other public materials do not answer the notice question:

- **[Terms](https://tuta.com/terms), February 23, 2022, §4.5:** “Tutao has the right to use services of third parties for the service provision at any time and in any amount.” The one-month objection and cancellation period in §4.3 concerns non-material contract changes, not specifically new subprocessors.
- **[Privacy policy](https://tuta.com/privacy-policy), November 13, 2025:** Tutao describes encrypted storage on its own servers in ISO 27001-certified data centers in Germany and says it does not use third-party analytics. It states: “With the exception of payment data as stated above [authorized credit institution for direct debit; PayPal (Europe) for PayPal or credit card], we will not disclose your personal data including your email address to third parties.”
- Requests to `https://tuta.com/gdpr` and `https://tuta.com/blog/tutanota-data-processing-agreement` returned HTTP 404.

## 6. Remaining gaps and citation limits

| ID | What the pass established | What remains unverified or needs care |
|---|---|---|
| `G2.1` Agreements not inspected | [Public portal pages](#2-public-trust-portals), [Deltek's FAQ](#44-deltek-trust-center-nda), [OneTrust's knowledge-portal terms](#46-onetrust) and [Tuta's signing instructions](#53-tuta) describe different things. | No authenticated agreement text was inspected for SafeBase/Drata, Vanta, Conveyor, Wolfia, OneTrust or Tuta. Obtain the applicable text before citing what a user must accept or assigning Tuta a notice period. |
| `G2.2` Changed, corrected or unavailable sources | The [citation guide](#citation-guide) identifies changes to the July findings. The [fremforge SLA](#51-treviya-and-fremforge) supports a deadline independently of the runbook. | Do not quote the unavailable runbook or [Operators Weekly snippet](#52-correction-and-review-policies) as verified. Check the cited edition and trigger before reusing any time window. |

## Appendix A: Portal observations

These observations identify what rendered during the [nine-portal check](#2-public-trust-portals). Counts, badges and claims describe what the vendors displayed, not independent findings about their certifications or controls.

- **Anthropic:** The compliance matrix listed SOC 2 Type 2, ISO 27001/27018/27701/42001, CSA STAR, HIPAA and NIST 800-171. AWS/GCP managed tracks showed “In-Process Q2 2027”. The list contained 22 subprocessors. Updates included ISO/HIPAA/SOC 3 certificates on December 22, 2026 and additions of Parallel Web Systems for web search and hCaptcha (Intuition Machines, Inc.) for bot detection across non-Government products on October 14, 2026.
- **Snowflake:** The catalog listed 2026 SOC 2 Type 2, quarterly SOC 1 Type II reports (April, July and October), ISO 27001/27017/27018/42001/9001/22301, PCI-DSS 4.0.1 AoC and SRM, FedRAMP High/DoD IL5, HITRUST, DORA, NIS2, a DTIA dated May 1, 2025 and an October 2026 Cyber COI.
- **Notion:** “Trust center by Wolfia” offered `Get access`, `Connect via MCP`, `Subscribe to updates` and `Ask AI`. The 2026 feed listed a Data Residency White Paper (December 22), Slack Connector Security Feature Guidebook (November 9) and MCP and AI Security White Paper (November 3).
- **Deltek:** All five “Trust Center NDA” entries rendered. See [§4.4](#44-deltek-trust-center-nda) for two excerpts and a summary of the other three.
- **Scytale:** The portal showed more than 30 public control summaries, 12 FAQs and SOC 2 Type II, ISO 27001:2022, GDPR, CSA Star and ISO 42001 badges. FAQ excerpts: “Our DPA is part of our T&Cs”; “We publish our current sub-processor list in this Trust Center. We give advance notice before adding or replacing a sub-processor, and you can object”; breach notification “as soon as possible […] ahead of the 72 hours GDPR requires.” The last statement is Scytale's wording, not an assessment of GDPR requirements.
- **Oneleet:** Both addresses showed “Updated 27 minutes ago”, “ISO 27001: Certified”, “SOC 2 Type 2: In progress”, a vulnerability disclosure tab and a control checklist. The SOC 2 Type 1 report required an access request.
- **Figma:** The portal showed 24 documents and 16 badges, covered both the core Figma Platform and Figma Weave, and directed visitors to “reviewing the relevant terms Privacy Policy at Figma Legal before getting started.”
- **MongoDB:** The portal listed 15 documents and 20 badges. Announcements included a link to the VoyageAI Trust Portal (July 13, 2026) and an F5 BIG-IP non-impact notice (October 21, 2025).
- **Vanta:** The portal listed 73 resources, 35 controls, 41 subprocessors, 14 FAQs and 21 updates. Badges included SOC 2 Type II, FedRAMP 20x, ISO 27001:2022, ISO/IEC 42001:2023 and ISO 27701.

## Appendix B: fremforge correction history

These are the vendor's accounts of corrections in its [Trust page](https://www.frem.sh/trust/) and [SLA](https://www.frem.sh/legal/sla/) histories. They illustrate [public correction practices](#51-treviya-and-fremforge), not independent checks of the underlying systems or suppliers.

- **August 5, 2026 — Trust v1.8 and v1.9:** After comparing the cookie table with application code, fremforge changed `session` from session-only to 7 days and `lang` from 1 year to `Max-Age=2147483647`. It removed a web application firewall (WAF) role from Bunny CDN's subprocessor row.
- **October 4, 2026 — Trust v1.11:** The vendor withdrew its claim that static-site pull zones used Bunny Shield Advanced CRS WAF: “since 2026-05-09, before go-live, every fremforge pull zone has run with the WAF disabled”.
- **November 5, 2026 — Trust v1.15:** The vendor removed “SOC 2 Type II (2023)” from Bunny CDN's entry: “The SOC 2 report belongs to an unrelated company of a similar name, not to BunnyWay d.o.o.” It changed the initial ISO 27001 year from 2025 to 2024.
- **November 5, 2026 — Trust v1.16:** The vendor withdrew Visma Dinero ApS's ISO 27001 claim after finding that Visma's group certificate did not cover Dinero.
- **November 5, 2026 — SLA v1.17 and v1.18:** The vendor corrected the third-line probe operator's identity for `updown.io` (“Adrien Rey-Jarthon, a French sole trader (EI) […] '87 Seconds SARL' and its SIRET were wrong”) and the scope of non-EU points of presence before replacing `updown.io` with Phare (Lightkeeper OÜ, Estonia).
- **December 23, 2026 — Trust v1.18:** The vendor changed the `.sh` note from “no backups leave `eu-de`” to “Copies of backups go to `eu-nl` (Netherlands), as DPA Annex A.9 says.”
