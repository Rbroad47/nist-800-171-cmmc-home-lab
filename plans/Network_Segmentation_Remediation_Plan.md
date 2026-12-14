# Network Segmentation Remediation Plan — Home GRC Lab (Mock CUI Environment)

**System:** Home GRC Lab Environment (mock CUI enclave), as defined in `ssp/SSP_Home_GRC_Lab_Environment.docx`
**Plan owner:** Russell "Dusty" Broad, CISA, Security+
**Plan date:** [YYYY-MM-DD]
**Version:** 1.0 (plan, not yet implemented)
**Related artifacts:** SSP boundary finding · `workbooks/Control_Assessment_and_Risk_Register.xlsx` · `workbooks/POAM_and_Control_Matrix_Home_GRC_Lab.xlsx` · `policies/POL-03_Configuration_Management_Policy.docx` · `images/network-current.png` · `images/network-target.png`

> **Read this first:** This is a remediation *plan*. Nothing in it is implemented unless the
> Status column says so. VLAN IDs, subnets and hardware options are example values chosen for
> a typical home network. Fields in [brackets] are where the real decision, date or result goes.
> No real IP addresses, SSIDs, serial numbers or credentials appear in this file.

---

## 1. The finding this plan closes

The SSP's boundary finding: the lab runs on **one flat Wi-Fi network**. The work laptop that
handles (mock) CUI shares a single subnet with personal phones and computers and with IoT
devices (IP cameras, smart plugs). Nothing stops any of those devices from reaching the laptop,
and nothing separates the in-scope system from everything else in the house.

That one finding drives several others:

- **Scope.** With no separation, every device on the Wi-Fi is arguably part of the assessment boundary.
- **Boundary protection (3.13.1, 3.13.5, 3.13.6).** There is no managed boundary between trusted and untrusted devices, and no default-deny.
- **CUI flow (3.1.3).** Nothing controls where traffic from the CUI endpoint can go inside the house.
- **Logging (3.3.5).** Correlating logs is hard when every device sits on the same segment and the router keeps little history.

Risk register reference: [R-00x — boundary / flat network risk]. POA&M reference: [existing POA&M item for the boundary finding].

---

## 2. Requirements this plan supports

Segmentation *supports* these requirements. Closing a requirement still needs evidence that the
control works (Section 9) and an updated assessment.

