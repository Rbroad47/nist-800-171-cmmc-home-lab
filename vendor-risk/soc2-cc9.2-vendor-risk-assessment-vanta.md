# SOC 2 CC9.2 Vendor Risk Assessment: Compliance Automation Platform (Vanta)

**Lab:** SOC 2 Type II readiness home lab (Vanta trial, mock consulting entity), cross-referenced to the NIST 800-171 / CMMC Level 2 home lab
**Version:** 1.0, December 2026
**Assessor:** Russell "Dusty" Broad, CISA, Security+
**Assessment date:** [YYYY-MM-DD]
**Status:** Template with illustrative results. Vendor facts in §4 and §6 come from Vanta's public documents as of 2026-12-14 (sources in §4a). Anything still in [brackets] needs data from the trial, the contract or the SOC 2 report itself. Scores and gap-log rows marked *illustrative* are examples, not findings from a real review.

> **Read this first:** This file assesses Vanta *as a vendor* of the mock consulting entity. Vendor
> facts are taken only from Vanta's **public** pages (security page, Information Security Addendum,
> subprocessor list, help center), each cited in §4a. They are what Vanta says about itself, not
> results I tested or read in its SOC 2 report. Items that need the report, the contract or the trial's
> own integration screens stay in [brackets]. No customer data, credentials or report contents are
> reproduced here. A SOC 2 report is usually shared under NDA; summarize it, don't paste it.

---

## 1. Purpose and scope

The SOC 2 lab uses a compliance automation platform to collect evidence for the Security criterion.
To do that, the platform connects to the entity's identity provider, cloud accounts, code repositories
and endpoints. That makes the compliance tool one of the most connected vendors in the environment.
This assessment applies the entity's vendor management process to it.

- **SOC 2 criterion in scope:** CC9.2 (Security / Common Criteria). Related: CC3.2 risk identification, CC3.4 change in vendors, CC6.1 logical access, CC2.3 external communication.
- **800-171 / CMMC cross-reference:** 3.1.20 (external system connections), 3.11.1 (risk assessment), 3.12.4 (SSP), and Rev. 3 additions 03.16.03 and 03.17 (see Section 10).
- **Out of scope:** the privacy-related CC9.2 points of focus (privacy commitments), because the lab covers the Security criterion only.

CC9.2 text (AICPA TSC): *The entity assesses and manages risks associated with vendors and business partners.*

---

## 2. CC9.2 points of focus → where this file covers them

| # | CC9.2 point of focus | Where it's handled here | Evidence an auditor asks for |
|---|---|---|---|
| 1 | Establishes requirements for vendor and business partner engagements | §3 tiering criteria, §6 required documents | Vendor management policy; contract security terms |
| 2 | Assesses vendor and business partner risks | §4 profile, §5 inherent risk, §7 report review | Completed vendor assessment per critical vendor |
| 3 | Assigns responsibility and accountability for managing vendors | §3 vendor owner column | Named owner per vendor in the inventory |
| 4 | Establishes communication protocols for vendors | §6 Q-17 to Q-19 (breach notice, contacts) | Contract notice clause; security contact on file |
| 5 | Establishes exception handling procedures from vendors | §9 decision with conditions | Documented risk acceptance with approver and expiry |
| 6 | Assesses vendor and business partner performance | §11 annual review | Annual review record; current report on file |
| 7 | Implements procedures for addressing issues identified during assessments | §8 CUEC map, §12 gap log | Remediation tickets tied to findings |
| 8 | Implements procedures for terminating vendor relationships | §11 offboarding steps | Offboarding checklist; data deletion confirmation |
| 9 | Obtains confidentiality commitments from vendors | §6 Q-05, Q-06 | Signed agreement with confidentiality terms |
| 10 | Assesses compliance with confidentiality commitments | §7 report review, §11 annual review | Review notes showing commitments checked |

Check the current AICPA TSC text before relying on this list. Points of focus guide the design; they
aren't each a required control.

---

## 3. Vendor inventory and tiering (mock entity)

Tiering criteria:

| Tier | Criteria | Review depth | Review cycle |
|---|---|---|---|
| 1 — Critical | Admin or read access to production / identity systems, **or** stores confidential data, **or** outage stops the business | Full questionnaire + SOC 2 Type II review + CUEC mapping | Annual, plus on major change |
| 2 — Moderate | Holds internal data but no system access; outage is an inconvenience | Short questionnaire + SOC 2 or equivalent if available | Every 2 years |
| 3 — Low | No data, no access (e.g., a design tool with public content only) | Inventory entry only | On renewal |

