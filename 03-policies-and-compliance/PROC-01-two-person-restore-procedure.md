# PROC-01 Two-person restore procedure

NileCare Clinics. Fictional. Draft v1.0, December 2026. Under POL-03 Backup and Recovery. Implements BK-03, BK-04 and BK-05, and RULE-08 v1.1. Owner: IT Administrator. Accountable: General Manager.

**Why this procedure exists.** In Stage 4, AT-06 failed because "two approvals" was satisfied by two accounts belonging to one person. In Stage 5, the first restore was started by one administrator alone and abandoned after 1 h 35 min. This procedure writes down the version that works.

**When to use it.** Use it for every restore of patient data (S1, S2, S6, S7): for real incidents and for the quarterly test (BK-03).

**Targets.** Recovery point (RPO) of 24 hours or less. Recovery time (RTO) of 4 working hours or less (BK-03).

## Steps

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

## What auditors check (KPI-06)
- Four quarterly restore records a year, each with two approver signatures from different people.
- Measured RPO and RTO for each restore, including misses.
- No restore record approved by a shared or service account.