| Req | Requirement (summarized) | How segmentation helps |
|---|---|---|
| 3.1.3 | Control the flow of CUI per approved authorizations | Inter-zone rules decide what the work zone can reach |
| 3.1.16 | Authorize wireless access before allowing connections | Separate SSIDs and passphrases per zone; IoT and guests never get the work SSID |
| 3.1.17 | Protect wireless access with authentication and encryption | Work SSID on WPA3 (or WPA2-AES where WPA3 isn't supported), WPS off |
| 3.4.1 | Establish baseline configurations and inventories | Phase 0 device inventory, with every device assigned to a zone |
| 3.4.7 | Restrict nonessential ports, protocols and services | Default-deny between zones; only listed flows allowed |
| 3.13.1 | Monitor, control and protect communications at external and key internal boundaries | Router/firewall becomes a managed internal boundary between zones |
| 3.13.2 | Use architectural designs that promote effective security | Documented zone design replaces the flat network |
| 3.13.5 | Implement subnetworks for publicly accessible components, separated from internal networks | Partial fit. No public-facing servers here, but cloud-managed IoT is the most internet-exposed gear, so it gets its own subnet |
| 3.13.6 | Deny network traffic by default, allow by exception | Section 6 rule matrix starts from deny-all |
| 3.12.4 | Develop, document and update the SSP | Phase 6 updates the SSP boundary section and diagrams |

---

## 3. CMMC scoping impact

CMMC Level 2 scoping guidance sorts assets into categories (CUI Assets, Security Protection
Assets, Contractor Risk Managed Assets, Specialized Assets, Out-of-Scope Assets). An asset is
only out of scope if it can't process, store or transmit CUI **and** is physically or logically
separated from CUI assets. On a flat network, that separation doesn't exist. Check the current
version of the DoD CMMC Level 2 Scoping Guide before relying on this table.

| Asset | Category today (flat network) | Target category (after segmentation) |
|---|---|---|
| Work laptop | CUI Asset | CUI Asset (Work zone) |
| Router / firewall, Wi-Fi AP | Security Protection Asset | Security Protection Asset (Mgmt zone) |
| Personal phones and computers | Hard to justify as out of scope: no separation | Out-of-Scope, if the Section 6 rules hold and they never handle CUI |
| IP cameras, smart plugs | Hard to justify as out of scope: no separation | Out-of-Scope, if isolated in the IoT zone |

The point for an assessor: segmentation is what makes the "out of scope" column defensible.
Without it, the boundary in the SSP is a line on a diagram and nothing more.

---

## 4. Current state vs. target state

### Current state (flat)

```mermaid
flowchart TB
    ISP["ISP modem / gateway"] --> R["Consumer router + Wi-Fi AP<br/>one SSID · one subnet"]
    R --- L["Work laptop<br/>(CUI asset)"]
    R --- P["Personal phones / computers"]
    R --- C["IP cameras"]
    R --- S["Smart plugs"]
    P -. "can reach" .-> L
    C -. "can reach" .-> L
    S -. "can reach" .-> L
```

### Target state (segmented)

```mermaid
flowchart TB
    ISP["ISP modem / gateway"] --> FW["VLAN-capable router / firewall<br/>default deny between zones"]
    FW --> W["VLAN 10 · WORK<br/>work SSID, WPA3"]
    FW --> PZ["VLAN 20 · PERSONAL<br/>household SSID"]
    FW --> IZ["VLAN 30 · IOT<br/>internet only, client isolation"]
    FW --> M["VLAN 99 · MGMT<br/>router / AP admin only"]
    W --- L["Work laptop"]
    PZ --- P["Personal phones / computers"]
    IZ --- C["IP cameras"]
    IZ --- S["Smart plugs"]
```

The target design should match `images/network-target.png`. If the final design changes, update
the PNG and the SSP diagram in the same change.

---

## 5. Zone definitions

Example values. Replace with the real ones once the hardware is chosen.

| Zone | VLAN (example) | Subnet (example) | Devices | Wi-Fi | Trust |
|---|---|---|---|---|---|
| WORK | 10 | 10.10.10.0/24 | Work laptop only | Dedicated SSID, WPA3 (WPA2-AES fallback), unique passphrase | Highest |
| PERSONAL | 20 | 10.10.20.0/24 | Household phones, tablets, personal computers | Household SSID | Medium |
| IOT | 30 | 10.10.30.0/24 | IP cameras, smart plugs, other smart-home gear | IoT SSID (2.4 GHz if devices require it), client isolation on | Lowest |
| MGMT | 99 | 10.10.99.0/24 | Router/firewall and AP admin interfaces | No SSID; wired admin port or a single admin device | Restricted |

---

## 6. Inter-zone traffic rules

Rules are evaluated top to bottom. Anything not listed is denied (3.13.6).

| # | Source | Destination | Action | Purpose / notes |
|---|---|---|---|---|
| 1 | Any zone | Router DNS / DHCP / NTP | Allow | Basic network services (NTP supports 3.3.7) |
| 2 | WORK | Internet | Allow | Work traffic, employer VPN if used |
| 3 | PERSONAL | Internet | Allow | Household use |
| 4 | IOT | Internet | Allow | Vendor cloud services. [Optional: limit to known vendor domains] |
| 5 | MGMT | All zones | Allow | Administration |
| 6 | PERSONAL | IOT | [Allow app ports / Deny and use vendor cloud app] | Decision: [ ]. Some smart-home apps need local discovery; document the exception if allowed |
| 7 | Any zone | WORK | **Deny** | Nothing initiates connections to the CUI endpoint |
| 8 | WORK | PERSONAL, IOT | **Deny** | CUI endpoint doesn't talk to untrusted devices |
| 9 | IOT | PERSONAL, WORK, MGMT | **Deny** | IoT is untrusted |
| 10 | PERSONAL, IOT, WORK | MGMT | **Deny** | Admin interfaces reachable only from MGMT |
| 11 | Any | Any | **Deny + log** | Default deny. Log denied inter-zone attempts (feeds 3.3.1 / 3.3.5) |

Also: disable WPS and UPnP on the router, change default admin credentials, and turn off remote
(WAN-side) administration. [Record actual settings.]

---

## 7. Hardware options

| Option | What it is | Pros | Cons | Cost |
|---|---|---|---|---|
| A. Existing router | Use built-in VLAN / multi-SSID support, if the current router has it | No new spend | Many consumer routers can't do inter-VLAN rules or logging | $0 |
| B. Guest network (interim) | Move IoT devices to the router's guest SSID with "access local network" off | Fast, available on most routers | Not true segmentation; limited rules and no logging; only one extra zone | $0 |
| C. VLAN-capable router/firewall + VLAN-aware AP | Small firewall appliance or prosumer router, managed switch if needed, AP that maps SSIDs to VLANs | Real zones, rule matrix, logging | Cost, learning curve, more to maintain | [$ ] |

**Current router supports VLANs / multiple SSIDs:** [Yes / No / Guest network only]
**Decision:** [A / B then C / C]. Rationale: [ ]

---

## 8. Implementation phases

Every change goes through the change process in `POL-03_Configuration_Management_Policy`
(change record, config backup before and after, test, approve).

| Phase | Steps | Evidence produced | Target date | Status |
|---|---|---|---|---|
| 0. Inventory | Export the router's DHCP client list; identify every device; assign each to a zone | Sanitized device inventory with zone assignments (3.4.1) | [ ] | [Not started] |
| 1. Quick wins | Move IoT to guest SSID with isolation (Option B); disable WPS/UPnP; change router admin password; turn off remote admin | Before/after settings screenshots (sanitized) | [ ] | [Not started] |
| 2. Hardware | Choose option; back up current router config; procure if needed; open change record | Change record; config backup | [ ] | [Not started] |
| 3. Build zones | Create VLANs 10/20/30/99; map SSIDs to VLANs; set WPA3/WPA2-AES; unique passphrases per SSID | VLAN and SSID config export | [ ] | [Not started] |
| 4. Rules | Implement Section 6 rule matrix; enable logging of denied inter-zone traffic | Rule export; sample deny log | [ ] | [Not started] |
| 5. Validate | Run Section 9 tests; fix and retest any failures | Completed test table with results | [ ] | [Not started] |
| 6. Document | Update SSP boundary section and diagrams; update control matrix; close POA&M items; re-assess 3.13.1/.5/.6 and 3.1.3/.16/.17 | Updated SSP, matrix, POA&M; README posture update | [ ] | [Not started] |

---

## 9. Validation test plan

Test only devices you own. Use a spare phone or laptop joined to each SSID as the test client.

| Test | From | To | Method | Expected | Actual |
|---|---|---|---|---|---|
| T-01 | Test client on IOT | Work laptop | Ping; port scan of the laptop's address | No response / all filtered | [ ] |
| T-02 | Test client on PERSONAL | Work laptop | Ping; file share (SMB) and remote desktop ports | Blocked | [ ] |
| T-03 | Work laptop | Internet | Browse; connect employer VPN if used | Works | [ ] |
| T-04 | Test client on PERSONAL or IOT | Router admin page | Browse to admin interface | Not reachable | [ ] |
| T-05 | IoT devices | Vendor cloud | Use the camera and plug apps from a phone | Devices still work | [ ] |
| T-06 | Test client on IOT | Another IoT device | Ping (client isolation) | Blocked | [ ] |
| T-07 | Firewall log | — | Review log after T-01/T-02 | Denied attempts recorded with time and source | [ ] |
| T-08 | Work SSID | — | Check security mode and WPS setting | WPA3 or WPA2-AES; WPS off | [ ] |

**Pass criteria:** all tests return the expected result, or a documented, approved exception exists.

---

## 10. Rollback

- Back up the router/firewall configuration before Phase 3 and before Phase 4.
- If the work laptop loses connectivity or a critical household device stops working and can't be fixed within [60] minutes, restore the last backup and reopen the change record.
- Record what failed and why before trying again.

---

## 11. Risks and dependencies

| Risk / dependency | Impact | Handling |
|---|---|---|
| Router doesn't support VLANs | Can't build real zones | Option B as interim; Option C as the fix |
| Some IoT devices only join 2.4 GHz or need local discovery | Devices drop off or apps stop working | 2.4 GHz IoT SSID; documented Rule 6 exception |
| Work laptop is employer-managed | Employer VPN or policy may restrict changes | Confirm the laptop works on the new SSID; no changes to the laptop itself |
| ISP gateway also routes (double NAT) | Confusing routing, some services break | Put the ISP gateway in bridge mode if supported, or document it |
| Household disruption during cutover | Pushback, rushed shortcuts | Schedule a cutover window; keep a rollback ready |

---

## 12. POA&M entries (suggested; add to `workbooks/POAM_and_Control_Matrix_Home_GRC_Lab.xlsx`)

Link these to the existing boundary-finding POA&M item: [existing ID].

| POA&M ID | Weakness | Planned action | Milestone | Target date | Status |
|---|---|---|---|---|---|
| POA&M-NET-01 | No device inventory tied to network zones | Phase 0 inventory | Inventory complete, every device assigned | [ ] | Open |
| POA&M-NET-02 | IoT shares a subnet with the CUI endpoint | Phase 1 guest SSID isolation, then Phase 3 IoT VLAN | IoT isolated from WORK | [ ] | Open |
| POA&M-NET-03 | No default-deny between internal devices | Phase 4 rule matrix | Rules in place and exported | [ ] | Open |
| POA&M-NET-04 | Router admin reachable from any device; WPS/UPnP [on/off] | Phase 1 hardening; MGMT zone in Phase 3 | Admin reachable from MGMT only | [ ] | Open |
| POA&M-NET-05 | Segmentation not validated or documented | Phases 5–6 | Tests passed; SSP and diagrams updated | [ ] | Open |

---

## 13. Definition of done

- Every device is in the inventory and assigned to a zone.
- Section 6 rules are in place, exported and backed up.
- All Section 9 tests pass, or exceptions are documented and approved.
- SSP boundary section, `network-current.png` and `network-target.png` reflect the real network.
- Boundary-related requirements are re-assessed and the README posture table is updated.

*Mock environment for education and portfolio use. Not an official CMMC assessment and not legal advice.*
