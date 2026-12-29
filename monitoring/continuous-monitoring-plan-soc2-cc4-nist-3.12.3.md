# Continuous Monitoring Plan: SOC 2 CC4.1 / CC4.2 and NIST SP 800-171 3.12.3

**Environment:** SOC 2 Type II readiness lab (mock consulting entity, Security criterion, compliance automation platform trial) and the Home GRC Lab 800-171 package in this repo  
**Frameworks:** AICPA 2017 Trust Services Criteria (revised points of focus, 2022) CC4.1, CC4.2, related CC7.1 / CC7.2 · NIST SP 800-171 Rev. 2 requirements 3.12.1, 3.12.2, 3.12.3 · CMMC Level 2 practice CA.L2-3.12.3 · Rev. 3 cross-reference 03.12.03  
**Plan owner:** Russell "Dusty" Broad, CISA, Security+  
**Plan date:** 2026-12-28  
**Version:** 1.0

> **Read this first.** This is a plan and a set of templates, not a record of monitoring that has already run. Frequencies and thresholds are proposals sized for a one-person environment. Example log rows and metrics are **illustrative**. Thresholds, time frames, targets and POA&M dates are proposed values I set for this lab. Platform test names are descriptive labels, not the platform's exact names. The log template in Section 8 keeps blank fields to fill in. No real CUI, IP addresses, serial numbers or credentials are in this file.

![Continuous monitoring plan cover](../images/mon-cover.png)

---

## 1. Why this module

Both labs produce point-in-time artifacts: an SSP, a control assessment, policies, an access review package. An assessor's next question is always the same: **how do you know the controls still work next month?**

- In SOC 2, that question is CC4.1 (ongoing and separate evaluations) and CC4.2 (deficiencies get evaluated, communicated and fixed). A Type II report covers a period, so the auditor wants evidence that monitoring ran across the whole period, not once.
- In NIST SP 800-171, it is 3.12.3: monitor security controls on an ongoing basis to ensure their continued effectiveness. Under CMMC Level 2 that is practice CA.L2-3.12.3.

The compliance platform in the SOC 2 lab runs automated tests against connected systems (MFA, encryption, access reviews). That covers part of the answer. This plan covers the rest: what the automation sees, what it doesn't, who looks at the results, how often, and what happens when something fails.

| Existing artifact in this repo | How this plan uses it |
|---|---|
| Control assessment + risk register (R-001 to R-008) | Monitoring results feed new or changed risks |
| POA&M (POAM-001 to 008, plus NET, SI items) | Deficiencies from monitoring become POA&M items; POA&M status is itself monitored monthly |
| SOC 2 CC6 access review evidence package | The quarterly access review is one monitoring activity in the inventory below |
| SOC 2 CC9.2 vendor risk assessment | The annual vendor review is one monitoring activity |
| 3.14 System & Information Integrity assessment | Patch, malware and advisory checks are monitoring activities with the time frames proposed there |
| Network segmentation remediation plan | Explains why IoT devices are a manual-monitoring gap until segmentation is done |

## 2. Criteria mapping

| Framework item | What it asks | Where this plan answers it |
|---|---|---|
| SOC 2 CC4.1 | Select, develop and perform ongoing and/or separate evaluations to confirm controls are present and functioning | Sections 3, 4, 5 |
| CC4.1 point of focus: mix of ongoing and separate evaluations | Use both automated/continuous checks and periodic independent ones | Section 3 (three layers) |
| CC4.1 point of focus: considers rate of change | Monitor more often where systems or risks change fast | Section 5 (frequency rationale) |
| CC4.1 point of focus: establishes baseline understanding | Know what "working" looks like before monitoring it | Section 4 (pass criteria column) |
| CC4.1 point of focus: uses knowledgeable personnel | People doing evaluations understand what they evaluate | Section 9 (roles) |
| CC4.1 point of focus: objectively evaluates | Separate evaluations give an objective view | Section 3, Layer 3; Section 9 |
| CC4.1 point of focus: adjusts scope and frequency | Change scope and frequency based on risk | Section 5; Section 10 (plan review) |
| SOC 2 CC4.2 | Evaluate and communicate deficiencies in a timely manner to those responsible for corrective action | Section 6 |
| CC4.2 points of focus: assesses results, communicates deficiencies, monitors corrective action | Triage, notify, track to closure | Section 6 workflow and severity table |
| SOC 2 CC7.1 / CC7.2 (related) | Detect configuration changes, vulnerabilities and anomalies | Inventory rows for patching, new devices, logs |
| NIST 800-171 3.12.1 | Periodically assess security controls | Section 3, Layer 3 (annual self-assessment) |
| NIST 800-171 3.12.2 | Develop and implement plans of action to correct deficiencies | Section 6 (deficiency → POA&M) |
| NIST 800-171 3.12.3 | Monitor security controls on an ongoing basis | Whole plan |
| NIST 800-171 Rev. 3, 03.12.03 | Continuous monitoring strategy (ongoing monitoring of metrics, assessments, risk) | Sections 4, 7, 8 |

