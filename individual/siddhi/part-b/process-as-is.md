# Part B4: As-is process (how the work happens today)

**Student: Siddhi Patil**  |  **Case:** FleetCare for Konkan Freight Lines (KFL)

> **Source tags:** (Farah) (Rohan) (Neha) = interview · (shadowing) = Nashik shadowing note · (calculation) · (assumption) · (case fact sheet).
>
> **Map legend**
> - **(M)** = manual step that the case states or shows: paper, phone, WhatsApp or whiteboard, with no system.
> - **(M\*)** = manual step that I **assume** is manual, because the case describes no system for it (assumption). The only systems named in the case are Tally, the GPS company's data and Excel sheets for service dates (Farah).
> - **No marker** = work done by a mechanic, a garage or in Tally, where "manual" is not the point.
> - **⏱** = a wait, with its length and source. Red thick boxes and **bold** edge labels mark the three worst delays.
> - All steps are verb + noun in the client's words.

---

## 1. Swimlane map

```mermaid
flowchart LR
 subgraph DRV["Driver"]
  D1["Fill defect slip (M)"]
  D2["Call depot (M)"]
  D3["Send photos on WhatsApp (M)"]
 end

 subgraph SUP["Workshop supervisor"]
  S1["Open job card in register (M)"]
  S2["Write expected out on whiteboard (M)"]
  S3{"Small job, or big / skill missing?"}
  S4["Send mechanic (M*)"]
  S5["Send truck to partner garage (M*)"]
  S6{"Estimate above ₹75,000?"}
  S7["Get two quotes from garages (M*)"]
  S8{"Estimate amount?"}
  S9["Approve estimate up to ₹25,000 (M*)"]
  S10["Check truck (M*)"]
  S11["Release truck (M*)"]
  S12["Call garage about invoice (M)"]
 end

 subgraph MEC["Mechanic"]
  M1["Fix small job"]
  M2["Write parts chit (M)"]
  M3["Walk parts chit to store (M)"]
  M4["Receive parts from store (M*)"]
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

 D1 -- "<b>⏱ DELAY 3: 25 min to hand in slip (shadowing)</b>" --> S1
 D2 --> D3
 D3 -- "on the road" --> S1
 S1 --> S2
 S1 --> S3
 S3 -- "small job" --> S4
 S4 --> M1
 M1 -. "parts needed" .-> M2
 M2 --> M3
 M3 -- "⏱ wait for parts: not measured (open question)" --> M4
 M4 -- "parts received, repair continues" --> M1
 M1 -- "repair finished" --> S10
 S3 -- "big or skill missing" --> S5
 S5 --> G1
 G1 --> S6
 S6 -- "yes" --> S7
 S7 --> S8
 S6 -- "no" --> S8
 S8 -- "up to ₹25,000" --> S9
 S8 -- "₹25,000 to ₹1.5 lakh" --> DM1
 S8 -- "above ₹1.5 lakh" --> F1
 S9 --> G2
 DM1 -- "<b>⏱ DELAY 2: 1 to 2 days (Farah)</b>" --> G2
 F1 -- "⏱ not measured (open question); Farah is usually travelling" --> G2
 G2 --> S10
 S10 --> S11
 S11 -. "same fault again within 30 days, history not visible: 27% (Farah)" .-> D1
 G2 -. "work done; billed later, garages bill monthly (Neha)" .-> G3
 G3 -- "60% arrive in first 5 days of month (Neha)" --> A1
 A1 --> A2
 A2 -- "yes" --> A3
 A2 -- "no: about 30% (Farah)" --> A4
 A4 -- "<b>⏱ DELAY 1: about 9 days to clear a held invoice (Neha)</b>" --> A5
 A5 --> S12
 S12 --> G4
 G4 -- "revised invoice" --> A1

 classDef worst fill:#fdd,stroke:#c00,stroke-width:3px;
 class D1,DM1,A4 worst;
```

