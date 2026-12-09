# SOC 2 CC8.1 Change Management ↔ NIST SP 800-171 3.4 Configuration Management

**Lab:** SOC 2 Type II readiness home lab (Vanta trial, mock consulting entity), cross-referenced to the NIST 800-171 / CMMC Level 2 home lab
**Version:** 1.0, December 2026
**Status:** Template with illustrative results. Rows marked [ ] or *illustrative* are not findings from a real audit.

---

## 1. Purpose and scope

This document extends the SOC 2 Trust Services Criteria (TSC) to NIST 800-171 crosswalk built in the Vanta lab. The original crosswalk mapped Change Management to 800-171 family 3.4 at a high level. This module breaks that row down to the CC8.1 points of focus and the nine 3.4 requirements, and lists the evidence each framework expects.

- **SOC 2 criterion in scope:** CC8.1 (Security / Common Criteria), with related criteria CC3.4, CC6.8 and CC7.1
- **800-171 family in scope:** 3.4 Configuration Management (Rev. 2), CMMC Level 2 practices CM.L2-3.4.1 to CM.L2-3.4.9
- **Environment:** home network treated as a mock in-scope system. Single flat Wi-Fi network, one work laptop, personal devices and IoT devices (cameras, smart plugs). See the SSP in `/ssp`.
- **Related policy:** POL-03 Configuration Management Policy (`/policies/POL-03_Configuration_Management_Policy.docx`)

CC8.1 text (AICPA TSC): *The entity authorizes, designs, develops or acquires, configures, documents, tests, approves, and implements changes to infrastructure, data, software, and procedures to meet its objectives.*

---

## 2. Why the two frameworks look at change differently

| | SOC 2 CC8.1 | NIST 800-171 3.4 |
|---|---|---|
| Main question | Did changes go through an authorized, tested, approved process **across the whole audit period**? | Is the system **configured securely** against a baseline, and are changes controlled? |
| Typical test | Pull the population of changes for the period, sample, inspect each ticket | Examine baseline, settings, change records; interview; test configurations |
| Evidence time frame | Type II: operating effectiveness over 3–12 months | Point-in-time assessment (Met / Not Met), with POA&M for gaps |
| Weak spot it catches | Approvals after the fact, missing test evidence, no segregation of duties | Drift from baseline, unnecessary services, unauthorized software |

Takeaway: an organization can pass one and fail the other. A tidy ticketing process (good for CC8.1) does not prove hardened baselines (3.4.1, 3.4.2, 3.4.6). A hardened baseline does not prove every change was approved before deploy.

---

## 3. Crosswalk: CC8.1 points of focus → 800-171 3.4

Status column: fill in with your own result (Met / Partially Met / Not Met / N/A). Values shown are *illustrative*.

| # | CC8.1 point of focus | 800-171 Rev. 2 requirement(s) | Evidence an auditor / assessor asks for | Home-lab status (*illustrative*) |
|---|---|---|---|---|
| 1 | Manages changes throughout the system life cycle | 3.4.3 Track, review, approve or disapprove, and log changes | Change management policy/procedure; change log for the period | [Partially Met] |
| 2 | Authorizes changes | 3.4.3; 3.4.5 Access restrictions for change | Ticket shows requester and authorizer; list of who can approve | [Not Met: no formal authorizer] |
| 3 | Designs and develops changes | 3.4.4 Security impact analysis | Change ticket with description, risk rating, rollback plan | [Not Met] |
| 4 | Documents changes | 3.4.3 | Change records with date, system, description, outcome | [Partially Met] |
| 5 | Tracks system changes | 3.4.3; 3.3.1 System audit logs (related) | Change log reconciled to system or admin logs | [ ] |
| 6 | Configures software | 3.4.2 Security configuration settings | Hardening standard (e.g., CIS Benchmark); config screenshots or exports | [ ] |
| 7 | Tests system changes | 3.4.4 | Test evidence (screenshots, test notes) attached to ticket | [Not Met] |
| 8 | Approves system changes | 3.4.3 | Approval timestamp **before** implementation timestamp | [Not Met] |
| 9 | Deploys system changes | 3.4.5 | Record of who deployed; deployer access limited to approved roles | [ ] |
| 10 | Identifies and evaluates system changes | 3.4.4; 3.11.1 Risk assessment (related) | Impact analysis; risk register updates for significant changes | [Partially Met] |
| 11 | Identifies changes required to remediate incidents | 3.4.3; 3.6.1 Incident handling (related) | Incident tickets linked to change records | [ ] |
| 12 | Creates baseline configuration of IT technology | 3.4.1 Baseline configurations and inventories | Hardware/software inventory; documented baseline per device type | [Partially Met: inventory in SSP, no baseline] |
| 13 | Provides for changes necessary in emergency situations | 3.4.3 | Emergency change procedure; retroactive approval within a set window | [Not Met] |
| — | (No CC8.1 point of focus. Related: CC6.8 unauthorized software, CC7.1 config monitoring) | 3.4.6 Least functionality | Documented essential functions; disabled services list | [ ] |
| — | (Related: CC6.6, CC6.8) | 3.4.7 Nonessential programs, functions, ports, protocols, services | Port/service scan or router config export showing what is open | [ ] |
| — | (Related: CC6.8) | 3.4.8 Deny-by-exception or permit-by-exception software policy | Application allowlist or blocklist settings | [ ] |
| — | (Related: CC6.8) | 3.4.9 Control and monitor user-installed software | Policy on user installs; installed-software report | [ ] |

