# Team B4: As-is process (merged)

**Case:** FleetCare for Konkan Freight Lines (KFL). **Merged from:** the six individual process maps (see `merge-log.md`, items 2 and 12 to 14).

**Legend**
- **(M)** = manual step the case states or shows (paper, phone, WhatsApp, register, whiteboard, walking).
- **(M\*)** = step we assume is manual because the case describes no system for it (assumption). Check: shadow one garage job and one invoice.
- No marker = work done by a garage, a mechanic or in Tally, where "manual" is not the point.
- **⏱** = a wait, with its length and source. **Thick arrows and bold labels** = the three worst delays.
- Steps are verb + noun in the client's words. Dotted arrows are unhappy paths.
- Pain point IDs (P1 to P18) are from `interview-notes.md`.

## 1. Swimlane map

```mermaid
flowchart LR
 subgraph DRV["Driver"]
  D0(["Notice problem"])
  D1["Fill defect slip (M)"]
  D2["Call depot (M)"]
  D3["Send photos on WhatsApp (M)"]
 end

 subgraph SUP["Workshop supervisor"]
  S1["Open job card in register (M)"]
  S2["Write expected out on whiteboard (M)"]
  S3{"Small job, or big job / skill missing?"}
  S4["Send mechanic (M*)"]
  S5["Send truck to partner garage (M*)"]
  S6{"Estimate above ₹75,000?"}
  S7["Get two quotes from garages (M*)"]
  S8{"Estimate amount?"}
  S9["Approve estimate up to ₹25,000 (M*)"]
  S10["Check truck (M*)"]
  S11["Release truck (M*)"]
  S12["Call garage about held invoice (M)"]
 end

 subgraph MEC["Mechanic"]
  M1["Fix small job"]
  M2["Write parts chit (M)"]
  M3["Walk parts chit to store (M)"]
 end

 subgraph GAR["Partner garage"]
  G1["Send estimate"]
  G2["Do the work"]
  G3["Send monthly invoice"]
  G4["Send revised invoice"]
 end

 subgraph DM["Depot manager"]
  DM1["Approve estimate ₹25,000 to ₹1.5 lakh (M, WhatsApp)"]
 end

 subgraph FAR["Farah"]
  F1["Approve estimate above ₹1.5 lakh (M, WhatsApp photo of quote)"]
 end

 subgraph ACC["Accounts"]
  A1["Match invoice to approved estimate (M*)"]
  A2{"Matches?"}
  A3["Pay invoice in Tally"]
  A4["Put invoice on hold"]
  A5["Call supervisor (M)"]
 end

 D0 -- "at the depot" --> D1
 D0 -- "on the road" --> D2
 D2 --> D3
 D1 == "<b>⏱ DELAY 3: up to 25 min to hand in slip (shadowing)</b>" ==> S1
 D3 --> S1
 S1 --> S2
 S1 --> S3
 S3 -- "small job" --> S4
 S4 --> M1
 M1 -. "parts needed" .-> M2
 M2 --> M3
 M3 -- "⏱ wait for parts: not measured (Q-07)" --> M1
 M1 -- "repair finished" --> S10
 S3 -- "big job or skill missing" --> S5
 S5 --> G1
 G1 --> S6
 S6 -- "yes" --> S7
 S7 --> S8
 S6 -- "no" --> S8
 S8 -- "up to ₹25,000" --> S9
 S8 -- "₹25,000 to ₹1.5 lakh" --> DM1
 S8 -- "above ₹1.5 lakh" --> F1
 S9 --> G2
 DM1 == "<b>⏱ DELAY 2: a day or two (Farah)</b>" ==> G2
 F1 -- "⏱ not measured, Farah is usually travelling (Farah)" --> G2
 G1 -. "UNHAPPY U2: work starts with no approval recorded, 15% (Neha)" .-> G2
 G2 --> S10
 S10 --> S11
 S11 -. "UNHAPPY U3: same fault within 30 days, history not visible, 27% (Farah)" .-> D0
 G2 -. "billed later, garages bill monthly (Neha)" .-> G3
 G3 -- "60% arrive in first 5 days (Neha)" --> A1
 A1 --> A2
 A2 -- "yes" --> A3
 A2 -- "no, about 30% (Farah)" --> A4
 A4 == "<b>⏱ DELAY 1: about 9 days to clear a held invoice (Neha)</b>" ==> A5
 A5 --> S12
 S12 --> G4
 G4 -. "UNHAPPY U1: revised invoice, matched again" .-> A1
```

