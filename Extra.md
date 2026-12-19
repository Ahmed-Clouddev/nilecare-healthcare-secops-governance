# NileCare Clinics — Team Addendum: Kareem Diaa Helal

NileCare Clinics. Fictional organisation. Draft v1.0, December 2026.

This file collects the supporting material that Kareem Diaa Helal wrote in December 2026 for Stages 3 to 6, and the record of his contribution. It keeps his identifiers in line with the 18 December pack: POL-01 to POL-05 and PRC-01 are the Stage 3 documents, the nine rules RULE-01 to RULE-09 are in Stage 4, and every figure matches the main deliverables. The restore procedure was drafted as PROC-01 and is numbered PRC-02 here so that it does not clash with PRC-01.

Contents:

1. POL-00 Information Security Policy (organisation-wide)
2. PRC-02 Two-person restore procedure
3. Framework mapping: NIST CSF 2.0, ISO/IEC 27001:2022 and COBIT 2019
4. Authorisation architecture: PAP, PIP, PDP, PEP, and the RBAC + ABAC model
5. Incident exercise mapped to the five phases: Detect, Contain, Investigate, Recover, Learn
6. References
7. Contribution record
8. Note on this file

---

## 1. POL-00 Information Security Policy (organisation-wide)

NileCare Clinics. Fictional organisation. Draft v1.0, December 2026. Owner: General Manager. Review: annually, with POL-01 to POL-05.

POL-00 is the organisation-wide policy that sits above the Case B policy set. POL-01 to POL-05 are the five case policies. PRC-01 is the access procedure in Stage 3 section 11, and PRC-02 is the restore procedure in Part 2 of this file.

### 1.1 Purpose

NileCare holds health data on about 26,000 patients. This policy commits the clinic to protecting the confidentiality, integrity and availability of that data and of the systems that hold it (S1–S8). It does so in proportion to risk, and in line with Egypt's Personal Data Protection Law 151/2020 and its Executive Regulations (816/2025).

### 1.2 Scope

Both clinics (Dokki and Haram), all 28 staff, the eight systems S1–S8, and every third party that handles NileCare data: MediCore, Cairo Reference Lab, the insurers, the ISP and the maintenance vendor.

### 1.3 Principles

1. **One person, one account.** Nobody shares a credential (POL-01).
2. **Least privilege, default deny.** Access is granted from the role matrix and reviewed (POL-01).
3. **Patient data leaves only by an approved channel** (POL-02).
4. **Every important record can be restored,** and the restore is proven by test, not assumed (POL-03).
5. **Guests and unmanaged devices never reach clinical systems** (POL-04).
6. **A clinical record is right before it is fast.** Two identifiers are checked before filing (POL-05).
7. **Mistakes are reported, not hidden.** The first response to a breach is to fix the cause.

### 1.4 Roles

| Role | Responsibility |
|---|---|
| General Manager | Accountable for information security and data protection. Approves this policy, the risk register and the budget. Interim privacy contact until a DPO is appointed (A-2). |
| Data Protection Officer (to be appointed, A-2) | Monitors PDPL compliance. Is the contact for the Personal Data Protection Center. |
| IT Administrator | Custodian of S1–S8. Runs the controls. Cannot review his own administrative actions (AC-06). |
| Asset owners (Table 5, Stage 1) | Decide who may use their asset. Sign off risk treatment. |
| All staff | Follow the policies, complete awareness training (O5), and report incidents immediately (DA-08). |

### 1.5 Risk management

Risks are identified, scored (likelihood × impact, 5 × 5) and priced (SLE, ATLE) as in Stage 2. They are reviewed at least once a year and after any incident. Accepting a residual risk is a written decision by the General Manager. R3 is the current example, at residual 15.

### 1.6 Policy framework

| Level | Document |
|---|---|
| High-level policy | POL-00 (this document) |
| Supporting policies | POL-01 Access Control; POL-02 Data Protection, E-mail and Records; POL-03 Backup and Recovery; POL-04 Network and Endpoint; POL-05 Clinical Data Integrity |
| Procedures | PRC-01 Access request, change and leaver (Stage 3, section 11); PRC-02 Two-person restore (Part 2 of this file) |

### 1.7 Compliance and measurement

Compliance is measured through KPI-01 to KPI-11 and reported quarterly to the General Manager. Breaches of policy are handled under the staff disciplinary procedure. Exceptions must be written, time-limited and approved by the General Manager.

