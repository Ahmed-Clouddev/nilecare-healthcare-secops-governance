# Incident exercise mapped to the brief's five phases

Stage 5 addendum, Case B, NileCare Clinics. Fictional tabletop (AS-26).

The brief (Step 11) frames the tabletop as **Detect → Contain → Investigate → Recover → Learn**. The Stage 5 log uses its own working labels (Signal, Detect, Triage, Scope, Contain, Decide, Recover, Notify, Review). This table assigns all 19 log entries to the brief's phases, and to the matching NIST CSF 2.0 function. Times are copied from `evidence/incident_exercise_log.txt`.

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