**Reading order:**
1. The driver reports (D1, or D2 then D3). The supervisor opens the job card (S1).
2. Small jobs go to a mechanic (S4). If parts are needed, the mechanic writes a chit, walks it to the store, **receives the parts and returns to the repair** (M2 → M3 → M4 → M1). The repair then finishes and the supervisor checks the truck (S10).
3. Big jobs and jobs needing skills KFL lacks go to a partner garage (S5), which sends an estimate. It is approved by amount (S8): supervisor, depot manager or Farah.
4. The garage does the work (G2). The supervisor checks the truck and releases it (S10, S11).
5. **Invoicing is a separate cycle from truck release.** The truck is released when the work is done, but garages bill monthly (Neha), so the invoice (G3) arrives later, possibly weeks after the release, and may cover several jobs (assumption: not stated). The dotted line from G2 to G3 shows "billed later", not "released then invoiced".
6. Accounts matches each invoice to the approved estimate. A match is paid in Tally. A mismatch goes on hold: accounts calls the supervisor, the supervisor calls the garage, the garage sends a revised invoice, and accounts matches again (the unhappy path).

---

## 2. Manual steps

**Manual steps stated or observed in the case (M): 11** (the minimum is 5).

| # | Step | Lane | Evidence |
|---|---|---|---|
| 1 | Fill defect slip | Driver | Paper form (Farah) |
| 2 | Call depot | Driver | Phone call from the road (Farah) |
| 3 | Send photos on WhatsApp | Driver | WhatsApp to the supervisor (Farah) |
| 4 | Open job card in register | Workshop supervisor | Paper register on the desk (shadowing) |
| 5 | Write expected out on whiteboard | Workshop supervisor lane (who writes it is not stated) | Handwritten dates (shadowing) |
| 6 | Write parts chit | Mechanic | Paper chit (shadowing) |
| 7 | Walk parts chit to store | Mechanic | Walked by hand (shadowing) |
| 8 | Approve estimate ₹25,000 to ₹1.5 lakh | Depot manager | Estimates seen "on WhatsApp at night" (Rohan) |
| 9 | Approve estimate above ₹1.5 lakh | Farah | "from a photo of a quote" (Farah) |
| 10 | Call supervisor | Accounts | "I call the supervisor" (Neha) |
| 11 | Call garage about invoice | Workshop supervisor | "the supervisor calls the garage" (Neha) |

**Steps I assume are manual (M\*): 8.** The case describes no system for them (assumption). Check: shadow a supervisor through one garage job and an accounts person through one invoice.

| # | Step | Lane | Why assumed |
|---|---|---|---|
| 12 | Send mechanic | Workshop supervisor | Farah says the supervisor "sent a mechanic" but not how |
| 13 | Send truck to partner garage | Workshop supervisor | No system step described |
| 14 | Get two quotes from garages | Workshop supervisor | Rule stated (Farah); the method is not |
| 15 | Approve estimate up to ₹25,000 | Workshop supervisor | No recording method described; audit found no approval recorded for 15% of garage repairs (Neha) |
| 16 | Check truck | Workshop supervisor | No system record described |
| 17 | Release truck | Workshop supervisor | Rohan defines "released" as the workshop having signed the truck fit to drive; no system record described |
| 18 | Receive parts from store | Mechanic | Implied by the parts chit (shadowing); the case does not describe the hand-over |
| 19 | Match invoice to approved estimate | Accounts | Neha describes the hold rule, not the checking method; Tally is the only system named |

---

## 3. Timed waits (⏱)

| # | Wait | Length | Source | In the map |
|---|---|---|---|---|
| W1 | Held invoice until cleared (accounts → supervisor → garage → revised invoice) | About 9 days | (Neha) | Delay 1 |
| W2 | Estimate sits with the depot manager | 1 to 2 days ("a day or two") | (Farah) | Delay 2 |
| W3 | Driver waits to hand in a defect slip | 25 minutes (one driver observed) | (shadowing) | Delay 3 |
| W4 | Estimate above ₹1.5 lakh waits for Farah on WhatsApp | **Not measured** (open question). Farah says she is "usually travelling" | (Farah) | Edge shown, not ranked |
| W5 | Mechanic waits for parts after the parts chit | **Not measured** (open question) | (shadowing: the chit is walked to the store) | Edge shown, not ranked |
| W6 | Whole repair, from the driver's call to release | 4.5 days average for a major repair; 6 days for the Igatpuri clutch case | (Farah) | Total VOR |