### 1.8 Approval

Approved by: General Manager (signature) _______  Date: _______

---

## 2. PRC-02 Two-person restore procedure

NileCare Clinics. Fictional. Draft v1.0, December 2026. Under POL-03 Backup and Recovery. Implements BK-03, BK-04 and BK-05, and RULE-08 v1.1. Owner: IT Administrator. Accountable: General Manager.

**Why this procedure exists.** In Stage 4, AT-06 failed because "two approvals" was satisfied by two accounts belonging to one person. In Stage 5, the first restore was started by one administrator alone and abandoned after 1 h 35 min. This procedure writes down the version that works.

**When to use it.** Use it for every restore of patient data (S1, S2, S6, S7): for real incidents and for the quarterly test (BK-03).

**Targets.** Recovery point (RPO) of 24 hours or less. Recovery time (RTO) of 4 working hours or less (BK-03).

### 2.1 Steps

| # | Who | Step | Record |
|---|---|---|---|
| 1 | Requester (normally IT Administrator) | Open a restore request: what must be restored, why, and which copy (NAS snapshot, offline drive, or vendor point-in-time recovery). Write down the age of each available copy. | Restore request form |
| 2 | Requester | Check the recovery point. If the newest copy is older than 24 hours, write "RPO target missed" on the form and continue. Never hide the miss. | Form, RPO field |
| 3 | Two approvers | Two **different people**, neither of them the requester, approve: the General Manager plus the Operations Manager or Medical Lead. A shared mailbox, a service account (e.g. SVC-ITHELP) or the requester's own second account is **not** an approver (RULE-08 v1.1, AM-1). | Two signatures, names and times |
| 4 | IT Administrator | Retrieve the offline drive from the safe and the recovery key from its sealed envelope (BK-05). Note the time the clock starts. | Key log |
| 5 | IT Administrator, witness present | Restore to a spare machine or staging tenant first, never straight over the live system. | Console session ID |
| 6 | Data owner (Medical Lead for clinical records) | Verify a sample of restored records against the paper file. Re-key anything changed since the recovery point. Sign. | Verification signature |
| 7 | IT Administrator + witness | Switch over to the restored data. Note the stop time; RTO = stop time minus the time of the step 3 approval. | RTO field |
| 8 | IT Administrator | Complete the restore record: what was restored, how long it took, what failed and what changes (BK-04). A failed test is recorded as a failure. | Restore record (BK-04) |
| 9 | General Manager | Review the record. If the RPO or RTO was missed, raise an action and update the risk register (R7). | Sign-off |

### 2.2 What auditors check (KPI-06)

- Four quarterly restore records a year, each with two approver signatures from different people.
- Measured RPO and RTO for each restore, including misses.
- No restore record approved by a shared or service account.

---

## 3. Framework mapping: NIST CSF 2.0, ISO/IEC 27001:2022 and COBIT 2019

Stage 3 addendum, Case B, NileCare Clinics. Fictional organisation.

Stage 3 section 7.3 maps twelve requirements across six frameworks: ISO/IEC 27001:2022, NIST CSF 2.0, COBIT 2019, OWASP Top 10:2025, PDPL 151/2020 and PCI DSS v4.0.1. Stage 3 also maps the 16 PDPL obligations and the 10 OWASP categories in full. This addendum maps the same control options, policies, actions and tests in more depth to the other three frameworks named in the brief, so that every reference has evidence behind it: Egypt PDPL 151/2020, ISO/IEC 27001:2022, NIST CSF 2.0, COBIT 2019 and OWASP Top 10:2025.

It uses the pack's existing IDs unchanged: risks R1–R8, options O1–O5, policies POL-01 to POL-05, clauses (AC, DA, BK, NW, CL), actions A-1 to A-6 and tests AT-01 to AT-06.

> **What this mapping claims, and what it does not.** It shows which framework requirement each NileCare decision answers. It is evidence for the brief's compliance criterion, not a certification or a statement that NileCare complies (AS-14). Check every identifier below against the official publication. NIST CSF 2.0 and COBIT 2019 are listed in the references; the ISO control titles follow the 2022 Annex A list.

### 3.1 How the three frameworks fit together

