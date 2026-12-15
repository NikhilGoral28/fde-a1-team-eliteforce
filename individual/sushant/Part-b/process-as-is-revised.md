# B4: As-Is Process
## FleetCare for Konkan Freight Lines

How the repair work happens today, from the moment a driver notices a problem to the garage being paid.

**Legend:** (M) = manual step. ⏱ = a timed wait, with the source of the figure on the arrow. Dotted arrow = unhappy path. Tags follow section 4.3.

## 1. Process map

```mermaid
flowchart LR
  subgraph L1["Driver"]
    D1["Fill defect slip (M)"]
    D2["Call depot or send photos on WhatsApp (M)"]
  end
  subgraph L2["Workshop supervisor"]
    S1["Open job card in register (M)"]
    S2["Write expected out date on whiteboard (M)"]
    S3{"In-house skill / small repair?"}
    S4{"Estimate above ₹75,000?"}
    S5["Obtain two garage quotes (M)"]
    S6{"Estimate amount / approver?"}
    S7["Approve up to ₹25,000 (M)"]
    S8["Check truck and release it (M)"]
    S9["Call garage about held invoice (M)"]
  end
  subgraph L3["Mechanic"]
    M1["Write parts chit (M)"]
    M2["Walk parts chit to store (M)"]
    M3["Fix truck"]
  end
  subgraph L4["Partner garage"]
    G1["Send estimate"]
    G2["Do repair"]
    G3["Send invoice"]
    G4["Send revised invoice"]
  end
  subgraph L5["Depot manager"]
    DM1["Approve estimate ₹25,000 to ₹1.5 lakh (M)"]
  end
  subgraph L6["Farah"]
    F1["Approve estimate above ₹1.5 lakh on WhatsApp (M)"]
  end
  subgraph L7["Accounts"]
    A1["Check invoice against approved estimate (M)"]
    A2["Put invoice on hold (M)"]
    A3["Call supervisor (M)"]
    A4["Pay garage invoice"]
  end

  D1 -->|"<b>⏱ up to 25 min (shadowing)</b>"| S1
  D2 --> S1
  S1 --> S2
  S1 --> S3
  S3 -->|"yes"| M1
  M1 --> M2
  M2 --> M3
  M3 --> S8
  S3 -->|"no: big job / no skill"| G1
  G1 --> S4
  S4 -->|"yes"| S5
  S5 --> S6
  S4 -->|"no"| S6
  S6 -->|"up to ₹25,000"| S7
  S6 -->|"<b>⏱ ₹25,000 to ₹1.5 lakh: a day or two (Farah)</b>"| DM1
  S6 -->|"above ₹1.5 lakh: Farah travelling (Farah)"| F1
  S7 --> G2
  DM1 --> G2
  F1 --> G2
  G1 -.->|"UNHAPPY: work starts with no approval recorded, 15% of garage repairs (Neha)"| G2
  G2 --> S8
  S8 --> G3
  G3 -->|"garages bill monthly; 60% arrive in first 5 days (Neha)"| A1
  A1 -->|"matches"| A4
  A1 -.->|"<b>UNHAPPY: mismatch, about 30% (Farah)</b>"| A2
  A2 --> A3
  A3 --> S9
  S9 --> G4
  G4 -->|"<b>⏱ about 9 days to clear (Neha)</b>"| A1
```

## 2. Manual steps (M): 10 marked

| # | Lane | Step | Source |
|---|---|---|---|
| 1 | Driver | Fill defect slip | "At the depot the driver fills a defect slip, on paper." (Farah) |
| 2 | Driver | Call depot or send photos on WhatsApp | "On the road they call the depot, or send photos on WhatsApp to the supervisor." (Farah) |
| 3 | Workshop supervisor | Open job card in register | "The supervisor keeps a paper register of job cards on the desk." (shadowing) |
| 4 | Workshop supervisor | Write expected out date on whiteboard | Handwritten "expected out" dates (shadowing) |
| 5 | Mechanic | Write parts chit | Mechanics write the parts they need on a "parts chit" (shadowing) |
| 6 | Mechanic | Walk parts chit to store | They "walk it to the store" (shadowing) |
| 7 | Depot manager | Approve estimate from ₹25,000 to ₹1.5 lakh | Rohan sees estimates "on WhatsApp at night" (Rohan) |
| 8 | Farah | Approve estimate above ₹1.5 lakh on WhatsApp | "I approve some of them from a photo of a quote." (Farah) |
| 9 | Accounts | Call supervisor | "I call the supervisor" (Neha) |
| 10 | Workshop supervisor | Call garage about held invoice | "the supervisor calls the garage" (Neha) |

## 3. Timed waits (⏱): 3 on the map, all with a source

| # | Where | Wait | Source |
|---|---|---|---|
| 1 | Driver hands in defect slip | Up to 25 minutes | (shadowing) |
| 2 | Estimate sits with depot manager | A day or two | (Farah) |
| 3 | Held invoice clears | About 9 days | (Neha) |

Over the whole repair, a truck is off the road 4.5 days on average (Farah). The waits above are parts of that time or of the payment delay that follows it.

**Delays with no figure in the case.** I did not give these a duration: Farah approving on WhatsApp while travelling (Farah), Rohan seeing estimates at night (Rohan), the walk to the parts store (shadowing), and trucks past their "expected out" date, 3 of them on the Nashik morning (shadowing).

## 4. Unhappy paths

| # | Unhappy path | What happens | Source |
|---|---|---|---|
| U1 | Invoice does not match the approved estimate | Accounts puts it on hold. Accounts calls the supervisor, the supervisor calls the garage, and the garage sends a revised invoice. It takes about 9 days to clear. | (Farah), (Neha) |
| U2 | Work starts with no approval recorded | The garage does the repair, but no approval is on record. | (Neha) |

## 5. The three worst delays

I ranked the delays that have a sourced duration, longest first.

1. **Held invoice takes about 9 days to clear (Neha).**
   - **Pain point it causes:** garages are paid late, and "two good garages in Nagpur have stopped taking our trucks." (Farah)
   - **Calculation:** 60% of invoices arrive in the first 5 days of the month (Neha) and the books close on the 5th (Neha). A held invoice that arrives on day 1 to 5 cannot clear before the close, even at best (day 1 + 9 days = day 10) (calculation).
2. **Estimate waits "a day or two" with the depot manager (Farah).**
   - **Pain point it causes:** trucks stay off the road, with VOR at 4.5 days against a target of under 2 days (Farah).
3. **Driver waits up to 25 minutes to hand in a defect slip (shadowing).**
   - **Pain point it causes:** the repair starts late. It also hits the busiest time, because almost half the defect slips come in from 7 to 10 (Farah).

## 6. Assumptions and open questions

| Type | Statement |
|---|---|
| Assumption | The garage sends the invoice to accounts. Farah says only "the garage invoice goes to accounts in Nashik" and Neha says garages bill monthly. Check with Neha. |
| Open question | The ₹25,000 boundary overlaps: Farah says supervisors approve "up to ₹25,000" and managers approve "from ₹25,000". Confirm who approves an estimate of exactly ₹25,000. |
| Open question | At Nagpur, Rohan approves everything above ₹10,000 (Rohan). The map shows Farah's policy, and DEC-001 in Part C deals with the conflict. |
| Out of scope | Accident repairs go through the insurer's surveyor in a separate process that takes weeks (Farah), so they are not on this map. |
