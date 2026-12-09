# POL-00 Information Security Policy (organisation-wide)

NileCare Clinics. Fictional organisation. Draft v1.0, December 2026. Owner: General Manager. Review: annually, with POL-01 to POL-05.

The brief (Step 6) asks for one high-level, organisation-wide Information Security Policy above the case-specific policies. POL-00 is that policy. POL-01 to POL-05 sit under it, and PROC-01 is the first step-by-step procedure.

## 1. Purpose
NileCare holds health data on about 26,000 patients. This policy commits the clinic to protecting the confidentiality, integrity and availability of that data and of the systems that hold it (S1–S8). It does so in proportion to risk, and in line with Egypt's Personal Data Protection Law 151/2020 and its Executive Regulations (816/2025).

## 2. Scope
Both clinics (Dokki and Haram), all 28 staff, the eight systems S1–S8, and every third party that handles NileCare data: MediCore, Cairo Reference Lab, the insurers, the ISP and the maintenance vendor.

## 3. Principles
1. **One person, one account.** Nobody shares a credential (POL-01).
2. **Least privilege, default deny.** Access is granted from the role matrix and reviewed (POL-01).
3. **Patient data leaves only by an approved channel** (POL-02).
4. **Every important record can be restored,** and the restore is proven by test, not assumed (POL-03).
5. **Guests and unmanaged devices never reach clinical systems** (POL-04).
6. **A clinical record is right before it is fast.** Two identifiers are checked before filing (POL-05).
7. **Mistakes are reported, not hidden.** The first response to a breach is to fix the cause.

## 4. Roles
| Role | Responsibility |
|---|---|
| General Manager | Accountable for information security and data protection. Approves this policy, the risk register and the budget. Interim privacy contact until a DPO is appointed (A-2). |
| Data Protection Officer (to be appointed, A-2) | Monitors PDPL compliance. Is the contact for the Personal Data Protection Center. |
| IT Administrator | Custodian of S1–S8. Runs the controls. Cannot review his own administrative actions (AC-06). |
| Asset owners (Table 5, Stage 1) | Decide who may use their asset. Sign off risk treatment. |
| All staff | Follow the policies, complete awareness training (O5), and report incidents immediately (DA-08). |

## 5. Risk management
Risks are identified, scored (likelihood × impact, 5 × 5) and priced (SLE, ATLE) as in Stage 2. They are reviewed at least once a year and after any incident. Accepting a residual risk is a written decision by the General Manager. R3 is the current example.

## 6. Policy framework
| Level | Document |
|---|---|
| High-level policy | POL-00 (this document) |
| Supporting policies | POL-01 Access Control; POL-02 Data Protection, E-mail and Records; POL-03 Backup and Recovery; POL-04 Network and Endpoint; POL-05 Clinical Data Integrity |
| Procedures | PROC-01 Two-person restore (more to follow: leaver, breach notification) |

## 7. Compliance and measurement
Compliance is measured through KPI-01 to KPI-11 and reported quarterly to the General Manager. Breaches of policy are handled under the staff disciplinary procedure. Exceptions must be written, time-limited and approved by the General Manager.

## 8. Approval
Approved by: General Manager (signature) _______  Date: _______
