# Team: To-be process (how the work should happen)

**Case:** FleetCare for Konkan Freight Lines (KFL). Same seven lanes as `process-as-is.md`.
Pain point IDs (P1 to P18) are from `interview-notes.md`. Open question IDs (Q-, R-, A-) are from `open-questions.md`.

**Rules for this file**
- Every change from the as-is map is labelled **removed**, **automated** or **moved**, and carries a change ID (C1 to C11).
- Each change names the pain point it fixes.
- No screens or buttons. Steps say what the role does ("Supervisor approves estimate"), not how.
- We keep Farah's approval limits as she stated them. The ₹10,000 versus ₹25,000 conflict is not settled here. It goes to Farah in DEC-001.
- A to-be step that depends on a decision we do not have is shown with the question ID, not guessed.

## 1. Swimlane map

Labels in square brackets on a step show the change: `[automated C1]`, `[moved C5]`, `[removed C7]`. Steps with no label are unchanged from the as-is map.

```mermaid
flowchart LR
 subgraph DRV["Driver"]
  D0(["Notice problem"])
  D1["Report defect with photos [automated C1]"]
 end

 subgraph SUP["Workshop supervisor"]
  S1["Open job card from the report [automated C2]"]
  S2["See earlier job cards of the truck [automated C3]"]
  S3{"Small job, or big job / skill missing?"}
  S4["Send mechanic"]
  S5["Send truck to partner garage"]
  S6{"Estimate above ₹75,000?"}
  S7["Get two quotes from garages"]
  S7b["Check two quotes are on record [automated C11]"]
  S8{"Estimate amount?"}
  S9["Approve estimate up to ₹25,000 [moved C5]"]
  S10["Check truck"]
  S11["Sign truck fit to drive [automated C8]"]
  S12["Book service before due date [automated C4]"]
 end

 subgraph MEC["Mechanic"]
  M1["Fix small job"]
  M2["Write parts chit and walk it to store (unchanged)"]
  M3["Do service"]
 end

 subgraph GAR["Partner garage"]
  G1["Send estimate"]
  G2["Do the work, only after approval is recorded [moved C5]"]
  G3["Send monthly invoice"]
  G4["Send revised invoice"]
 end

 subgraph DM["Depot manager"]
  DM1["Approve estimate ₹25,000 to ₹1.5 lakh [moved C5]"]
 end

 subgraph FAR["Farah"]
  F1["Approve estimate above ₹1.5 lakh [moved C5]"]
 end

 subgraph ACC["Accounts"]
  A1["Match invoice to approved estimate [automated C9]"]
  A2{"Within the agreed difference? (Q-04)"}
  A3["Pay invoice in Tally"]
  A4["Put invoice on hold"]
  A5["Tell supervisor and garage the difference [automated C10]"]
 end

 SV(["Service due date comes up [automated C4]"])

 D0 --> D1
 D1 --> S1
 S1 --> S2
 S2 --> S3
 S3 -- "small job" --> S4
 S4 --> M1
 M1 -. "parts needed" .-> M2
 M2 -- "parts received" --> M1
 M1 -- "repair finished" --> S10
 S3 -- "big job or skill missing" --> S5
 S5 --> G1
 G1 --> S6
 S6 -- "yes" --> S7
 S7 --> S7b
 S7b --> S8
 S6 -- "no" --> S8
 S8 -- "up to ₹25,000" --> S9
 S8 -- "₹25,000 to ₹1.5 lakh (limits: Q-01, DEC-001)" --> DM1
 S8 -- "above ₹1.5 lakh" --> F1
 S9 -- "approval on record" --> G2
 DM1 -- "approval on record; reminder if it waits [automated C6]" --> G2
 F1 -- "approval on record" --> G2
 G2 --> S10
 S10 --> S11
 S11 -. "billed later, garages bill monthly (Neha)" .-> G3
 G3 --> A1
 A1 --> A2
 A2 -- "yes" --> A3
 A2 -- "no" --> A4
 A4 --> A5
 A5 --> G4
 G4 -- "revised invoice, matched again" --> A1
 SV --> S12
 S12 --> M3
 M3 --> S10
```

## 2. Every change, with the pain point it fixes

