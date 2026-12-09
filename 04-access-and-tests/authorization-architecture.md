# Authorisation architecture: PAP, PIP, PDP, PEP, and the RBAC + ABAC model

Stage 4 addendum, Case B, NileCare Clinics. Fictional organisation.

The brief (Step 10) asks the team to explain what the PAP, PIP, PDP and PEP do. Report section 07 asks for "RBAC / ABAC / logic". Stage 4 built all four components as its mock decision engine, but it never named them. This addendum names them, using Stage 4's own roles, systems and rules.

## 1. The four components, mapped to NileCare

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

## 2. RBAC + ABAC: what kind of model this is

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

## 3. The decision as one logic rule

For any request:

```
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

## 4. Three logic rules (brief: "3 logic rules")

| # | Rule | Tests that exercise it |
|---|---|---|
| L1 Identity | `ALLOW → account_active ∧ named_person ∧ (sensitive → mfa)` | AT-02, AT-03 |
| L2 Least privilege | `ALLOW → role_grant ∧ (own_clinic → same_clinic) ∧ (clinical → relationship)` | AT-01, AT-05 |
| L3 Separation and zone | `ALLOW → permitted_zone ∧ (restore → two distinct non-requester people)` | AT-04, AT-06 |