**SPRS note.** Under the DoD Assessment Methodology, 3.12.1 and 3.12.3 are each worth 5 points and 3.12.2 is worth 3. Under the CMMC POA&M rules in 32 CFR 170.21, requirements worth more than 1 point generally can't be left on a POA&M for a Conditional Level 2 status, so all three need to be Met at assessment time. That is why the POA&M items in Section 11 are for this lab's tracking, not something to carry into a real assessment. Verify against the current text of 32 CFR 170.21 before relying on this.

## 3. Three layers of monitoring

| Layer | What it is | How often | Who | Evidence it leaves |
|---|---|---|---|---|
| 1. Automated | The compliance platform's tests against connected systems (identity provider, endpoint agent, cloud accounts) | Continuous, with alerts | Platform, reviewed by the control owner | Test history, alert notifications, failing-test screenshots |
| 2. Manual ongoing | Scheduled checks of things the platform can't reach: router, IoT devices, Wi-Fi client list, physical items, POA&M status | Weekly / monthly / quarterly (Section 4) | Control owner | Monthly monitoring log (Section 8), dated screenshots |
| 3. Separate evaluations | Point-in-time assessments with an objective view: annual 800-171 self-assessment, SOC 2 readiness review, vendor review | Annual, or after a major change | Control owner acting as assessor, or an outside reviewer (not used yet) | Assessment workbook, signed summary memo |

The point of three layers: automation is fast but only sees what is connected to it. A green dashboard does not mean the IoT cameras are patched.

![Three layers of monitoring](../images/mon-layers.png)

## 4. Monitoring inventory

Pass criteria are the baseline. A result that misses the pass criteria is a deficiency and goes through Section 6.

| ID | Control monitored | Signal source | Method | Frequency | Pass criteria (baseline) | Evidence | SOC 2 | 800-171 |
|---|---|---|---|---|---|---|---|---|
| MON-01 | MFA enforced for all accounts | Platform test on identity provider (e.g. "MFA enabled for all users") | Automated | Continuous; reviewed weekly | 100% of active accounts MFA-enabled | Test history export | CC6.1 | 3.5.3 |
| MON-02 | Full-disk encryption on endpoints | Platform endpoint agent test (e.g. "Disk encryption enabled") | Automated | Continuous; reviewed weekly | All in-scope endpoints encrypted | Test history export | CC6.1, CC6.7 | 3.13.16, 3.8.6 |
| MON-03 | Screen lock / session timeout | Platform endpoint agent test (e.g. "Screen lock configured") | Automated | Continuous; reviewed weekly | Lock at or under 15 minutes | Test history export | CC6.1 | 3.1.10, 3.1.11 |
| MON-04 | OS patch level on work laptop | Platform test or OS update history | Automated + manual check | Weekly | No critical updates older than 14 days | Update history screenshot | CC7.1 | 3.14.1 |
| MON-05 | Anti-malware running and current | Platform endpoint test / Defender status | Automated | Continuous; reviewed weekly | Real-time protection on, signatures under 3 days old | Status screenshot | CC6.8 | 3.14.2, 3.14.4, 3.14.5 |
| MON-06 | Router / Wi-Fi firmware current | Router admin page | Manual | Monthly | Latest vendor firmware, or a documented reason | Dated screenshot | CC7.1 | 3.14.1 |
| MON-07 | IoT device firmware current (cameras, plugs) | Vendor apps | Manual | Monthly | Latest firmware on each device in the inventory | Dated screenshots, inventory update | CC7.1 | 3.14.1, 3.4.1 |
| MON-08 | No unknown devices on the network | Router DHCP / client list compared to asset inventory | Manual | Weekly | Every client matches the inventory | Client list export, inventory diff | CC6.6, CC7.2 | 3.4.1, 3.1.1, 3.14.7 |
| MON-09 | User access review completed | Access review package | Manual | Quarterly | Review signed, removals re-verified | Evidence index from the CC6 package | CC6.2, CC6.3 | 3.1.1, 3.1.7 |
| MON-10 | Joiner/mover/leaver changes processed | Platform access test / account list | Automated + manual | Monthly | No accounts for people no longer engaged | Account list export | CC6.2 | 3.1.1, 3.9.2 |
| MON-11 | Changes logged and approved | Change log (CC8.1 crosswalk template) | Manual | Monthly | Every change in the period has an approval dated on or before deploy | Change log, sample of tickets | CC8.1 | 3.4.3, 3.4.4 |
| MON-12 | Security log review | Endpoint and identity provider logs | Manual | Weekly | Review done; anomalies ticketed | Review note in monitoring log | CC7.2 | 3.3.1, 3.3.5, 3.14.7 |
| MON-13 | Backups run and restore works | Backup tool | Manual | Monthly backup check; quarterly test restore | Last backup under 7 days old; restore succeeded | Backup report, restore test note | A1.2 (if Availability is added) / CC7.5 | 3.8.9 |
| MON-14 | Policies reviewed and acknowledged | Platform policy module / policy files | Automated + manual | Annual | Each policy reviewed within 12 months | Policy version history, acknowledgements | CC1.4, CC2.2, CC5.3 | 3.1–3.14 policy sections |
| MON-15 | Security awareness training completed | Platform training record | Automated | Annual | Training completed within 12 months | Completion record | CC1.4, CC2.2 | 3.2.1, 3.2.2 |
| MON-16 | Vendor review completed | CC9.2 vendor assessment | Manual | Annual | Tier 1 vendors reviewed; current SOC 2 report on file | Vendor review checklist | CC9.2 | 3.1.20 |
| MON-17 | POA&M items on schedule | POA&M workbook | Manual | Monthly | No milestone past due without a revised date and reason | POA&M snapshot | CC4.2 | 3.12.2 |
| MON-18 | Risk register current | Risk register workbook | Manual | Quarterly | Ratings reviewed; new risks from monitoring added | Risk register snapshot | CC3.2, CC3.4 | 3.11.1 |
| MON-19 | Annual self-assessment | 800-171 assessment workbook | Separate evaluation | Annual or after major change | All 110 requirements assessed | Workbook, summary memo | CC4.1 | 3.12.1 |