Note on coverage: CC8.1 is process-heavy. Requirements 3.4.6 to 3.4.9 are technical hardening controls with no direct CC8.1 match. A SOC 2 report alone will not give a CMMC assessor evidence for them.

---

## 4. Evidence checklist

Use this to build an evidence folder. One folder works for both frameworks if files are named by requirement.

**Process and governance**
- [ ] Change management procedure (can be a section of POL-03), approved and dated
- [ ] Defined change types: standard, normal, emergency
- [ ] Named change approver(s) and a separate implementer, or a documented compensating control
- [ ] Emergency change procedure with a retroactive approval window (e.g., within [2] business days)

**Records for the period**
- [ ] Complete change log for the review period (system-generated if possible)
- [ ] For each sampled change: request, impact analysis, test evidence, approval, deploy record, closure
- [ ] Reconciliation: changes seen in system/admin logs vs. changes in the log (catches unlogged changes)

**Configuration**
- [ ] Asset and software inventory (3.4.1)
- [ ] Baseline configuration per device type: laptop, router/access point, IoT (3.4.1, 3.4.2)
- [ ] Evidence that nonessential services/ports are disabled (3.4.6, 3.4.7)
- [ ] Software allowlist/blocklist or user-install restriction settings (3.4.8, 3.4.9)

**Monitoring**
- [ ] Config drift checks or periodic baseline review, with dates (CC7.1, 3.4.1)
- [ ] Any automated tests from your compliance platform that cover change management

---

## 5. Type II–style test plan (how an auditor would sample)

1. **Get the population.** Export every change in the review period from the system of record. Confirm completeness by comparing to an independent source (admin logs, router firmware history, OS update history).
2. **Pick a sample.** Size depends on frequency. For a low-volume environment (under ~50 changes a year), auditors often test a small fixed number such as 2–5, or all of them. Include at least one emergency change if any exist.
3. **Test each change for these attributes:**
   - A. Request documented with description and affected system
   - B. Impact/risk analysis recorded (3.4.4)
   - C. Testing evidence attached
   - D. Approved by an authorized person
   - E. Approval dated **before** deployment (emergency: approved within the window)
   - F. Approver is not the implementer, or compensating control applies
   - G. Baseline/inventory updated if the change affected it (3.4.1)
4. **Record exceptions.** Any failed attribute is an exception. Note count, cause and whether it is isolated or systemic.

Sample results table (*template*, fill in):

| Change ID | Date | Description | Type | A | B | C | D | E | F | G | Exception? |
|---|---|---|---|---|---|---|---|---|---|---|---|
| [CHG-001] | [date] | [e.g., router firmware update] | [Normal] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| [CHG-002] | [date] | [e.g., new IoT device added] | [Normal] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| [CHG-003] | [date] | [e.g., OS patch on work laptop] | [Standard] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

---

## 6. Gap log (*illustrative*)

These are example gaps typical of a one-person, flat-network environment. Replace with your own. The last column shows where each item would be tracked once you adopt it; none of these have been added to the lab's POA&M yet.

| ID | Gap | Framework impact | Proposed fix | Candidate for |
|---|---|---|---|---|
| CM-G1 | No change log; changes (firmware, new devices) made ad hoc | CC8.1 points 1, 4, 5; 3.4.3 | Start a simple change log (template below); log every change going forward | POA&M |
| CM-G2 | Same person requests, approves and implements every change | CC8.1 points 2, 8; 3.4.5 | Compensating control: documented self-review with 24-hour cooling-off for non-emergency changes, plus monthly log review | POA&M, risk register |
| CM-G3 | No documented baseline for laptop, router or IoT devices | CC8.1 point 12; 3.4.1, 3.4.2 | Write a one-page baseline per device type; use a CIS Benchmark for the laptop | POA&M |
| CM-G4 | IoT devices added to the same flat network with default settings | 3.4.2, 3.4.6, 3.4.7; ties to SSP boundary finding | Baseline checklist for new devices; segment IoT (see network target-state diagram) | POA&M |
| CM-G5 | No emergency change procedure | CC8.1 point 13; 3.4.3 | Add emergency path to POL-03 with retroactive approval window | POL-03 revision |

---

## 7. Change log template

| Change ID | Date requested | Requested by | System / asset | Description | Type (Standard / Normal / Emergency) | Impact analysis (3.4.4) | Test evidence | Approved by | Approval date | Implemented by | Implementation date | Baseline updated? | Closed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CHG-001 | | | | | | | | | | | | | |

---

## 8. References

- AICPA, *2017 Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy* (with Revised Points of Focus, 2022), CC8.1
- NIST SP 800-171 Rev. 2, *Protecting Controlled Unclassified Information in Nonfederal Systems and Organizations*, family 3.4
- NIST SP 800-171A, *Assessing Security Requirements for CUI*, 3.4 assessment objectives
- DoD CMMC Assessment Guide, Level 2, CM domain

*Disclaimer: mock environment, no real CUI or customer data. Not an official SOC 2 examination or CMMC assessment. Mappings are the author's interpretation for portfolio purposes.*