| Framework | What it is for | The question it answers for NileCare |
|---|---|---|
| NIST CSF 2.0 | Outcomes, grouped in six functions: Govern, Identify, Protect, Detect, Respond, Recover | Does the package cover every function, or only Protect? |
| ISO/IEC 27001:2022 | A management system (clauses 4–10) plus 93 Annex A controls in four themes: organisational (5), people (6), physical (7), technological (8) | Which Annex A control does each option implement? |
| COBIT 2019 | Governance and management objectives (EDM, APO, BAI, DSS, MEA) | Who is accountable, and is the decision governed rather than just made? |

### 3.2 Control options O1–O5 (the EGP 28,200 package)

| Option | Risks | NIST CSF 2.0 | ISO/IEC 27001:2022 Annex A | COBIT 2019 | Pack evidence |
|---|---|---|---|---|---|
| **O1** Named accounts, MFA, conditional access, export alert (EGP 8,600) | R1, R5 | PR.AA-01 identities and credentials managed; PR.AA-03 users authenticated; PR.AA-05 access permissions managed | 5.16 Identity management; 5.17 Authentication information; 5.18 Access rights; 8.2 Privileged access rights; 8.5 Secure authentication | DSS05.04 Manage user identity and logical access; APO13 Managed security | AC-01, AC-04, AC-05; AT-02, AT-03 |
| **O2** Encrypted claim submission, fixed recipient list (EGP 5,400) | R4 | PR.DS-02 confidentiality and integrity of data in transit protected | 5.14 Information transfer; 8.24 Use of cryptography | DSS05 Managed security services; DSS06 Managed business process controls | DA-01, DA-02, DA-03 |
| **O3** Second offline drive, NAS snapshots, tested runbook (EGP 7,200) | R7 (R2) | PR.DS-11 backups created, protected, maintained and tested; RC.RP incident recovery plan execution | 8.13 Information backup; 5.30 ICT readiness for business continuity | DSS04.07 Manage backup arrangements; DSS04 Managed continuity | BK-01 to BK-07; AT-06; PRC-02 |
| **O4** NAS firmware, share permissions, guest VLAN (EGP 4,600) | R6, R8 | PR.IR-01 networks and environments protected from unauthorised access; PR.PS-02 software maintained | 8.20 Networks security; 8.22 Segregation of networks; 8.3 Information access restriction; 8.8 Management of technical vulnerabilities | DSS05.02 Manage network and connectivity security | NW-01; AT-04 |
| **O5** Awareness day, quarterly phishing simulation (EGP 2,400) | R2 | PR.AT-01 personnel are aware and trained | 6.3 Information security awareness, education and training | APO07.03 Maintain skills and competencies of personnel | KPI-10, KPI-11; poster and quiz |

### 3.3 Policies POL-01 to POL-05 and the governance work

| Item | NIST CSF 2.0 | ISO/IEC 27001:2022 | COBIT 2019 |
|---|---|---|---|
| Policy set as a whole, incl. POL-00 umbrella policy | GV.PO policy | 5.1 Policies for information security; clause 5.2 Policy | APO01 Managed I&T management framework |
| POL-01 Access Control | PR.AA | 5.15 Access control; 5.18 Access rights | DSS05.04 |
| POL-02 Data Protection, E-mail and Records | PR.DS; GV.OC-03 legal and regulatory requirements understood | 5.14 Information transfer; 5.34 Privacy and protection of PII | DSS06; MEA03 Managed compliance with external requirements |
| POL-03 Backup and Recovery | PR.DS-11; RC.RP | 8.13; 5.30 | DSS04 |
| POL-04 Network and Endpoint | PR.IR-01; PR.PS | 8.1 User endpoint devices; 8.7 Protection against malware; 8.20; 8.22 | DSS05.02, DSS05.03 Manage endpoint security |
| POL-05 Clinical Data Integrity (procedure, no purchase) | PR.DS-01 data at rest protected (integrity) | 5.37 Documented operating procedures | DSS06.02 Control the processing of information |
| RACI (15 activities, 8 roles) | GV.RR roles, responsibilities and authorities | 5.2 Roles and responsibilities; 5.3 Segregation of duties | APO01; EDM01 Ensured governance framework setting and maintenance |
| Stages 1–2: assets, risk register, SLE/ATLE, decision tree | ID.AM asset management; ID.RA risk assessment; GV.RM risk management strategy | 5.9 Inventory of information and other associated assets; 5.12 Classification of information; clauses 6.1.2 and 6.1.3 risk assessment and treatment | APO12 Managed risk; EDM03 Ensured risk optimisation |

