# Home GRC Lab: NIST SP 800-171 / CMMC Level 2 Readiness Package

![Cover](images/cover.png)

A sanitized compliance package built against a home network scoped as a mock CUI environment. It's meant as a portfolio sample and as reusable templates for anyone building their own 800-171 or CMMC lab.

**Author:** Russell "Dusty" Broad, CISA, Security+ · [Medium](https://medium.com/@rbroad47)
**Framework:** NIST SP 800-171 Rev. 2 (110 requirements) · CMMC Level 2 · NIST CSF 2.0 for the governance approach

📝 **Write-up:** [CMMC Phase 2 Is Paused. I Finished My NIST 800-171 Home Lab Anyway.](https://medium.com/@rbroad47/cmmc-phase-2-is-paused-i-finished-my-nist-800-171-home-lab-anyway-a1f72cb4257b) · Earlier assessment: [Auditing My Home Network Against NIST CSF 2.0](https://medium.com/@rbroad47/auditing-my-home-network-against-nist-csf-2-0-a-hands-on-guide-to-practical-risk-management-ff0dcf6deb43)

## What's in the repo

| Artifact | 800-171 requirement | File |
|---|---|---|
| System Security Plan (v2.0) with current and target network diagrams | 3.12.4 | [`ssp/SSP_Home_GRC_Lab_Environment.docx`](ssp/SSP_Home_GRC_Lab_Environment.docx) |
| Control assessment (49 requirements) + risk register (v2.0) | 3.11.1, 3.12.1 | [`workbooks/Control_Assessment_and_Risk_Register.xlsx`](workbooks/Control_Assessment_and_Risk_Register.xlsx) |
| POA&M + 110-requirement control implementation matrix | 3.12.2 | [`workbooks/POAM_and_Control_Matrix_Home_GRC_Lab.xlsx`](workbooks/POAM_and_Control_Matrix_Home_GRC_Lab.xlsx) |
| Access Control Policy (POL-01) | 3.1, 3.5, 3.13.1/.3/.5/.6 | [`policies/POL-01_Access_Control_Policy.docx`](policies/POL-01_Access_Control_Policy.docx) |
| Incident Response Policy (POL-02) | 3.6, 3.3.1/.2/.7, 3.14.6/.7, 3.8.9 | [`policies/POL-02_Incident_Response_Policy.docx`](policies/POL-02_Incident_Response_Policy.docx) |
| Configuration Management Policy (POL-03) | 3.4, 3.11.2/.3, 3.14.1/.3 | [`policies/POL-03_Configuration_Management_Policy.docx`](policies/POL-03_Configuration_Management_Policy.docx) |
| Executive summary & gap analysis memo | — | [`reports/Executive_Summary_Gap_Analysis_Home_GRC_Lab.docx`](reports/Executive_Summary_Gap_Analysis_Home_GRC_Lab.docx) |
| SOC 2 CC8.1 ↔ 800-171 3.4 Change Management Crosswalk | 3.4.1–3.4.9; SOC 2 CC8.1 (related CC3.4, CC6.8, CC7.1) | [`crosswalks/soc2-cc8.1-change-management-crosswalk.md`](crosswalks/soc2-cc8.1-change-management-crosswalk.md) |
| Network segmentation remediation plan (diagrams, zone design, rule matrix, test plan) | 3.1.3, 3.1.16, 3.1.17, 3.4.1, 3.4.7, 3.13.1, 3.13.2, 3.13.5, 3.13.6, 3.12.4 | [`plans/Network_Segmentation_Remediation_Plan.md`](plans/Network_Segmentation_Remediation_Plan.md) |
| SOC 2 CC9.2 vendor risk assessment of the compliance platform (tiering, questionnaire, SOC 2 report review, CUEC map) | 3.1.20, 3.11.1, 3.12.4; SOC 2 CC9.2 | [`vendor-risk/soc2-cc9.2-vendor-risk-assessment-vanta.md`](vendor-risk/soc2-cc9.2-vendor-risk-assessment-vanta.md) |
| SOC 2 CC6.2/CC6.3 user access review evidence package (population checks, worksheet, evidence index, Type II test plan) | 3.1.1, 3.1.2, 3.1.5, 3.1.6, 3.1.7, 3.5.3, 3.5.6, 3.9.2; SOC 2 CC6.2, CC6.3 | [`access-reviews/soc2-cc6-user-access-review-evidence-package.md`](access-reviews/soc2-cc6-user-access-review-evidence-package.md) |
| 3.14 System & Information Integrity assessment (objectives, test steps, family SPRS impact, policy parameters, POA&M items) | 3.14.1–3.14.7 | [`assessments/3.14_System_and_Information_Integrity_Assessment.md`](assessments/3.14_System_and_Information_Integrity_Assessment.md) |
| Continuous monitoring plan (19-item monitoring inventory, three layers, deficiency workflow, metrics, log template, Type II test steps) | 3.12.1, 3.12.2, 3.12.3; SOC 2 CC4.1, CC4.2 (related CC7.1, CC7.2) | [`monitoring/continuous-monitoring-plan-soc2-cc4-nist-3.12.3.md`](monitoring/continuous-monitoring-plan-soc2-cc4-nist-3.12.3.md) |

## Network architecture

![Current state](images/network-current.png)

![Target state](images/network-target.png)

## Update — Week of Dec 28, 2026: Continuous monitoring plan (SOC 2 CC4.1/CC4.2 ↔ 800-171 3.12.3)

![Continuous monitoring plan cover](images/mon-cover.png)

Everything else in this repo is a point-in-time snapshot. This module answers the follow-up question every assessor asks: how do you know the controls still work next month? It sets one monitoring schedule that serves both labs, in
[`monitoring/continuous-monitoring-plan-soc2-cc4-nist-3.12.3.md`](monitoring/continuous-monitoring-plan-soc2-cc4-nist-3.12.3.md):

- CC4.1 and CC4.2 points of focus mapped to 800-171 3.12.1, 3.12.2 and 3.12.3 (Rev. 3 03.12.03 noted)
- Three layers: the compliance platform's automated tests, scheduled manual checks, and annual separate evaluations
- A 19-item monitoring inventory with signal source, frequency, pass criteria and evidence for each control
- What the automation can't see (IoT devices, the router, whether anyone read the alert) and how each gap is covered
- A deficiency workflow (Mermaid diagram) with severity time frames that feed the POA&M
- Metrics, a monthly monitoring log template and how a Type II auditor would sample it
- Five POA&M items (POAM-MON-01 to MON-05)

This is a plan, not a monitoring history. Example log rows are illustrative, and thresholds, targets and POA&M dates are proposed values for this lab.

Write-up: [A Green Dashboard Isn't a Monitoring Program: Mapping SOC 2 CC4 to NIST 800-171 3.12.3](https://medium.com/@rbroad47/a-green-dashboard-isnt-a-monitoring-program-mapping-soc-2-cc4-to-nist-800-171-3-12-3-daeee29b9440)

![Three layers of monitoring](images/mon-layers.png)

![Monitoring inventory excerpt](images/mon-inventory.png)

![What the automation does not cover](images/mon-gaps.png)

![Deficiency workflow](images/mon-workflow.png)

![Monitoring log (illustrative rows)](images/mon-log.png)

## Update — Week of Dec 21, 2026: 3.14 System & Information Integrity assessment

![3.14 System & Information Integrity assessment cover](images/si-cover.png)

The 3.14 family asks whether flaws get fixed on time, whether malicious code is stopped, and whether anyone would notice an attack. On a flat home network those answers split by device: the work laptop patches itself, while the router, cameras and smart plugs only update when someone checks. This module assesses all seven requirements in
[`assessments/3.14_System_and_Information_Integrity_Assessment.md`](assessments/3.14_System_and_Information_Integrity_Assessment.md):

- Scope by asset class, with IoT and personal devices in scope until the network is segmented
- Each requirement broken into its 800-171A objectives, with evidence to examine and a test step
- Family-level SPRS impact: 31 points at stake, with the no-partial-credit and no-POA&M rules explained
- Proposed time frames and frequencies to add to POL-03 and POL-02 (patching by severity, CISA KEV, scans, log review)
- An advisory sources register and an evidence checklist
- Two proposed risks and six POA&M items (POAM-SI-01 to SI-06), with 3.14.6 tied to the segmentation plan

Statuses and the SPRS impact are illustrative. Values in [brackets] are placeholders for real results.

Write-up: [My Laptop Patches Itself. My Cameras Don't. Assessing NIST 800-171 3.14 on a Flat Home Network](https://medium.com/@rbroad47/my-laptop-patches-itself-my-cameras-dont-assessing-nist-800-171-3-14-on-a-flat-home-network-a39445741b7e)

![Results summary (illustrative)](images/si-results.png)

![3.14.1 broken into its six objectives](images/si-objectives.png)

![Family SPRS impact (illustrative)](images/si-sprs.png)

![Parameters to add to POL-03 and POL-02](images/si-parameters.png)

## Update — Week of Dec 14, 2026: Network segmentation remediation plan

The SSP's biggest finding is the flat network: the work laptop shares one Wi-Fi subnet with
personal devices and IoT gear. This update adds a plan to fix it, in
[`plans/Network_Segmentation_Remediation_Plan.md`](plans/Network_Segmentation_Remediation_Plan.md):

- Current-state and target-state diagrams (Mermaid, renders on GitHub)
- Four zones (Work, Personal, IoT, Mgmt) with an example VLAN and subnet scheme
- A default-deny inter-zone rule matrix
- CMMC scoping impact: which assets can be defended as out of scope once separated
- Hardware options, a phased rollout under the Configuration Management policy, and a rollback plan
- An eight-test validation plan and five POA&M items (POA&M-NET-01 to NET-05)

This is a plan, not a completed remediation. The current-posture numbers below stay as they are
until the work is done, tested and re-assessed.

## How the pieces connect

```
Risk Register (R-001..R-008)
      │  likelihood × impact → rating (formula)
      ▼
POA&M (POAM-001..008) ── milestones, original + revised dates, evidence of closure
      │
      ▼
Control Matrix (110 reqs) ── status · POA&M ref · governing policy section
      │
      ▼
Policies POL-01/02/03 ── each section cites its 800-171 requirement numbers
      │
      ▼
Executive Summary ── bottom line, posture, roadmap, decisions requested
```

![POA&M](images/poam.png)

![POL-01 requirement mapping](images/pol01-mapping.png)

## Update — December 2026: SOC 2 user access review evidence package

![SOC 2 access review evidence package cover](images/ar-cover.png)

The SOC 2 lab lists access reviews among its automated evidence. Automation pulls the user lists.
It doesn't make the decisions, prove the list was complete, or show that removals happened. This
module builds the evidence around the review so it holds up in a Type II test, in
[`access-reviews/soc2-cc6-user-access-review-evidence-package.md`](access-reviews/soc2-cc6-user-access-review-evidence-package.md):

- CC6.1 / CC6.2 / CC6.3 / CC4.1 mapped to 800-171 3.1, 3.5 and 3.9.2, with a note on Rev. 3 03.01.01
- Six-system inventory, including the compliance platform's own user list
- Population completeness and accuracy checklist (the user list is tested before the review is)
- Ten-step review procedure with a close-the-loop re-pull
- Review worksheet template and seven illustrative example rows
- Nine-item evidence index per quarter
- Segregation-of-duties options for a one-person entity
- Type II test plan (seven tests) and an illustrative gap log

Example rows and gaps are illustrative, not results from a real review. Values in [brackets]
are placeholders to set for your own environment.

Write-up: [The User List Gets Audited First: Building a SOC 2 Access Review Evidence Package](https://medium.com/@rbroad47/the-user-list-gets-audited-first-building-a-soc-2-access-review-evidence-package-334c7bd37ec5)

![Criteria mapping](images/ar-criteria-map.png)

![Population checklist](images/ar-population-checklist.png)

![Review worksheet example rows (illustrative)](images/ar-worksheet.png)

![Type II test plan](images/ar-test-plan.png)

## Update — December 2026: SOC 2 CC9.2 vendor risk assessment

![SOC 2 CC9.2 vendor risk assessment cover](images/cc9.2-cover.png)

The SOC 2 lab runs on a compliance automation platform (Vanta trial). To collect evidence, that
platform connects to identity, cloud and device systems, which makes it one of the most connected
vendors in the environment. This module runs it through a vendor risk assessment, in
[`vendor-risk/soc2-cc9.2-vendor-risk-assessment-vanta.md`](vendor-risk/soc2-cc9.2-vendor-risk-assessment-vanta.md):

- CC9.2 points of focus mapped to each section of the assessment
- Vendor tiering criteria and a vendor inventory template
- Inherent risk rating (data sensitivity, system access, concentration, criticality)
- A 21-question Tier 1 due diligence questionnaire
- A 10-point SOC 2 report review checklist (type, period, exceptions, carve-outs, bridge letter)
- CUEC mapping: what the customer still owns after reading the vendor's report
- Residual risk decision, annual monitoring and an offboarding checklist
- A CMMC / 800-171 cross-reference (3.1.20, 3.11.1, Rev. 3 03.17) and a suggested risk register entry

Vendor facts in the profile and questionnaire come from Vanta's public documents (security page,
Information Security Addendum, subprocessor list, help center), cited with an access date. Items that
need the SOC 2 report, the contract or the trial itself stay in [brackets], and risk scores are
illustrative. This is a review of what the vendor publishes, not a test of its controls.

Write-up: [Who Audits the Compliance Tool? A SOC 2 Vendor Risk Assessment of My Own Stack](https://medium.com/@rbroad47/who-audits-the-compliance-tool-a-soc-2-vendor-risk-assessment-of-my-own-stack-85f77f42fbcc)

![CC9.2 points of focus mapped to the assessment](images/cc9.2-points-of-focus.png)

![Vendor profile from Vanta's public documents](images/cc9.2-vendor-facts.png)

![Inherent risk rating (illustrative)](images/cc9.2-inherent-risk.png)

![SOC 2 report review checklist](images/cc9.2-report-review.png)

![CUEC mapping](images/cc9.2-cuec-map.png)

## Update — December 2026: SOC 2 CC8.1 change management crosswalk

![SOC 2 CC8.1 and NIST 800-171 3.4 cover](images/cc8.1-cover.png)

This module ties my SOC 2 Type II readiness lab (Vanta trial, Security criterion) back to this 800-171 package. It breaks the CC8.1 Change Management criterion into its 13 points of focus and maps each one to the 800-171 3.4 Configuration Management requirements.

What's in it:
- Side-by-side view of how SOC 2 and 800-171 test change (period-of-time sampling vs. point-in-time configuration)
- Crosswalk table: CC8.1 point of focus → 800-171 requirement → evidence an auditor asks for
- Evidence checklist that serves both frameworks from one folder
- Type II–style test plan with sample attributes (approval before deploy, segregation of duties, emergency changes)
- Illustrative gap log and a change-log template

Key point: CC8.1 covers the change *process*. Requirements 3.4.6–3.4.9 (least functionality, ports/services, software allowlisting, user-installed software) have no direct CC8.1 match, so a SOC 2 report alone won't satisfy a CMMC assessor on them.

Status values in the crosswalk are illustrative. See the disclaimer in the file.

Write-up: [Approved Before or After? Mapping SOC 2 Change Management to NIST 800-171](https://medium.com/@rbroad47/approved-before-or-after-mapping-soc-2-change-management-to-nist-800-171-e8a69037c6cc)

![Two frameworks, two questions about change](images/cc8.1-frameworks.png)

![CC8.1 to 3.4 crosswalk excerpt](images/cc8.1-crosswalk.png)

![Type II-style test plan](images/cc8.1-testplan.png)

![Illustrative gap log](images/cc8.1-gap-log.png)

## Current posture (as of 2026-11-25)

| Status | Requirements |
|---|---|
| Met | 32 |
| Partially Met | 14 |
| Not Met | 16 |
| Not Applicable | 2 |
| Not Assessed | 46 |

No SPRS-style score is reported yet. With 46 requirements unassessed, any score would overstate readiness.

## A note on version 2.0

The original Week 1 SSP and Week 2 assessment workbook were lost. Both were rebuilt as version 2.0 from the published risk register (R-001 to R-004) and the program documents. The per-control Week 2 results and risks R-005 to R-008 are an illustrative reconstruction consistent with those findings, and each file says so.

## Using these as templates

1. Replace the boundary description with your own environment.
2. Fill in the yellow input cells in the workbook (statuses, likelihood/impact, dates). The summary tab and ratings recalculate on their own.
3. Change policy parameters (lockout thresholds, patch timeframes, review cycles) to suit your risk tolerance.
4. Keep the traceability: every POA&M item points to a requirement and a policy section.

## Disclaimer

Mock environment for education and portfolio use. It contains no real CUI, IP addresses, serial numbers or credentials. It is not legal advice, and it isn't an official CMMC assessment.