**Reading order**
1. The driver reports (D1 at the depot, or D2 then D3 on the road). The supervisor opens the job card (S1).
2. Small jobs go to a mechanic (S4). If parts are needed the mechanic writes a chit and walks it to the store (M2, M3), then repair continues. The supervisor checks the truck (S10).
3. Big jobs or jobs needing skills KFL lacks go to a partner garage (S5), which sends an estimate (G1). Above ₹75,000 the supervisor first gets two quotes (S7). The estimate is approved by amount: supervisor, depot manager or Farah (S8).
4. The garage does the work (G2). The supervisor checks and releases the truck (S10, S11).
5. **Invoicing is a separate cycle from release.** Garages bill monthly (Neha), so the invoice may arrive weeks after release. Accounts matches it to the approved estimate. A match is paid in Tally. A mismatch goes on hold: accounts calls the supervisor, the supervisor calls the garage, the garage sends a revised invoice, and accounts matches again (U1).
6. **Total repair time.** Over the whole repair a truck is off the road 4.5 days on average (Farah) (6 days for the Igatpuri clutch (Farah)). Delay 2 sits inside that figure, so the two must not be added together.

---

## 2. Manual steps

**Stated or observed in the case (M): 11** (minimum asked: 5)

| # | Step | Lane | Evidence |
|---|---|---|---|
| 1 | Fill defect slip | Driver | Paper form at the depot (Farah) |
| 2 | Call depot | Driver | Phone call from the road (Farah) |
| 3 | Send photos on WhatsApp | Driver | WhatsApp to the supervisor (Farah) |
| 4 | Open job card in register | Workshop supervisor | Paper register on the desk (shadowing) |
| 5 | Write expected out on whiteboard | Workshop supervisor lane (who writes it is not stated) | Handwritten dates (shadowing) |
| 6 | Write parts chit | Mechanic | Paper chit (shadowing) |
| 7 | Walk parts chit to store | Mechanic | Walked by hand (shadowing) |
| 8 | Approve estimate ₹25,000 to ₹1.5 lakh | Depot manager | Estimates seen on WhatsApp at night (Rohan) |
| 9 | Approve estimate above ₹1.5 lakh | Farah | Approved from a photo of a quote (Farah) |
| 10 | Call supervisor | Accounts | "I call the supervisor" (Neha) |
| 11 | Call garage about held invoice | Workshop supervisor | "the supervisor calls the garage" (Neha) |

**Assumed manual (M\*): 7.** The case describes no system for these (assumption). Check: shadow one garage job and one invoice.

| # | Step | Lane | Why assumed |
|---|---|---|---|
| 12 | Send mechanic | Workshop supervisor | Farah says the supervisor "sent a mechanic" but not how |
| 13 | Send truck to partner garage | Workshop supervisor | No system step described |
| 14 | Get two quotes from garages | Workshop supervisor | Rule stated (Farah); method not |
| 15 | Approve estimate up to ₹25,000 | Workshop supervisor | No recording method described; 15% of garage repairs had no approval recorded (Neha) |
| 16 | Check truck | Workshop supervisor | No system record described |
| 17 | Release truck | Workshop supervisor | Rohan defines released as signed fit to drive (Rohan); no record described |
| 18 | Match invoice to approved estimate | Accounts | Neha describes the hold rule, not how the check is done |

Garage steps (send estimate, do the work, send invoice) and Pay invoice in Tally are left unmarked on purpose: the case does not say how garages send estimates and invoices.

---

## 3. Timed waits (⏱)