### 3.4 Management actions A-1 to A-6 (zero cost)

A-1 to A-4 are in Stage 3. A-5 and A-6 come from Stage 5.

| Action | NIST CSF 2.0 | ISO/IEC 27001:2022 | COBIT 2019 |
|---|---|---|---|
| A-1 Apply for the PDPL licence | GV.OC-03 | 5.31 Legal, statutory, regulatory and contractual requirements | MEA03 |
| A-2 Appoint and register a DPO | GV.RR | 5.2; 5.34 | APO01; EDM01 |
| A-3 Write the record of processing | GV.OC-03; ID.AM | 5.34; 5.9 | MEA03 |
| A-4 Read and amend the MediCore contract | GV.SC-05 cybersecurity requirements in supplier contracts | 5.19 Supplier relationships; 5.20 Addressing security within supplier agreements | APO10 Managed vendors |
| A-5 Switch on mailbox-rule and sign-in alerting | DE.CM-03 personnel activity and technology usage monitored; DE.AE adverse event analysis | 8.15 Logging; 8.16 Monitoring activities | DSS05.07 Manage vulnerabilities and monitor the infrastructure for security-related events |
| A-6 Write the incident runbook and call tree | RS.MA incident management; RS.CO incident response reporting and communication | 5.24 Incident management planning and preparation; 5.26 Response to information security incidents | DSS02 Managed service requests and incidents |

### 3.5 Testing and the exercise

| Activity | NIST CSF 2.0 | ISO/IEC 27001:2022 | COBIT 2019 |
|---|---|---|---|
| Six access tests, three runs, RULE-08 repaired (Stage 4) | ID.IM-02 improvements identified from security tests and exercises | 5.36 Compliance with policies, rules and standards; clause 9.1 monitoring and evaluation | MEA02 Managed system of internal control |
| Tabletop incident exercise, 19 entries, 3 of 7 checks (Stage 5) | ID.IM-02; RS.MA; RS.CO; RC.RP | 5.24 to 5.28 incident management, assessment, response, learning, evidence | DSS02; DSS04 |
| Lessons learned: AM-1 to AM-4 (Stage 5) | ID.IM-03 improvements identified from operational processes | 5.27 Learning from information security incidents; clause 10.1 continual improvement | MEA01 Managed performance and conformance monitoring |

### 3.6 Coverage check: all six NIST CSF 2.0 functions

| Function | Covered by | Coverage |
|---|---|---|
| Govern (GV) | POL-00 to POL-05, RACI, A-1 to A-4 | Covered on paper; DPO and licence still open (A-1, A-2) |
| Identify (ID) | Stages 1–2, risk register, tests and exercise | Covered |
| Protect (PR) | O1 to O5 | Strongest function: most of the EGP 28,200 lands here |
| Detect (DE) | A-5 only | **Weakest.** Stage 5 detection came from the insurer after 35 h 25 min (F-2) |
| Respond (RS) | DA-08, A-6, the exercise | Partly covered; the runbook is still to be written |
| Recover (RC) | O3, BK-01 to BK-07, PRC-02 | Designed, not yet met: both RPOs and the RTO were missed in Stage 5 (F-3) |

**The finding this adds:** the package is weighted heavily towards Protect. Detect depends on one zero-cost action (A-5) whose cost is itself an assumption (AS-29). This matches Stage 6 finding F-2, so it reinforces the report rather than contradicting it.

---

## 4. Authorisation architecture: PAP, PIP, PDP, PEP, and the RBAC + ABAC model

Stage 4 addendum, Case B, NileCare Clinics. Fictional organisation.

Stage 4 section 4.1 explains what the PAP, PIP, PDP and PEP do. This addendum adds the RBAC + ABAC analysis, the AT-06 defect in component terms, the decision written as one logic rule, and the three logic rules that the brief asks for. It uses Stage 4's own roles, systems and rules.

### 4.1 The four components, mapped to NileCare