Test names in quotes are descriptive labels. Match them to the platform's exact test names, and drop any row the platform doesn't support.

## 5. How the frequencies were chosen

Frequency follows risk and rate of change, per the CC4.1 point of focus:

- **Continuous / weekly:** things that can drift without anyone touching them (MFA, encryption, malware status, new devices on the network). The automation alerts in real time; the weekly review confirms someone actually read the alerts.
- **Monthly:** things that change on a vendor's schedule (router and IoT firmware) and process controls with a monthly volume (changes, joiners/leavers, POA&M).
- **Quarterly:** reviews that need judgment (access review, risk register).
- **Annual:** separate evaluations and slow-moving items (policies, training, vendors, full self-assessment).

Triggers that move a check earlier than its schedule: a new device or service added to scope, a CISA KEV entry that affects an in-scope device, a security incident, a failed automated test that repeats, or completion of the network segmentation work (scope changes, so the inventory changes).

## 6. Deficiency handling (CC4.2 and 3.12.2)

~~~mermaid
flowchart LR
    A[Automated alert or<br/>manual check fails] --> B[Triage:<br/>assign severity]
    B --> C{Fixable within<br/>severity time frame?}
    C -- Yes --> D[Fix and re-test]
    C -- No --> E[Open POA&M item<br/>and risk entry]
    E --> F[Track monthly<br/>MON-17]
    F --> D
    D --> G[Record evidence<br/>of closure in log]
    G --> H[Report in monthly<br/>summary]
~~~

| Severity | Example | Time to fix (proposed) | Communicate to | Goes on POA&M? |
|---|---|---|---|---|
| Critical | MFA disabled on an admin account; malware detected; unknown device on the network that can't be identified | 24 hours | Owner immediately; incident response per POL-02 if warranted | Only if not fixed in time |
| High | Encryption off on an endpoint; critical patch overdue; access review late | 7 days | Owner within 1 business day | If not fixed in time |
| Medium | IoT firmware one release behind; change logged without prior approval | 30 days | Monthly summary | If not fixed in time |
| Low | Evidence filed late; log review note missing for one week | 90 days | Monthly summary | No; tracked in the log |

Every deficiency gets a line in the monitoring log, even if it was fixed the same day. A Type II auditor will ask for the list of exceptions and how each was closed. An empty list over twelve months looks less credible than a short list with closures.

![Deficiency workflow and severity time frames](../images/mon-workflow.png)

## 7. What the automation does not cover

These are the honest gaps for this lab. Each is covered by a manual row in Section 4 or a POA&M item.

| Gap | Why the platform can't see it | Covered by |
|---|---|---|
| IoT cameras and smart plugs | No agent, no integration | MON-07, MON-08 |
| ISP router / Wi-Fi access point | No integration | MON-06, MON-08 |
| Whether alerts were read and acted on | A test result is not a response | Weekly review sign-off in the monitoring log |
| Whether the population is complete | The platform only tests what is connected to it | MON-08 inventory diff; population checks from the CC6 package |
| Physical protection, media handling | Not system settings | Annual self-assessment (MON-19) |
| Judgment controls (risk ratings, access decisions) | Need a person | MON-09, MON-18 |

