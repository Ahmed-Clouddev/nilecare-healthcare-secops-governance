# Framework mapping: NIST CSF 2.0, ISO/IEC 27001:2022 and COBIT 2019

Stage 3 addendum, Case B, NileCare Clinics. Fictional organisation.

The brief (Step 7) names five references: Egypt PDPL 151/2020, ISO/IEC 27001:2022, NIST CSF 2.0, COBIT 2019 and OWASP Top 10:2025. Stage 3 maps PDPL (16 obligations) and OWASP (10 categories). This addendum maps the same control options, policies and actions to the other three, so that every reference in the brief has evidence behind it.

It uses the pack's existing IDs unchanged: risks R1–R8, options O1–O5, policies POL-01 to POL-05, clauses (AC, DA, BK, NW, CL), actions A-1 to A-6 and tests AT-01 to AT-06.

> **What this mapping claims, and what it doesn't.** It shows which framework requirement each NileCare decision answers. It is evidence for the brief's compliance criterion, not a certification or a statement that NileCare complies (AS-14 applies). Check every identifier below against the official publication before submission. NIST CSF 2.0 and COBIT 2019 are listed in the references; the ISO control titles follow the 2022 Annex A list.

## 1. How the three frameworks fit together

| Framework | What it is for | The question it answers for NileCare |
|---|---|---|
| NIST CSF 2.0 | Outcomes, grouped in six functions: Govern, Identify, Protect, Detect, Respond, Recover | Does the package cover every function, or only Protect? |
| ISO/IEC 27001:2022 | A management system (clauses 4–10) plus 93 Annex A controls in four themes: organisational (5), people (6), physical (7), technological (8) | Which Annex A control does each option implement? |
| COBIT 2019 | Governance and management objectives (EDM, APO, BAI, DSS, MEA) | Who is accountable, and is the decision governed rather than just made? |

## 2. Control options O1–O5 (the EGP 28,200 package)

| Option | Risks | NIST CSF 2.0 | ISO/IEC 27001:2022 Annex A | COBIT 2019 | Pack evidence |
|---|---|---|---|---|---|
| **O1** Named accounts, MFA, conditional access, export alert (EGP 8,600) | R1, R5 | PR.AA-01 identities and credentials managed; PR.AA-03 users authenticated; PR.AA-05 access permissions managed | 5.16 Identity management; 5.17 Authentication information; 5.18 Access rights; 8.2 Privileged access rights; 8.5 Secure authentication | DSS05.04 Manage user identity and logical access; APO13 Managed security | AC-01, AC-04, AC-05; AT-02, AT-03 |
| **O2** Encrypted claim submission, fixed recipient list (EGP 5,400) | R4 | PR.DS-02 confidentiality and integrity of data in transit protected | 5.14 Information transfer; 8.24 Use of cryptography | DSS05 Managed security services; DSS06 Managed business process controls | DA-01, DA-02, DA-03 |
| **O3** Second offline drive, NAS snapshots, tested runbook (EGP 7,200) | R7 (R2) | PR.DS-11 backups created, protected, maintained and tested; RC.RP incident recovery plan execution | 8.13 Information backup; 5.30 ICT readiness for business continuity | DSS04.07 Manage backup arrangements; DSS04 Managed continuity | BK-01 to BK-07; AT-06; PROC-01 |
| **O4** NAS firmware, share permissions, guest VLAN (EGP 4,600) | R6, R8 | PR.IR-01 networks and environments protected from unauthorised access; PR.PS-02 software maintained | 8.20 Networks security; 8.22 Segregation of networks; 8.3 Information access restriction; 8.8 Management of technical vulnerabilities | DSS05.02 Manage network and connectivity security | NW-01; AT-04 |
| **O5** Awareness day, quarterly phishing simulation (EGP 2,400) | R2 | PR.AT-01 personnel are aware and trained | 6.3 Information security awareness, education and training | APO07.03 Maintain skills and competencies of personnel | KPI-10, KPI-11; poster and quiz |

## 3. Policies POL-01 to POL-05 and the governance work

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

## 4. Management actions A-1 to A-6 (all EGP 0 or outside the budget)

| Action | NIST CSF 2.0 | ISO/IEC 27001:2022 | COBIT 2019 |
|---|---|---|---|
| A-1 Apply for the PDPL licence | GV.OC-03 | 5.31 Legal, statutory, regulatory and contractual requirements | MEA03 |
| A-2 Appoint and register a DPO | GV.RR | 5.2; 5.34 | APO01; EDM01 |
| A-3 Write the record of processing | GV.OC-03; ID.AM | 5.34; 5.9 | MEA03 |
| A-4 Read and amend the MediCore contract | GV.SC-05 cybersecurity requirements in supplier contracts | 5.19 Supplier relationships; 5.20 Addressing security within supplier agreements | APO10 Managed vendors |
| A-5 Switch on mailbox-rule and sign-in alerting | DE.CM-03 personnel activity and technology usage monitored; DE.AE adverse event analysis | 8.15 Logging; 8.16 Monitoring activities | DSS05.07 Manage vulnerabilities and monitor the infrastructure for security-related events |
| A-6 Write the incident runbook and call tree | RS.MA incident management; RS.CO incident response reporting and communication | 5.24 Incident management planning and preparation; 5.26 Response to information security incidents | DSS02 Managed service requests and incidents |

## 5. Testing and the exercise

| Activity | NIST CSF 2.0 | ISO/IEC 27001:2022 | COBIT 2019 |
|---|---|---|---|
| Six access tests, three runs, RULE-08 repaired (Stage 4) | ID.IM-02 improvements identified from security tests and exercises | 5.36 Compliance with policies, rules and standards; clause 9.1 monitoring and evaluation | MEA02 Managed system of internal control |
| Tabletop incident exercise, 19 entries, 3 of 7 checks (Stage 5) | ID.IM-02; RS.MA; RS.CO; RC.RP | 5.24 to 5.28 incident management, assessment, response, learning, evidence | DSS02; DSS04 |
| Lessons learned: AM-1 to AM-4 (Stage 5) | ID.IM-03 improvements identified from operational processes | 5.27 Learning from information security incidents; clause 10.1 continual improvement | MEA01 Managed performance and conformance monitoring |

## 6. Coverage check: all six NIST CSF 2.0 functions

| Function | Covered by | Coverage |
|---|---|---|
| Govern (GV) | POL-00 to POL-05, RACI, A-1 to A-4 | Covered on paper; DPO and licence still open (A-1, A-2) |
| Identify (ID) | Stages 1–2, risk register, tests and exercise | Covered |
| Protect (PR) | O1 to O5 | Strongest function: most of the EGP 28,200 lands here |
| Detect (DE) | A-5 only | **Weakest.** Stage 5 detection came from the insurer after 35 h 25 min (F-2) |
| Respond (RS) | DA-08, A-6, the exercise | Partly covered; the runbook is still to be written |
| Recover (RC) | O3, BK-01 to BK-07, PROC-01 | Designed, not yet met: both RPOs and the RTO were missed in Stage 5 (F-3) |

**The finding this adds:** the package is weighted heavily towards Protect. Detect depends on one zero-cost action (A-5) whose cost is itself an assumption (AS-29). This matches Stage 6 finding F-2, so it reinforces the report rather than contradicting it.