| Vendor | Service | Data / access | Tier | Vendor owner | Last review |
|---|---|---|---|---|---|
| Vanta | Compliance automation | Read access to connected systems; stores evidence, policies, personnel and device records | 1 | [Owner] | [This assessment] |
| [Identity provider] | SSO / MFA | Authenticates all users | [1] | [Owner] | [ ] |
| [Productivity suite / email] | Email, documents | Confidential business data | [1] | [Owner] | [ ] |
| [Cloud host] | Hosting | Production systems | [1] | [Owner] | [ ] |
| [Other SaaS] | [ ] | [ ] | [ ] | [Owner] | [ ] |

---

## 4. Vendor profile: Vanta

Public facts as of 2026-12-14. Source tags like [S1] point to §4a.

| Item | Detail |
|---|---|
| Service used | Compliance automation for SOC 2 readiness (trial under the mock consulting entity) |
| Business purpose | Continuous evidence collection (MFA, encryption, access reviews), policy management, readiness tracking |
| Contract / terms | [Trial terms / order form; date accepted]. The Information Security Addendum [S2] is part of Vanta's customer terms; confirm it applies to a trial. |
| Integration access model | Read-only by default, built on least privilege; collects configuration and metadata, not the data inside systems [S4]. Write access only for specific features such as creating remediation tickets, posting notifications or commenting on issues [S5]. |
| Examples from Vanta's docs | Okta: six read-only API scopes, and Vanta states it makes no writes to Okta [S6]. GitHub: a GitHub App with read-only access by default; read/write is optional and not needed for monitoring [S7]. AWS: an IAM role with the AWS-managed SecurityAudit policy plus a VantaAdditionalPermissions policy that varies with the products enabled [S8]. |
| Integrations connected in the lab | [List each one from the trial's Integrations page] |
| Permission granted per integration | [Integrations page → View Details shows the exact permissions [S4]. Copy them here and flag any with write access] |
| Data the vendor stores | [Evidence screenshots and exports, policy documents, personnel list, device inventory, test results] |
| Hosting | AWS-managed data centers [S2]. AWS is listed for US, EU or AUS hosting, and MongoDB for database hosting [S3]. An EU data centre option exists [S9]. Lab region: [US / EU / AUS] |
| Encryption | TLS 1.2+ in transit with HSTS; AES-256 at rest plus field-level encryption for sensitive data; keys in AWS KMS with FIPS 140-2 validated HSMs [S1][S2] |
| Subprocessors | Published list with 41 entries as of 2026-12-14, including AWS, MongoDB, Cloudflare, Datadog and Snowflake, and AI providers OpenAI, Anthropic, Google and Microsoft [S3]. The page shows no list date or change-notice statement. |
| Assurance reports available | SOC 2 Type II (Security, Availability, Confidentiality, Processing Integrity); ISO 27001 with 27017/27018; ISO 27701; ISO 42001 [S1][S2]. Reports are on the Trust Center [S1]. Report period and exceptions: [from the report] |
| Penetration testing | Third party at least annually; Vanta names Doyensec as its preferred partner. Summaries on the Trust Center or on request [S1][S2]. Stated fix times for vulnerabilities affecting customer data: Critical 7 days, High 30, Medium 60, Low 90 [S2]. |
| Breach notice | Prompt, and within 72 hours of becoming aware of a Security Incident [S2] |
| Data deletion | Customer instance expunged within 365 days of termination; customer-requested deletions within 30 days. Backups may be kept where law requires [S2]. |
| Security contact | [Not found on the public pages reviewed. Get it from the contract or the Trust Center] |

### 4a. Sources for vendor facts (accessed 2026-12-14)

- [S1] Vanta, *Security and privacy at Vanta*: https://www.vanta.com/company/security
- [S2] Vanta, *Information Security Addendum*: https://www.vanta.com/legal/information-security-addendum
- [S3] Vanta Trust Center, *Subprocessors*: https://trust.vanta.com/subprocessors
- [S4] Vanta Help Center, *What access does Vanta have into integrations?*: https://help.vanta.com/en/articles/12772075-what-access-does-vanta-have-into-integrations
- [S5] Vanta Help Center, *How to work with system owners to connect integrations*: https://help.vanta.com/en/articles/15878268-how-to-work-with-system-owners-to-connect-integrations
- [S6] Vanta Help Center, *Okta: Quickstart*: https://help.vanta.com/en/articles/15062074-okta-quickstart
- [S7] Vanta Help Center, *GitHub: Integration Guide*: https://help.vanta.com/en/articles/14845240-github-integration-guide
- [S8] Vanta Help Center, AWS integration permissions: https://help.vanta.com/en/articles/11345613
- [S9] Vanta, *Announcing Vanta's EU data centre*: https://www.vanta.com/resources/accelerating-international-momentum-announcing-vantas-eu-data-centre
- [S10] Vanta Help Center, *Connecting Vanta & Okta*: https://help.vanta.com/hc/en-us/articles/16719163481748-Connecting-Vanta-Okta

Vendor pages change. Re-check them at each annual review (§11) and record the date.

---

## 5. Inherent risk rating (before controls)

Scale: 1 (low) to 5 (high). Inherent risk = highest single factor, raised one level if three or more factors score 4+.
Scores below are *illustrative* for a typical compliance automation platform; replace with your own.

| Factor | Question | Score (*illustrative*) | Rationale |
|---|---|---|---|
| Data sensitivity | How sensitive is the data the vendor stores? | 4 | Evidence exports can show configurations, user lists and gaps an attacker would want |
| System access | What can the vendor reach? | 4 | API connections into identity, cloud and code systems. Read-only by default per vendor docs [S4], but broad read across systems |
| Concentration | Could one compromise reach many systems? | 5 | One platform holds connections to most in-scope systems |
| Business criticality | What happens if it's down? | 2 | Evidence collection pauses; operations continue |
| Substitutability | How hard to replace? | 3 | Evidence and policies can be exported; integrations must be rebuilt |
| Regulatory exposure | Does it touch regulated data? | [2] | No CUI or personal data beyond workforce records [confirm] |
| **Inherent risk** | | **High** (*illustrative*) | Concentration plus three factors at 4 or higher |

---

## 6. Due diligence questionnaire (Tier 1)

Answers below come from Vanta's public documents; the Evidence column gives the §4a source. Rows still in [brackets] need the SOC 2 report, the contract or the trial itself. Don't paste NDA content.

| ID | Area | Question | Answer | Evidence |
|---|---|---|---|---|
| Q-01 | Assurance | Do you have a current SOC 2 Type II report covering Security? Period covered? | SOC 2 Type II available via the Trust Center; covers Security, Availability, Confidentiality, Processing Integrity. Period: [from report] | S1, S2 |
| Q-02 | Assurance | Was the opinion unqualified? Any exceptions noted in Section 4? | [From report Section 1 and Section 4] | [Report] |
| Q-03 | Assurance | Is a bridge letter available for the gap between period end and today? | [Request from vendor if period end is more than 3 months ago] | [ ] |
| Q-04 | Assurance | Other certifications (ISO 27001, FedRAMP, etc.)? | ISO 27001 (with 27017/27018), ISO 27701, ISO 42001 | S1, S2 |
| Q-05 | Contract | Does the agreement include confidentiality terms covering customer data? | Information Security Addendum sets security commitments for Customer Information. [Confirm confidentiality terms in the MSA / trial terms] | S2 |
| Q-06 | Contract | Does the agreement limit the vendor's use of customer data? | [ ] | [ ] |
| Q-07 | Access | What permission does each integration request? Is read-only available for each? | Read-only by default; write only for features like tickets or notifications. Exact permissions shown per integration under View Details. Okta read-only scopes; GitHub read-only unless read/write chosen; AWS SecurityAudit + additional policy | S4–S8 |
| Q-08 | Access | How are integration tokens / keys stored and rotated on the vendor side? | [ ] | [ ] |
| Q-09 | Access | Which vendor employees can see customer data, and how is that access approved and logged? | Role-based least privilege; 2FA for all production access; formal approval for access to systems with customer data; access audits at least annually; leavers revoked within 1 business day | S2 |
| Q-10 | Access | Does the platform support SSO and enforce MFA for customer users? | Vanta's Okta setup guide lists logging in to Vanta through Okta SSO as an option. [Confirm MFA enforcement in the trial] | S10 |
| Q-11 | Access | Can customer admins restrict roles inside the platform (least privilege)? | [ ] | [ ] |
| Q-12 | Data | Is customer data encrypted in transit and at rest? | Yes. TLS 1.2+ with HSTS in transit; AES-256 at rest plus field-level encryption | S1, S2 |
| Q-13 | Data | Where is data hosted? Is it separated per customer? | AWS-managed data centers; US, EU or AUS hosting listed. Tenant separation: [not stated on public pages; check SOC 2 system description] | S2, S3, S9 |
| Q-14 | Data | What is the retention period, and how is data deleted at termination? | Instance expunged within 365 days of termination; requested deletions within 30 days | S2 |
| Q-15 | Data | Can all evidence and policies be exported in a usable format? | [ ] | [ ] |
| Q-16 | Subprocessors | Is there a published subprocessor list, and are customers notified of changes? | Published list (41 entries on 2026-12-14). Change-notice terms not stated on the page: [check DPA] | S3 |
| Q-17 | Incident | What is the contractual breach notification window? | Within 72 hours of becoming aware of a Security Incident | S2 |
| Q-18 | Incident | Is there a named security contact for customers? | [Not found on public pages reviewed] | [ ] |
| Q-19 | Incident | Has the vendor disclosed any security incidents in the last [24] months? | [ ] | [ ] |
| Q-20 | Resilience | Are availability commitments and backup / recovery practices documented? | Daily and weekly backups, periodically tested; BC/DR plans tested at least annually. [Availability SLA: check contract] | S2 |
| Q-21 | Change | How are customers told about material changes to the service or integrations? | [ ] | [ ] |

---

## 7. SOC 2 report review checklist

Use this when reading the vendor's report. The goal is to decide how much you can rely on it, not to re-audit the vendor.

| # | Check | What to look for | Result |
|---|---|---|---|
| R-1 | Report type | Type II (operating effectiveness over a period), not Type I | [ ] |
| R-2 | Period | Period end within the last 12 months; bridge letter covers the gap | [ ] |
| R-3 | Criteria in scope | Security at minimum; Availability / Confidentiality if relied on | [ ] |
| R-4 | System description | The service you actually use is in the described system boundary | [ ] |
| R-5 | Opinion (Section 1) | Unqualified, or understand every qualification | [ ] |
| R-6 | Exceptions (Section 4) | List each exception; note whether it affects your use (e.g., access, change, monitoring) | [ ] |
| R-7 | Subservice organizations | Carve-out or inclusive? If carve-out, which providers, and do you need their reports? | [ ] |
| R-8 | Complementary subservice org controls (CSOCs) | Controls the vendor assumes its own providers run | [ ] |
| R-9 | Complementary user entity controls (CUECs) | Controls **you** must run for the vendor's controls to work. Map in §8 | [ ] |
| R-10 | Auditor | CPA firm named; report signed and dated | [ ] |

---

## 8. CUEC mapping: what the customer still owns

A vendor's SOC 2 report only covers the vendor's side. The CUEC list says what the customer has to do.
Copy each CUEC from the vendor's report (summarized in your own words), then map it to your own control.
The example rows show common CUEC *types*; they are not quoted from any report.

| # | CUEC (summarize from report) | Our control | Owner | Evidence | Status |
|---|---|---|---|---|---|
| 1 | *Example type:* Customer manages which of its users can access the platform | Quarterly access review of platform users; joiner/leaver checklist includes the platform | [Owner] | Access review record | [ ] |
| 2 | *Example type:* Customer enforces MFA / SSO for its users | Platform login through SSO with MFA required | [Owner] | SSO config screenshot | [ ] |
| 3 | *Example type:* Customer grants integrations least-privilege permissions | Read-only roles for every integration; reviewed at each review cycle | [Owner] | Integration permission list (§4) | [ ] |
| 4 | *Example type:* Customer reviews alerts and results the platform produces | Weekly review of failing tests; tracked to closure | [Owner] | Review log | [ ] |
| 5 | *Example type:* Customer notifies vendor of suspected compromise | Incident Response Policy (POL-02) lists vendor contacts | [Owner] | POL-02 contact list | [ ] |
| [6] | [From report] | [ ] | [ ] | [ ] | [ ] |

---

## 9. Residual risk and decision

| Item | Entry |
|---|---|
| Inherent risk | [High] (*illustrative*, §5) |
| Key mitigations | [SOC 2 Type II with no relevant exceptions; read-only integrations; SSO + MFA; quarterly access review; data export tested] |
| Residual risk | [Low / Moderate / High] |
| Decision | [Approve / Approve with conditions / Do not approve] |
| Conditions | [e.g., remove any integration with write scope; obtain bridge letter; confirm deletion terms in writing] |
| Risk acceptance (if any) | [What is accepted, approver, expiry date] |
| Approver | [Name, role] |
| Next review | [YYYY-MM-DD] (Tier 1: annual) |

---

## 10. CMMC / NIST 800-171 cross-reference

The two frameworks treat vendors differently:

| | SOC 2 CC9.2 | NIST 800-171 Rev. 2 / CMMC Level 2 |
|---|---|---|
| Main question | Does the entity assess and manage vendor risk? | Are external systems and service providers controlled, and is CUI protected wherever it goes? |
| Where it shows up | One criterion with points of focus | No dedicated family in Rev. 2. Pieces in 3.1.20, 3.11.1, 3.12.4, plus DFARS 252.204-7012 cloud requirements |
| Rev. 3 change | n/a | Adds 03.16.03 External System Services and the 03.17 Supply Chain Risk Management family |
| Scoping effect | Vendor stays a vendor | A provider that touches CUI or security protection data may come into the assessment scope |

Notes for the CMMC lab:

- **3.1.20 (external connections):** every integration in §4 is a connection to an external system. List them in the SSP's external connections section.
- **3.11.1 (risk assessment):** add the compliance platform to the risk register as a concentration risk. Suggested entry below.
- **Scoping:** CMMC Level 2 scoping guidance treats External Service Providers and cloud providers differently depending on whether they process, store or transmit CUI or Security Protection Data. A compliance tool holding security evidence about an in-scope system deserves a scoping decision in the SSP. Check the current 32 CFR Part 170 text and DoD scoping guide before deciding; don't assume.
- **No CUI in the tool:** if the platform were used for the CMMC lab, the SSP should state that no CUI is uploaded as evidence, and evidence should be sanitized first.

Suggested risk register entry (*illustrative*):

| Risk ID | Risk | Likelihood | Impact | Rating | Treatment |
|---|---|---|---|---|---|
| [R-00x] | Compromise of the compliance platform exposes connected systems and security evidence | [2] | [5] | [ ] | Read-only integrations; SSO + MFA; annual vendor review; sanitize evidence |

---

## 11. Ongoing monitoring and offboarding

Ongoing (Tier 1, annual unless noted):

- [ ] Obtain the new SOC 2 report or bridge letter; repeat §7
- [ ] Re-check integration permissions against §4 (quarterly)
- [ ] Re-check the subprocessor list for changes
- [ ] Review platform user access with the quarterly access review
- [ ] Note any vendor-disclosed incidents and decide if re-assessment is needed

Offboarding:

- [ ] Export evidence, policies and reports; confirm the export opens
- [ ] Disconnect every integration in the platform
- [ ] Revoke the tokens, keys or app registrations on **our** side (identity provider, cloud, code host). Disconnecting in the vendor UI isn't enough.
- [ ] Remove any device agents
- [ ] Request data deletion in writing; file the vendor's confirmation
- [ ] Update the vendor inventory and SSP external connections

---

## 12. Gap log (*illustrative*)

Example gaps a first pass at a vendor program commonly turns up. Replace with what you actually find.

| Gap ID | Gap | CC9.2 point of focus | 800-171 ref | Planned action | Status |
|---|---|---|---|---|---|
| VR-01 | No written vendor management procedure or tiering | 1, 3 | 3.11.1 | Adopt §3 tiering in a vendor management policy | [Open] |
| VR-02 | Integration permissions not recorded at connect time | 2 | 3.1.20 | Complete §4 permission list from the integrations page | [Open] |
| VR-03 | CUECs from the vendor's report not mapped to owned controls | 7 | — | Complete §8 | [Open] |
| VR-04 | No offboarding steps for SaaS integrations | 8 | 3.1.20 | Adopt §11 offboarding checklist | [Open] |
| VR-05 | Compliance platform not in the risk register | 2 | 3.11.1 | Add §10 risk entry | [Open] |

---

*Mock environment for education and portfolio use. Not an assessment of any vendor's actual security
posture, not an official SOC 2 or CMMC assessment, and not legal advice.*