## 8. Metrics and reporting

**Metrics (illustrative targets; set your own):**

| Metric | Target | Source |
|---|---|---|
| Automated tests passing | ≥ 95% at month end | Platform dashboard |
| Manual checks completed on schedule | 100% | Monitoring log |
| Deficiencies closed within severity time frame | ≥ 90% | Monitoring log |
| POA&M milestones past due | 0 without a revised date | POA&M workbook |
| Days since last full self-assessment | ≤ 365 | Assessment workbook |

**Reporting cadence:**

- **Weekly:** review of automated results and the weekly manual checks, one line in the log.
- **Monthly:** monitoring summary (one page): metrics, new deficiencies, closures, POA&M status.
- **Quarterly:** risk register review, access review, and a short note on whether any frequency or scope should change.
- **Annually:** self-assessment, plan review, updated SPRS calculation.

### Monthly monitoring log template

| Date | MON ID | Result | Deficiency? | Severity | Action / ticket | Closed on | Evidence file | Reviewed by |
|---|---|---|---|---|---|---|---|---|
| [YYYY-MM-DD] | [MON-xx] | [Pass / Fail / Not run] | [Y/N] | [ ] | [ ] | [ ] | [path] | [initials] |

### Example rows (illustrative, not real results)

| Date | MON ID | Result | Deficiency? | Severity | Action / ticket | Closed on | Evidence file | Reviewed by |
|---|---|---|---|---|---|---|---|---|
| Week 1 | MON-01 | Pass | N | — | — | — | evidence/mon-01/wk1.png | RB |
| Week 1 | MON-08 | Fail: one client not in inventory | Y | Critical | Identified as a guest phone; removed; Wi-Fi password rotated | Same day | evidence/mon-08/wk1.csv | RB |
| Month 1 | MON-07 | Fail: one camera two firmware releases behind | Y | Medium | Updated through vendor app | Within 30 days | evidence/mon-07/m1.png | RB |
| Month 1 | MON-11 | Fail: one change approved after deploy | Y | Medium | Logged as exception; reminder added to change checklist | Same month | evidence/mon-11/m1.xlsx | RB |
| Month 1 | MON-17 | Pass: all milestones on time or re-baselined | N | — | — | — | evidence/mon-17/m1.xlsx | RB |

## 9. Roles in a one-person environment

The lab has one person, so the same person runs the controls and monitors them. That is a segregation-of-duties weakness, and CC4.1's "objectively evaluates" point of focus notices it. Options, from cheapest to strongest:

1. Write down that the owner and monitor are the same person and accept the risk in the risk register.
2. Rely on automated tests where possible, since the platform's result is not self-reported.
3. Have a peer review the monthly summary and a sample of evidence each quarter (not used yet).
4. Have an outside reviewer do the annual separate evaluation (not used yet).

## 10. How an auditor would test this

**SOC 2 Type II (CC4.1 / CC4.2):**

1. Inspect this plan and confirm it was approved before the start of the period.
2. Select a sample of months (for example, 2–3 months in a 6- or 12-month period) and inspect the monitoring log and monthly summary for each.
3. For each sampled month, confirm that the scheduled checks were done on time.
4. Select a sample of deficiencies and trace each from detection to communication to closure, within the stated time frame.
5. Inspect evidence that the annual separate evaluation took place.
6. Inquire about failed automated tests in the period and confirm each was triaged.

**CMMC / 800-171 (CA.L2-3.12.3):** the assessor examines this plan and the monitoring records, interviews the owner, and checks that monitoring covers all in-scope assets, including the ones the automation can't reach.

**Plan review:** this plan is reviewed annually, after a scope change (such as completing network segmentation), or after any Critical deficiency.

## 11. Proposed POA&M items

| ID | Weakness | Requirement | Milestone | Target date | Status |
|---|---|---|---|---|---|
| POAM-MON-01 | No documented continuous monitoring plan | 3.12.3, CC4.1 | Approve this plan | 2027-01-15 | Open |
| POAM-MON-02 | Platform test names and coverage not yet confirmed | 3.12.3 | Map MON-01 to MON-05 to actual platform tests | 2027-01-31 | Open |
| POAM-MON-03 | IoT and router not covered by automation | 3.12.3, 3.14.1 | Run MON-06 to MON-08 for three consecutive months | 2027-03-31 | Open |
| POAM-MON-04 | Monitor and control owner are the same person | CC4.1 | Choose an option from Section 9 and record it | 2027-01-31 | Open |
| POAM-MON-05 | No monitoring history yet | 3.12.3, CC4.1 | Complete three months of logs and summaries | 2027-03-31 | Open |

---

*Disclaimer: Mock environment for education and portfolio use. Not legal advice and not an official SOC 2 examination or CMMC assessment.*