Three timed waits are measured (W1, W2, W3), and W6 gives the total. W4 and W5 have no measured length, so I flagged them as open questions and did not invent numbers.

---

## 4. Unhappy paths

| # | Unhappy path | What happens | Source |
|---|---|---|---|
| U1 | **Invoice does not match the approved estimate** | Accounts puts the invoice on hold (zero tolerance, Neha) → calls the supervisor → the supervisor calls the garage → the garage sends a revised invoice → accounts matches again. About 9 days (Neha). About 30% of invoices (Farah). | Neha, Farah |
| U2 | **Same fault returns within 30 days** | The truck is released, then the same fault returns. Nobody can see the earlier job card, so it is repaired again from scratch. 27% of repairs (Farah). | Farah |
| U3 | No approval is recorded before work starts | 15% of garage repairs had no recorded approval (Neha). I do not know whether the approval was never given or just not written down (open question). | Neha |

---

## 5. The three worst delays

**Ranking rule (reviewed):** I rank by **measured length**, longest first, and only rank a delay if the case gives a measurement. Delays with no measurement are shown on the map but not ranked, so no ranking rests on a made-up number.

| Rank | Delay (bold on the map) | Length | Pain point it causes |
|---|---|---|---|
| **1** | **Held invoice waits to be cleared** | **About 9 days (Neha)** | **Garages paid late, and two good Nagpur garages have stopped taking KFL trucks (Farah).** Also a mismatch rate of about 30% (Farah). |
| **2** | **Estimate waits with the depot manager** | **1 to 2 days (Farah)** | **Slow approvals, which keep trucks off road longer: VOR of 4.5 days against a target of under 2 days (Farah).** |
| **3** | **Driver waits to hand in a defect slip** | **25 minutes, one driver observed (shadowing)** | **Drivers queue at a busy supervisor's desk: the supervisor was on the phone with a garage (shadowing). The observation fell in the 07:00–10:00 window, when almost half of defect slips arrive (Farah), so the first report reaches the job card late.** |

**Review of the ranking:**
- **Rank 1 versus VOR.** The 9-day invoice wait is the longest measured wait, but it does **not** keep a truck off the road. If I ranked by effect on Farah's top KPI (VOR), the depot-manager wait (Delay 2) would come first. I kept the ranking by measured length and say so here.
- **Rank 3 is weak evidence.** It is a single observation on one Monday morning (shadowing). The unmeasured waits in W4 (Farah's approvals) and W5 (waiting for parts) may well be longer, and the real third-worst delay may be one of those. I did not rank them because I would have to guess a number (assumption).
- **Check:** time-stamp 4 weeks of WhatsApp approvals and parts chits, and time slips at the supervisor's desk in the 07:00–10:00 rush. Then re-rank.

---

## 6. Facts, assumptions, risks, open questions

| Type | Statement |
|---|---|
| **Fact** | The step sequence and approval bands come from Farah's walk-through. Waits W1, W2, W3 and W6 are from the interviews and shadowing. |
| **Fact** | Garages bill monthly, and about 60% of garage invoices arrive in the first 5 days of the month (Neha). Invoicing is therefore separate from truck release. |
| **Assumption** | The 8 steps marked (M\*) are manual. Check: shadow one garage job and one invoice. |
| **Assumption** | A garage invoice may cover several jobs, so one invoice is not necessarily one job card. Check with Neha. |
| **Assumption** | The two-quote rule is applied after the first estimate arrives. The case does not say when. |
| **Assumption** | "Receive parts from store" follows the chit and the repair then continues. The case shows the chit being walked to the store, not what happens next. |
| **Risk** | Invoices pile up around the 5th, when the books close (Neha). Held invoices in that week land on accounts and supervisors together. |
| **Question** | Who sends the garage invoice to accounts? Farah says it "goes to accounts in Nashik" with no actor named. Owner: Farah. |
| **Question** | How long does a garage take to do the work, and how long do trucks wait for parts? Not measured in the case. Owner: workshop supervisors. |
| **Question** | Who writes the whiteboard dates, and who signs a truck fit when the supervisor is away? Owner: Farah. |