| Component | What it does | At NileCare (design) | In the Stage 4 mock |
|---|---|---|---|
| **PAP** Policy Administration Point | Where access policy is written, approved and versioned | Stage 3 policies (POL-01 to POL-05) and the access matrix (10 roles × 8 systems). The IT Administrator maintains them and the General Manager approves them (AC-02, AC-06). | The rule set and matrix in the engine, versioned by `rule_version` (RULE-08 went from 1.0 to 1.1) |
| **PIP** Policy Information Point | Supplies the attributes a decision needs | The account directory (person ↔ account, active or left, shared or service flag), role assignment, MFA status, the actor's clinic and the record's clinic, the EHR care relationship, network zone (staff / clinical / guest VLAN), vendor ticket, restore approver list | The request fields: `account_active`, `role`, `clinic`, `record_clinic`, `assigned`, `relationship`, `mfa`, `network`, approvers |
| **PDP** Policy Decision Point | Evaluates the request against the policy and returns ALLOW or DENY, with a reason | One logical decision point. In practice this is spread across MediCore, LabLink, Microsoft 365 conditional access and the NAS, which is the reason AS-24 exists. | The engine: nine rules evaluated in order. It returns effect, rule, reason, obligations and trace (Stage 4, Table 6). |
| **PEP** Policy Enforcement Point | Intercepts the request, asks the PDP, and enforces the answer | The EHR login and record-open gate (S1), LabLink (S2), the M365 sign-in (S5), the NAS share (S6), the restore console (S7), the Wi-Fi/VLAN boundary (S8) | The test harness, which sends each AT-0x request to the engine and records the verdict in `evidence/access_test_run.log` |

**Request flow.** A user acts. The PEP intercepts and builds a request. The PDP evaluates it, pulling attributes from the PIP, under the policy published by the PAP. The PDP returns an effect plus obligations. The PEP enforces the effect, and RULE-09 logs it.

**Worked example: AT-06 case 6b, the defect.** The PEP is the restore console. It asks the PDP whether a restore approved by `acct-gm` and `SVC-ITHELP` may proceed.
- Under RULE-08 v1.0, the PDP counted two approver strings and returned ALLOW.
- The problem was in the PIP. It had no attribute saying "SVC-ITHELP is a shared mailbox controlled by the requester".
- v1.1 fixed both sides. The PIP now resolves each approver to a person, and the PAP's rule refuses shared and service accounts and the requester.
- **Lesson:** a correct policy with missing attributes still gives the wrong decision.

### 4.2 RBAC + ABAC: what kind of model this is

**RBAC (role-based).** Permissions attach to roles, not to people. The 10 × 8 matrix (43 grants, 11 explicit denials, default deny) is RBAC. **RULE-04** is the RBAC check: does this role hold a grant at this level on this system?

**ABAC (attribute-based).** The decision also depends on attributes of the subject, the resource and the environment. Five of the nine rules are ABAC conditions:

| Rule | Attribute type | Attribute |
|---|---|---|
| RULE-03 | Subject / environment | Second factor present on S1, S2 or S5 |
| RULE-05 | Subject + resource | Actor's clinic equals the record's clinic |
| RULE-06 | Subject + resource | Clinical relationship or assignment (or a break-glass reason) |
| RULE-07 | Environment | Network zone (guest devices are refused); open vendor ticket |
| RULE-08 | Action context | Two distinct people approve a restore, and neither is the requester or a shared/service account |

RULE-01 and RULE-02 are identity checks: the account must be active and must belong to a named person. RULE-09 adds **obligations**: log entry, recovery point, break-glass review. An ALLOW is therefore never unconditional and never silent.

**Conclusion:** NileCare's model is **RBAC with ABAC constraints**, a hybrid. The roles keep the matrix readable for a 28-person clinic. The attributes catch the cases a role cannot express, such as the right role at the wrong clinic, on a guest device, or without MFA.

### 4.3 The decision as one logic rule

For any request:

```text
ALLOW =  account_active                          (RULE-01)
     AND named_person                            (RULE-02)
     AND (sensitive_system  → mfa)                (RULE-03)
     AND role_grant(role, system, level)          (RULE-04, RBAC)
     AND (own_clinic_grant  → same_clinic)        (RULE-05)
     AND (clinical_content  → relationship OR break_glass)   (RULE-06)
     AND permitted_zone                           (RULE-07)
     AND (privileged_action → two_distinct_people
                              AND requester ∉ approvers
                              AND no_shared_or_service_approver)   (RULE-08)
DENY otherwise (default deny); RULE-09 attaches obligations to every ALLOW.
```

The brief's example rule, `ALLOW = account_active AND correct_role AND object_assigned`, is a subset of this one: RULE-01, RULE-04 and RULE-06.

### 4.4 Three logic rules (brief: "3 logic rules")