| ID | Label | As-is step(s) | To-be step | Lane | Pain point fixed |
|---|---|---|---|---|---|
| C1 | **Automated** | Fill defect slip (M); Call depot (M); Send photos on WhatsApp (M) | Driver reports defect with photos in one step, including when there is no network (the report goes through when signal returns) | Driver | **P13** driver waits 25 min (shadowing); **P14** photos buried in WhatsApp (shadowing); **P16** no network (Rohan) |
| C2 | **Automated** | Open job card in register (M) | The job card opens from the defect report, tied to the truck. The supervisor confirms and completes it. | Workshop supervisor | **P13**; **P2** (history is kept per truck) |
| C3 | **Automated** | (nothing today: "Nobody can see the history") | Supervisor sees the truck's earlier job cards when the job card opens, so a repeat within 30 days is spotted before work starts | Workshop supervisor | **P2** repeat repairs 27% (Farah) |
| C4 | **Automated** | Service due dates in an Excel sheet at each depot | A service due notice reaches the supervisor before the date. The supervisor books service and a mechanic does it. | Workshop supervisor, mechanic | **P11** 35% overdue (Farah) |
| C5 | **Moved** | Approve estimate by WhatsApp, at night, from a photo of a quote (M); approval at ₹25,000 limit not recorded (M\*) | Every approval, by every approver (supervisor, depot manager, Farah), is recorded against the job card by amount band, **before** the garage starts work. Work does not start without it. | Supervisor, depot manager, Farah, garage | **P4** approvals on WhatsApp; **P5** 15% with no approval recorded (Neha); **P18** (the limit itself is for DEC-001) |
| C6 | **Automated** | Estimate sits with the depot manager "a day or two" (Farah) | A reminder goes to the approver when an estimate waits, and the wait is visible to the supervisor. The time limit and the cover when someone is away are not set (Q-03). | Depot manager | **P3** estimates wait; **P1** VOR |
| C7 | **Removed** | Write expected out on whiteboard (M) | The expected out date is kept on the job card and anyone who needs it (supervisor, dispatch, depot manager) sees it there. Dispatch no longer phones to ask. | Workshop supervisor | **P15** out-of-date whiteboard (shadowing); **P17** "is the job done?" calls (Rohan) |
| C8 | **Automated** | Release truck (M\*) | The supervisor's fit-to-drive sign-off is recorded on the job card, with its time. This is the stop point for VOR (Q-06). | Workshop supervisor | **P17** "released" means two things (Rohan); **P1** VOR can be measured |
| C9 | **Automated** | Match invoice to approved estimate (M\*) | The invoice is matched to the approved estimate on the job card without a person doing the check | Accounts | **P6** 30% mismatch (Farah); **P10** month-end pile-up (Neha) |
| C10 | **Removed** | Call supervisor (M); Call garage about held invoice (M) | When an invoice is held, the supervisor and the garage are told the exact difference. The two phone calls go away. | Accounts, supervisor | **P7** nine days to clear (Neha); **P8** garages paid late and leaving (Farah) |
| C11 | **Automated** | Get two quotes from garages (M\*) with no check | For an estimate above ₹75,000 the approval cannot be recorded until two quotes are on record | Workshop supervisor | **P5** approval and evidence missing (Neha) |

## 3. Unhappy paths in the to-be

| # | Case | What should happen | Pain point | Open item |
|---|---|---|---|---|
| T1 | Invoice outside the agreed difference | Accounts holds it. The supervisor and garage are told the difference (C10). The garage sends a revised invoice and accounts matches again. | P6, P7 | The allowed difference is not decided: zero or 10% (Q-04) |
| T2 | A garage starts work with no approval recorded | The garage should not be able to start, and an invoice with no recorded approval cannot be paid until approval is on record | P5 | What the garage does if it has already started (Q-08) |
| T3 | Same fault again within 30 days | The supervisor sees the earlier job card when opening the new one (C3) and can send it back to the first repairer | P2 | How "same fault" is judged (Q-05) |
| T4 | Driver has no network | The report is kept and goes through when signal returns (C1) | P16 | Burst handling and duplicates (R-05) |
| T5 | Approver is away | Approval goes to a cover approver | P3 | Who covers (Q-03) |

## 4. Deliberately unchanged, and not fixed here

| Item | Why |
|---|---|
| Write parts chit and walk it to store (M) | The case shows the steps but no measured wait and no pain point we can quote (Q-07). We will not change what we cannot show is a problem. |
| Garages bill monthly (Neha) | Garages' choice, not KFL's. The to-be absorbs the month-end load (C9) instead of changing it. |
| Payments in Tally | Tally stays the system for payments (assumption). Any change needs the Tally partner, April only (Farah, R-01). |
| **P12** duplicate garages in Tally | Needs the Tally partner and a clean-up decision (Q-10). Not in R1 or R2. |
| **P9** zero tolerance versus 10% | A decision for Farah and audit, not a process step (Q-04). |
| **P18** Nagpur ₹10,000 versus ₹25,000 | A decision for Farah (DEC-001, Q-02). The to-be uses the policy as stated. |
| Accident repairs through the insurer's surveyor | A separate process that takes weeks (Farah). Out of scope (Q-09). |
| The 150 electric trucks | Nobody knows how to maintain them yet (Farah). Not modelled until we know their faults (R-06). |