| # | Wait | Length | Source | On the map |
|---|---|---|---|---|
| W1 | Held invoice until cleared (accounts, supervisor, garage, revised invoice) | About 9 days | (Neha) | Delay 1 |
| W2 | Estimate sits with the depot manager | A day or two | (Farah) | Delay 2 |
| W3 | Driver waits to hand in a defect slip | 25 minutes (one driver, one morning) | (shadowing) | Delay 3 |
| W4 | Estimate above ₹1.5 lakh waits for Farah on WhatsApp | **Not measured** (Q-03). Farah is usually travelling | (Farah) | Edge shown, not ranked |
| W5 | Mechanic waits for parts after the chit | **Not measured** (Q-07) | (shadowing) | Edge shown, not ranked |
| W6 | Whole repair, driver's report to release | 4.5 days average for a major repair; 6 days for the Igatpuri clutch | (Farah) | Total VOR (P1) |

Three measured waits on the map (W1 to W3). W4 and W5 have no length in the case, so we did not make one up.

---

## 4. Unhappy paths

| # | Unhappy path | What happens | Source |
|---|---|---|---|
| U1 | **Invoice does not match the approved estimate** | Accounts puts it on hold (zero tolerance (Neha)), calls the supervisor, the supervisor calls the garage, the garage sends a revised invoice, accounts matches again. About 9 days (Neha). About 30% of invoices (Farah). | (Farah), (Neha) |
| U2 | Work starts with no approval recorded | The garage does the repair, but nothing is on record. 15% of garage repairs (Neha). We do not know whether approval was never given or just not written down (Q-08). | (Neha) |
| U3 | Same fault returns within 30 days | The truck is released, the same fault comes back, and nobody can see the earlier job card. 27% of repairs (Farah). | (Farah) |

---

## 5. The three worst delays

**Ranking rule:** longest measured wait first. Only delays with a measured length are ranked. Five of six of us picked this same set (see `merge-log.md`, item 2).

| Rank | Delay (bold on the map) | Length | Pain point it causes |
|---|---|---|---|
| **1** | **Held invoice waits to be cleared** | **About 9 days (Neha)** | **P7, P8:** garages are paid late, and two good Nagpur garages have stopped taking KFL trucks (Farah). About 30% of invoices are held (Farah). |
| **2** | **Estimate waits with the depot manager** | **A day or two (Farah)** | **P3, P1:** slow approvals keep the truck off road, with VOR at 4.5 days against a target of under 2 days (Farah). |
| **3** | **Driver waits to hand in a defect slip** | **25 minutes, one driver (shadowing)** | **P13:** the repair starts late, and it hits the busiest time because almost half of defect slips come in from 07:00 to 10:00 (Farah). |

**Notes on the ranking**
- **By length versus by effect on VOR.** The 9-day invoice wait is the longest, but it does not keep a truck off road. Ranked by effect on Farah's top KPI (VOR), Delay 2 would come first. We rank by measured length and say so.
- **Delay 3 is weak evidence.** It is one observation on one Monday at Nashik (shadowing). The unmeasured waits W4 and W5 may be longer. Check: time-stamp four weeks of WhatsApp approvals and parts chits, and time slips at the desk from 07:00 to 10:00, then re-rank.
- **Why the total repair time (W6) is not in the top three.** It is the sum of many steps, including Delay 2. It is the number that costs the money (P1), not a single wait.

---

## 6. Gaps and open questions

| Type | Statement |
|---|---|
| Question | Which side of ₹25,000 does an estimate of exactly ₹25,000 fall on? "Up to ₹25,000" and "From ₹25,000" both include it (Farah). Q-01. |
| Question | Rohan approves everything above ₹10,000 (Rohan). The map shows Farah's policy. DEC-001 deals with the conflict. Q-02. |
| Question | Who sends the garage invoice to accounts? Farah says it "goes to accounts in Nashik" with no actor named. Owner: Farah. |
| Assumption | A garage invoice may cover several job cards, because garages bill monthly (Neha). Check with Neha. A-04. |
| Out of scope | Accident repairs go through the insurer's surveyor in a separate process that takes weeks (Farah), so they are not on this map. Q-09. |