| # | Rule | Tests that exercise it |
|---|---|---|
| L1 Identity | `ALLOW → account_active ∧ named_person ∧ (sensitive → mfa)` | AT-02, AT-03 |
| L2 Least privilege | `ALLOW → role_grant ∧ (own_clinic → same_clinic) ∧ (clinical → relationship)` | AT-01, AT-05 |
| L3 Separation and zone | `ALLOW → permitted_zone ∧ (restore → two distinct non-requester people)` | AT-04, AT-06 |

---

## 5. Incident exercise mapped to the five phases: Detect, Contain, Investigate, Recover, Learn

Stage 5 addendum, Case B, NileCare Clinics. Fictional tabletop (AS-26).

The brief frames the tabletop as **Detect → Contain → Investigate → Recover → Learn**. The Stage 5 log uses its own working labels (Signal, Detect, Triage, Scope, Contain, Decide, Recover, Notify, Review). This table assigns all 19 log entries to the brief's phases, and to the matching NIST CSF 2.0 function. Times are copied from `evidence/incident_exercise_log.txt`.

| Brief phase | Log entries (17–19 Nov 2026) | Count | Brief question | Answer from the log | NIST CSF 2.0 |
|---|---|---|---|---|---|
| **1 Detect** | 08:40 Signal (insurer e-mail); 09:05 Detect (Accountant, T+0) | 2 | What looked suspicious? | A claim (11842) the Accountant did not submit. The clinic was told by a third party, 35 h 25 min after the first unauthorised access (F-2). | DE.AE |
| **3 Investigate** (in the log it starts before containment) | 09:20 Triage; 09:35 Triage (forwarding rule found); 09:50 Scope (38 records); 10:40 Scope (2 claims, NAS not reached); 11:05 Decide (notify); 12:10 Decide (3 records altered) | 6 | What fake logs do you check? | Mailbox rule export, EHR audit extract (41 lines), sent-items list, NAS permission export, EHR change report | RS.AN |
| **2 Contain** | 10:15 Contain | 1 | What do you block first? | Disable `frontdesk`, enable MFA on S1 and S5, reissue 7 passwords in person, remove the forwarding rule, change the guest key. 1 h 10 min after awareness. | RS.MI |
| **4 Recover** | 13:00 restore alone (USB); 14:35 abandoned (RPO 81 h 40 min); 14:50 vendor ticket; 16:20 vendor PITR (RPO 33 h 40 min); 17:05 two-person approval; 18:50 records re-keyed and signed | 6 | How can normal work resume? | Vendor point-in-time restore approved by two people. 6 h 40 min against a 4 h target; both RPOs missed the 24 h target (F-3). | RC.RP |
| *Notify* (a legal step the brief's model doesn't name; PDPL 72-hour duty) | 18 Nov 09:15 PDPC; 09:30 insurers; 11:00 the 38 patients | 3 | n/a | Notified 24 h 10 min after awareness, inside 72 h. Named an interim contact because there is no DPO (F-4). | RS.CO |
| **5 Learn** | 19 Nov 10:00 Review | 1 | What should change? | Five findings (F-1 to F-5); amendments AM-1 to AM-4; actions A-5, A-6 | ID.IM |
| | **Total** | **19** | | | |

**What the mapping shows.**

- Investigation started before containment. The clinic contained at 10:15 only after reading the mailbox rule (09:35) and the audit trail (09:50). In a real incident, containing first would be reasonable: disabling `frontdesk` needs no investigation.
- That ordering is a design point to defend, not an error. The exercise followed the evidence as it arrived.
- Notification does not fit any of the brief's five phases, so it is shown separately rather than forced into Recover.

---

## 6. References

The final report lists the eight core sources (items 1, 2, 4, 5, 6, 7, 8 and 11 below). This addendum adds the sources for the restore procedure, the RBAC and ABAC model, the incident mapping and the course material.

### Law and regulation (Egypt)

1. Arab Republic of Egypt. *Law No. 151 of 2020 on the Protection of Personal Data* (PDPL). Official Gazette, July 2020. Official English text, ILO NATLEX, natlex.ilo.org.
2. Minister of Communications and Information Technology. *Decree No. 816 of 2025 issuing the Executive Regulations of the Personal Data Protection Law.* Issued 1 November 2025; in force 2 November 2025; one-year grace period to 31 October 2026. Personal Data Protection Center, pdpc.gov.eg.
3. Personal Data Protection Center (PDPC), Egypt. Published guidance accompanying the Executive Regulations.

