# SOC 2 CC6.2 / CC6.3 User Access Review Evidence Package

**Lab:** SOC 2 Type II readiness home lab (Vanta trial, mock consulting entity), cross-referenced to the NIST 800-171 / CMMC Level 2 home lab
**Version:** 1.0, December 2026
**Prepared by:** Russell "Dusty" Broad, CISA, Security+
**Review period covered:** [YYYY-Qn]
**Status:** Template with illustrative examples. Rows marked *illustrative* show what a completed review looks like. They are not results from a real review. Anything in [brackets] needs data from the Vanta trial or the connected systems.

> **Read this first:** This package shows how to build access review evidence so it holds up in a
> SOC 2 Type II period-of-time test and also supports the 800-171 access control requirements. It
> does not report a completed review. No real usernames, email addresses or account IDs appear here.
> If you publish your own, replace identifiers with pseudonyms.

Related files: [`vendor-risk/soc2-cc9.2-vendor-risk-assessment-vanta.md`](../vendor-risk/soc2-cc9.2-vendor-risk-assessment-vanta.md) (the compliance platform's own access) · [`policies/POL-01_Access_Control_Policy.docx`](../policies/POL-01_Access_Control_Policy.docx) (review cadence and inactivity parameters)

---

## 1. Purpose and scope

Auditors test user access reviews in nearly every SOC 2 Type II. The usual cause of an exception
is the evidence, not the access: a user list nobody can prove was complete, a sign-off with no date,
or a removal that was approved and never carried out. This package sets up the review so each of
those questions has an answer on file.

- **SOC 2 criteria in scope:** CC6.2 and CC6.3 (Security / Common Criteria). Related: CC6.1 logical access, CC4.1 monitoring.
- **800-171 cross-reference:** 3.1.1, 3.1.2, 3.1.5, 3.1.6, 3.1.7, 3.5.3, 3.5.6, 3.9.2 (Rev. 2); 03.01.01 (Rev. 3).
- **Systems in scope:** the six systems in Section 4.
- **Out of scope:** physical access (800-171 3.10) and customer-facing application accounts (the mock entity has none).

---

## 2. Criteria mapping

| SOC 2 | What it expects (paraphrased) | 800-171 Rev. 2 | What the review proves |
|---|---|---|---|
| CC6.1 | Logical access security over protected information assets | 3.1.1, 3.5.1 | Every account maps to a known, authorized person or a documented service |
| CC6.1 | Authentication strength | 3.5.3 | MFA status is recorded for every account, privileged accounts first |
| CC6.2 | Register and authorize users before access; remove credentials when access is no longer authorized | 3.1.1, 3.5.6, 3.9.2 | New accounts were approved; leavers and inactive accounts are disabled |
| CC6.3 | Authorize, modify and remove access by role, considering least privilege and segregation of duties | 3.1.2, 3.1.5, 3.1.6, 3.1.7 | Roles match job need; admin rights are few and kept separate from daily-use accounts |
| CC4.1 | Ongoing and separate evaluations of controls | 3.12.1, 3.12.3 | The review itself is a recurring, documented evaluation |

**Rev. 2 vs. Rev. 3:** Rev. 2 does not list a periodic account review as its own requirement. An
assessor reads review records as evidence that 3.1.1, 3.1.5 and 3.9.2 are actually working. Rev. 3
requirement 03.01.01 makes account review at an organization-defined frequency explicit. CMMC Level 2
assesses against Rev. 2 today, so this package maps to Rev. 2 and notes Rev. 3 for later.

Check the current AICPA Trust Services Criteria text before relying on the paraphrases above.

---

## 3. Activities, frequency and owners

| Activity | Frequency | Performed by | Approved by | Evidence |
|---|---|---|---|---|
| User access review, all in-scope systems | Quarterly, within [15] days of quarter end | System owner | Security lead | Signed worksheet + population exports |
| Privileged access review | Quarterly, same cycle | System owner | [Independent reviewer, see §9] | Admin list vs. approved admin list |
| Service and API account review | Quarterly, same cycle | Technical owner | Security lead | Integration list with owner and scopes |
| New access approval | Before access is granted | Requester's manager | — | Access request ticket |
| Termination removal | Within [1 business day] of separation | System owner | — | Offboarding ticket + disable timestamp |

The mock entity has one person, who fills every role above. Section 9 covers what that means for
segregation of duties.

---

## 4. Systems in scope

| ID | System | Why it's in scope | Source of the user list | Privileged roles | Connected to Vanta |
|---|---|---|---|---|---|
| SYS-01 | [Identity provider, e.g. Google Workspace or Microsoft 365] | SSO and email; the gate to everything else | Admin console user export | Super admin | [Y/N] |
| SYS-02 | [Cloud provider account] | Hosts the mock workloads | IAM users and roles export / credential report | Root, admin roles | [Y/N] |
| SYS-03 | [Code repository organization] | Source code and CI | Organization members export | Owner | [Y/N] |
| SYS-04 | Vanta (compliance platform) | Holds evidence; read access to the systems above | Vanta user/admin list | Admin | n/a |
| SYS-05 | [Password manager] | Stores credentials | Admin console member list | Owner, admin | [Y/N] |
| SYS-06 | Lab work laptop (local accounts) | Endpoint inside the 800-171 boundary | Local account list (`net user` on Windows, `dscl . list /Users` on macOS) | Local admin | [Y/N] |

SYS-04 is on the list on purpose. The compliance tool can read every connected system, so its own
user list gets reviewed like any other. See the CC9.2 vendor assessment for the vendor side of that risk.

---

## 5. Population completeness and accuracy

Auditors treat the user list as information produced by the entity (IPE) and test it before they
test the review. A thorough review of an incomplete list still fails.

- [ ] Export pulled from the system itself or through the Vanta integration, never typed by hand
- [ ] Export shows the system, the date and time of the pull, and who pulled it (screenshot of the export screen or file metadata)
- [ ] Record count on the export matches the count shown in the system's own console (tie-out)
- [ ] Includes disabled and suspended accounts, service accounts and API tokens, not only active people
- [ ] Pulled inside the review window, not reused from last quarter
- [ ] Original export kept unmodified; reviewer works in a separate copy
- [ ] If Vanta supplies the list: record the last sync time and tie one system's count to its native console

---

## 6. Review procedure

1. Pull the population for each in-scope system (Section 5).
2. Pull the roster of authorized people and contractors as of the review date: [roster file / location].
3. Match every account to a person on the roster or to a documented service owner. An account with no match is an orphan and is flagged for removal.
4. Record a decision for every account: **Keep**, **Modify** or **Remove**, with a reason. "Approved all" with no reasons is not a review.
5. Compare privileged accounts to the approved admin list. Confirm each admin also has a separate standard account for daily work (3.1.6).
6. Check MFA status and last login. Disable accounts inactive more than [90] days unless a reason is documented (3.5.6).
7. Open a ticket for every Modify and Remove decision.
8. Re-pull the population after changes and confirm each change was made. This close-the-loop step is the one most often missing.
9. Reviewer and approver sign and date the worksheet. Log exceptions in Section 12.
10. File everything in the evidence folder (Section 8) and attach it to the control in Vanta [if the trial supports custom evidence uploads].

---

## 7. Review worksheet

### 7a. Template

| Acct ID | System | Account (pseudonym) | Person / owner | Role | Privileged | MFA | Last login | Roster match | Decision | Reason | Ticket | Change verified (date) | Reviewer | Review date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | |

### 7b. Completed example rows (*illustrative*)

Each row shows a different situation a reviewer runs into. None are real findings.

| Acct ID | System | Account | Person / owner | Role | Privileged | MFA | Last login | Roster match | Decision | Reason | Ticket |
|---|---|---|---|---|---|---|---|---|---|---|---|
| A-001 | SYS-01 | user.principal | Principal (mock) | Standard user | N | Y | [date] | Y | Keep | Daily-use account | — |
| A-002 | SYS-01 | admin.principal | Principal (mock) | Super admin | Y | Y | [date] | Y | Keep | Separate admin account per 3.1.6; used only for admin tasks | — |
| A-003 | SYS-03 | contractor.one | Former contractor (mock) | Member | N | Y | [date] | **N** | Remove | Engagement ended [date]; not on roster | CHG-[n] |
| A-004 | SYS-02 | svc-compliance-ro | Vanta integration (owner: principal) | Read-only role | N | n/a | [date] | Service | Keep | Integration needs read access; scopes confirmed read-only | — |
| A-005 | SYS-05 | test.setup | Created during setup | Member | N | N | [>90 days] | **N** | Remove | Setup test account, never needed after onboarding | CHG-[n] |
| A-006 | SYS-02 | root | Principal (mock), break-glass | Root | Y | Y | [date] | Y | Keep | Break-glass only; no access keys; MFA on | — |
| A-007 | SYS-06 | Admin (shared local) | No named owner | Local admin | Y | n/a | [date] | **N** | Modify | Shared admin account; replace with named admin account and disable | CHG-[n] |

---

## 8. Evidence package index (one folder per quarter)

Suggested path: `evidence/access-reviews/[YYYY-Qn]/`. Do not commit real exports to a public repo.

| # | File | What it proves | Example name |
|---|---|---|---|
| E-01 | Population export per system, with timestamp screenshot | Population is complete and accurate | `E-01_SYS-01_population_[date].csv` |
| E-02 | Roster as of the review date | What "authorized" meant on that day | `E-02_roster_[date].pdf` |
| E-03 | Completed worksheet | Every account got a decision and a reason | `E-03_worksheet_[YYYY-Qn].xlsx` |
| E-04 | Tickets for each Modify / Remove | Decisions were acted on | `E-04_CHG-[n].pdf` |
| E-05 | Post-change re-pull | Changes actually happened | `E-05_SYS-03_repull_[date].csv` |
| E-06 | Dated reviewer and approver sign-off | Review was done and owned, on time | `E-06_signoff_[YYYY-Qn].pdf` |
| E-07 | Exception log | Gaps were recorded, not hidden | `E-07_exceptions_[YYYY-Qn].md` |
| E-08 | Vanta access review record [if used] | Tool-side record of the same review | `E-08_vanta_review_[date].png` |
| E-09 | Termination tickets in the quarter with disable timestamps | Leavers were removed within the SLA | `E-09_terminations_[YYYY-Qn].csv` |

---

## 9. Segregation of duties in a one-person entity

The mock consulting entity has one person, who is also the only administrator. That person can't
independently review their own access, and an auditor will see that immediately.

Options, from strongest to weakest:

1. **Outside reviewer for privileged access.** A second party ([trusted advisor / fractional security lead]) reviews admin accounts and signs E-06 each quarter.
2. **Alerting to a second party.** Admin role changes in SYS-01 and SYS-02 send alerts to a mailbox someone else monitors.
3. **Disclose and accept.** State the limitation in the system description and record a risk acceptance.

Suggested risk register entry (*illustrative*): **R-[next] Self-review of privileged access.**
One person grants, uses and reviews admin rights. Likelihood [L], impact [I]. Treatment: option [1/2/3]
above. Expect the auditor to note this whatever option is chosen.

---

## 10. Type II test plan (what the auditor will do)

| Test | Sample | Attributes checked | Passes when |
|---|---|---|---|
| T-1 Review performed | Quarterly control: commonly 2 of 4 quarters; confirm the auditor's sampling method | Done within [15] days of quarter end; covers every system in §4 | Dated sign-off exists for each sampled quarter |
| T-2 Population accuracy | Each sampled quarter's exports | §5 checklist | Counts tie to the source system |
| T-3 Removals completed | Every Remove / Modify in sampled quarters | Ticket and re-pull | Change shows in the re-pull within [5] business days |
| T-4 Terminations | Leavers in the period (all, if few) | Disable time vs. separation date | Inside the [1 business day] SLA |
| T-5 New access approved | Accounts created in the period | Approval time vs. creation time | Approval came first |
| T-6 Privileged access | All admin accounts | Approved admin list; separate admin and daily accounts | Lists match; no shared admin accounts |
| T-7 Review precision | Sampled worksheets | Reason recorded for each row | No blanket approvals |

---

## 11. What automation covers and what it doesn't

The lab uses Vanta's automated evidence for MFA, encryption and access reviews. Automation helps
most with Section 5 (pulling user lists on a schedule) and with flagging accounts that don't match.

It does not make the decisions in Section 7, write the reasons, confirm removals happened, or solve
the segregation of duties problem in Section 9. Those still need a person and a record.

[Fill in from the trial: which systems were connected, how the access review workflow records
reviewer and date, and a screenshot of one completed review with identifiers redacted.]

---

## 12. Gap log (*illustrative*)

| Gap | SOC 2 | 800-171 | Fix | Tracking |
|---|---|---|---|---|
| G-1 Shared local admin account on the lab laptop | CC6.1, CC6.3 | 3.1.1, 3.5.1, 3.1.6 | Named admin account; disable the shared one | Proposed POA&M-AR-01 |
| G-2 No inactivity disable enforced | CC6.2 | 3.5.6 | Set [90]-day inactivity disable in SYS-01 | Proposed POA&M-AR-02 |
| G-3 No independent reviewer for admin access | CC6.3 | 3.1.4 (related) | Option 1 or 2 in §9 | Risk acceptance R-[next] |
| G-4 Removals not re-verified | CC6.2 | 3.1.1, 3.9.2 | Add procedure step 8 | Procedure update |
| G-5 Roster not kept for contractors | CC6.2 | 3.9.2 | Maintain roster with start and end dates | Procedure update |

These are examples of the kind of gaps a first review finds. They are not entered in the POA&M
workbook until a real review confirms them.

---

## 13. Sign-off

> I reviewed every account listed in E-03 against the roster dated [date]. Each account has a
> recorded decision and reason, and every Remove or Modify decision has a ticket and a verified change.

| Role | Name | Signature | Date |
|---|---|---|---|
| Reviewer | [ ] | [ ] | [ ] |
| Approver | [ ] | [ ] | [ ] |

---

## Disclaimer

Mock environment for education and portfolio use. Contains no real usernames, account IDs,
credentials or CUI. Not legal advice and not an attestation. A SOC 2 report can only be issued by a
licensed CPA firm.
