# B4. As-is process: breakdown and repair at KFL

Reading guide:
- **(M)** = manual step (paper, phone, WhatsApp, register, whiteboard or walking).
- **⏱** = a wait, with its duration and source.
- **Thick arrows with bold text** = the three worst delays.
- Steps are written as verb + noun in the client's words.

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
    S2{"Small job?"}
    S3["Send mechanic (M)"]
    S4["Send job to partner garage (M)"]
    S5{"Estimate amount?"}
    SA["Approve estimate (M)"]
    SQ["Get two quotes (M)"]
    S6["Check truck (M)"]
    S7["Release truck (M)"]
    S8["Call garage about held invoice (M)"]
  end

  subgraph MEC["Mechanic"]
    M1["Write parts chit (M)"]
    M2["Walk chit to store (M)"]
    M3["Fix truck (M)"]
  end

  subgraph GAR["Partner garage"]
    G1["Send estimate"]
    G2["Do repair"]
    G3["Send invoice monthly"]
    G4["Send revised invoice"]
  end

  subgraph DM["Depot manager"]
    DM1["Approve estimate (M)"]
  end

  subgraph FAR["Farah"]
    F1["Approve estimate from WhatsApp photo (M)"]
  end

  subgraph ACC["Accounts"]
    A1["Receive garage invoice"]
    A2["Match invoice to approved estimate"]
    A3{"Invoice matches?"}
    A4["Pay garage invoice in Tally"]
    A5["Put invoice on hold"]
    A6["Call supervisor (M)"]
  end

  D0 -- "at depot" --> D1
  D0 -- "on the road" --> D2
  D0 -- "on the road" --> D3
  D1 -- "⏱ up to 25 min (shadowing)" --> S1
  D2 --> S1
  D3 --> S1
  S1 --> S2

  S2 -- "yes, small" --> S3
  S3 --> M1
  M1 --> M2
  M2 --> M3
  M3 --> S6

  S2 -- "no, big or no skill" --> S4
  S4 --> G1
  G1 --> S5
  S5 -- "up to ₹25,000" --> SA
  S5 -- "₹25,000 to ₹75,000" --> DM1
  S5 -- "above ₹75,000" --> SQ
  SQ -- "up to ₹1.5 lakh" --> DM1
  SQ -- "above ₹1.5 lakh" --> F1
  SA --> G2
  DM1 == "<b>⏱ DELAY 3: estimate sits 1 to 2 days (Farah)</b>" ==> G2
  F1 -- "⏱ wait not stated: Farah is travelling (Farah)" --> G2

  G2 == "<b>⏱ DELAY 2: truck off road 4.5 days on average (Farah)</b>" ==> S6
  S6 --> S7

  S7 --> G3
  G3 -- "garages bill monthly (Neha)" --> A1
  A1 --> A2
  A2 --> A3
  A3 -- "yes" --> A4
  A3 -- "no, about 30% (Farah)" --> A5
  A5 --> A6
  A6 --> S8
  S8 --> G4
  G4 == "<b>⏱ DELAY 1: about 9 days to clear a held invoice (Neha)</b>" ==> A2
```

## Manual steps (13)

Fill defect slip, Call depot, Send photos on WhatsApp, Open job card in register, Send mechanic, Write parts chit, Walk chit to store, Fix truck, Get two quotes, Approve estimate (depot manager), Approve estimate from WhatsApp photo (Farah), Check truck and Release truck, Call supervisor and Call garage about held invoice.

Sources for manual: paper defect slip, calls and WhatsApp photos, register, parts chit and approval from a photo (Farah, shadowing, Rohan).

## Timed waits (4)

| ⏱ Wait | Duration | Source |
|---|---|---|
| Driver waits to hand in a defect slip | 25 minutes (shadowing) | (shadowing) |
| Estimate sits with depot manager | A day or two (Farah) | (Farah) |
| Truck is off road for a major repair (VOR) | 4.5 days on average (Farah) | (Farah) |
| Held invoice waits to be cleared | About nine days (Neha) | (Neha) |

## Unhappy path

**Invoice does not match the approved estimate.** About 30% of garage invoices (Farah) go this way. Accounts puts the invoice on hold, calls the supervisor, the supervisor calls the garage and the garage sends a revised invoice (Neha). The loop returns to matching. This is the cause of "Invoice Put On Hold".

## The three worst delays and the pain each causes

| Rank | Delay | Duration | Business pain it causes |
|---|---|---|---|
| **1** | **Held invoice waits to be cleared (Accounts, supervisor, garage)** | **About 9 days (Neha)** | **Garages are paid late, and two good garages in Nagpur have stopped taking KFL trucks (Farah).** Accounts and supervisors also lose time on chasing calls (Neha). Fewer garages means fewer places to send a truck, which can lengthen VOR. |
| **2** | **Truck off road from breakdown to release** | **4.5 days on average (Farah)** | **Lost revenue:** about 260 repairs a month (Farah) × 4.5 days = 1,170 truck-days (calculation), × ₹18,000 (Farah) = about ₹2.1 crore a month (calculation). In Farah's clutch example, the truck was off six days and KFL paid another transporter ₹42,000 (Farah). |
| **3** | **Estimate waits for approval by the depot manager** | **A day or two (Farah)** | **The truck sits idle, which adds to VOR, and approvals move to WhatsApp (Rohan).** Farah approves some from "a photo of a quote" (Farah), and 15% of repairs had no approval recorded before work (Neha). That is an audit problem. |

*Note:* Delay 3 happens inside the 4.5 days of Delay 2, so they must not be added together. I ranked by length, and the 25-minute driver wait (shadowing) is real but too small to be a top-three delay. Delay 2 is the sum of many steps, which is why it is the biggest source of pain in money terms.

## Gaps and open questions

- How long Farah takes to approve a big estimate from WhatsApp is not stated (Farah says only that she is usually travelling), so I have not given a duration.
- Whether the amount limits are inclusive at ₹25,000, ₹75,000 and ₹1.5 lakh is unclear ("up to" and "from" both appear at ₹25,000 (Farah)). I have drawn the arrows with the case's own words and not decided.
- How garages send estimates and invoices (paper, email, PDF) is not stated, so I did not mark those steps (M). Accounts' matching step is also not marked (M) because the case does not say how it is done.
- Other manual items seen at Nashik but not drawn to keep the picture readable: writing "expected out" dates on the whiteboard and answering dispatch calls (shadowing, Rohan).