### Standards, frameworks and specifications

4. ISO/IEC 27001:2022. *Information security, cybersecurity and privacy protection — Information security management systems — Requirements.* ISO, iso.org, 2022. Annex A control numbers and titles cited; no licensed text quoted.
5. National Institute of Standards and Technology. *The NIST Cybersecurity Framework (CSF) 2.0.* NIST CSWP 29, 26 February 2024. https://doi.org/10.6028/NIST.CSWP.29
6. ISACA. *COBIT 2019 Framework: Governance and Management Objectives.* ISACA, 2018. isaca.org/resources/cobit.
7. OWASP Foundation. *OWASP Top 10:2025.* https://top10.owasp.org/2025
8. PCI Security Standards Council. *Payment Card Industry Data Security Standard v4.0.1*, June 2024. pcisecuritystandards.org/document_library.
9. NIST. *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile.* SP 800-61 Rev. 3, April 2025.

### Access control

10. Hu, V. C. et al. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations.* NIST SP 800-162, January 2014.
11. OASIS. *eXtensible Access Control Markup Language (XACML) Version 3.0.* OASIS Standard, 22 January 2013. Source of the PAP / PIP / PDP / PEP terms.
12. Ferraiolo, D., Sandhu, R. et al. *Proposed NIST Standard for Role-Based Access Control.* ACM TISSEC 4(3), 2001.

### Course material

13. Course brief: *Cybersecurity Governance Project, kickoff presentation (4 Egyptian case studies)*, 2026.
14. Course lecture slides, CET331 Security Policy, Threats and Risk Management, Fall 2026.

---

## 7. Contribution record

This section records Kareem Diaa Helal's contribution across the programme. The table in `06-final-report/contribution-log.docx` records the shared delivery; this table adds the detail for the supporting material in this file.

| Date | Member | Stage | Contribution | Output | Reviewed by |
|---|---|---|---|---|---|
| Nov 2026 | Both | 1–2 | Phase 1 presentation: Ahmed slides 1–9, Kareem slides 10–17 | `00-phase-1-presentation/` | — |
| Nov 2026 | Kareem Diaa Helal | 1–2 | Review of Stages 1–2: reported the residual-table, Figure 2 and cross-reference inconsistencies; Ahmed applied the fixes in the build | Stage 2 residual table, Figure 2 | Ahmed |
| Dec 2026 | Kareem Diaa Helal | 3 | NIST CSF 2.0, ISO/IEC 27001:2022 and COBIT 2019 mapping | Part 3 of this file | Ahmed |
| Dec 2026 | Kareem Diaa Helal | 3 | POL-00 organisation-wide policy; two-person restore procedure (PRC-02) | Parts 1 and 2 of this file | Ahmed |
| Dec 2026 | Kareem Diaa Helal | 4 | PAP/PIP/PDP/PEP architecture, RBAC + ABAC, three logic rules | Part 4 of this file | Ahmed |
| Dec 2026 | Kareem Diaa Helal | 5 | Mapping of the 19 log entries to Detect / Contain / Investigate / Recover / Learn | Part 5 of this file | Ahmed |
| Dec 2026 | Kareem Diaa Helal | 6 | References; README and dashboard consistency fixes | Part 6; `README.md`; `dashboard/` | Ahmed |
| Dec 2026 | Both | 6 | Final deck presenter split: Ahmed slides 1–7 (165 s), Kareem slides 8–14 (135 s), 300 s total; Kareem presents the RULE-08 defect | `final-slides.pptx`, `contribution-log.docx` | Each other |
| 2026 | Both | 1–6 | All other deliverables were built jointly, and each deliverable was reviewed by the member who did not draft it | All stage folders | Each other |

Kareem drafted his December addenda with AI assistance (Claude), then checked them line by line against the stage documents and edited them. Change or remove this sentence if the course AI-use rule requires it.

**Cross-check rule (brief):** every student reviews at least one teammate's output. Ahmed reviewed all of Kareem's December addenda before adoption. Kareem reviewed Stages 1–2 and the Stage 3–6 addenda.

---

## 8. Note on this file

We chose to keep Kareem's supporting work in this one addendum file for organisational reasons. It keeps all of his December work together in one place and easy to find, and it keeps the six stage documents short and unchanged. The stage documents, the workbook and the final report stay the assessed deliverables. This file adds the supporting depth from his drafts and does not change any figure, risk score, decision or ID in the main pack.
