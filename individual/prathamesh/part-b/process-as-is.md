# B4 - As-is Business Process

Based on Farah's interview and the Nashik workshop observation, the current repair process mainly depends on paper registers, phone calls and WhatsApp communication.

The diagram below represents how KFL currently handles vehicle defects, repairs, estimate approvals and garage invoices.

## Current Process

```mermaid
flowchart TD

    subgraph DR["Driver"]
        D1["Identify fault"]
        D2["Fill defect slip (M)"]
        D3["Call depot / WhatsApp (M)"]
        W1["<b>⏱ Wait: 25 min observed</b><br/>(shadowing)"]
    end

    subgraph WS["Workshop Supervisor"]
        S1["Open job card (M)"]
        S2{"Repair type?"}
        S3["Get two quotes if above ₹75K (M)<br/>(Farah)"]
        S4{"Approval authority?"}
        S5["Approve estimate (M)"]
        S6["Check and release truck (M)"]
        S7["Contact garage (M)"]
    end

    subgraph ME["Mechanic"]
        M1["Write and deliver parts chit (M)"]
        M2["Repair truck"]
    end

    subgraph PG["Partner Garage"]
        G1["Send estimate (M)"]
        G2["Repair truck"]
        G3["Submit invoice"]
        G4["Revise invoice (M)"]
    end

    subgraph DM["Depot Manager"]
        W2["<b>⏱ Wait: 1–2 days</b><br/>(Farah)"]
        DM1["Approve estimate (M)"]
    end

    subgraph FH["Farah"]
        F1["Approve estimate (M)"]
    end

    subgraph AC["Accounts"]
        A1{"Invoice matches?"}
        A2["Process payment"]
        W3["<b>Hold invoice</b><br/><b>⏱ About 9 days to clear</b><br/>(Neha)"]
        A3["Call supervisor (M)"]
    end

    D1 -->|Depot| D2
    D1 -->|Road| D3
    D2 --> W1 --> S1
    D3 --> S1

    S1 --> S2

    S2 -->|Internal| M1 --> M2 --> S6
    S2 -->|External| G1 --> S3 --> S4

    S4 -->|Below ₹25K| S5
    S4 -->|Above ₹25K to ₹1.5L| W2 --> DM1
    S4 -->|Above ₹1.5L| F1

    S5 --> G2
    DM1 --> G2
    F1 --> G2

    G2 --> S6

    S6 -->|Internal repair| E1([Complete])
    S6 -->|External repair| G3

    G3 --> A1
    A1 -->|Yes| A2
    A1 -->|No| W3

    W3 --> A3 --> S7 --> G4 --> A1

    classDef delay fill:#fee2e2,stroke:#dc2626,color:#991b1b,stroke-width:2px,font-weight:bold;
    class W1,W2,W3 delay;
```


## Three Major Delays

| Delay | Duration | Pain Point |
|---|---|---|
| **Waiting to submit defect slip** | **25 minutes in one observed instance (shadowing)** | Drivers cannot report faults immediately when the supervisor is occupied. |
| **Waiting for estimate approval** | **One or two days (Farah)** | Garage repairs cannot start promptly, increasing vehicle downtime. |
| **Clearing held invoices** | **Approximately nine days (Neha)** | Garages receive late payments and accounts must repeatedly follow up. |

## Business Rules

- Workshop supervisors approve estimates up to ₹25,000 (Farah).
- Depot managers approve estimates from ₹25,000 to ₹1.5 lakh (Farah).
- Farah approves estimates above ₹1.5 lakh (Farah).
- Estimates above ₹75,000 (Farah) require two garage quotes.
- Accounts puts invoices on hold when they do not match the approved estimate (Neha).

## Conflicts and Open Questions

- Farah's approval ranges overlap at exactly ₹25,000 (Farah). The correct approving authority needs to be confirmed with her.
- Rohan personally approves every estimate above ₹10,000 (Rohan) at Nagpur. This differs from Farah's policy and needs clarification.
- Accounts follows zero tolerance (Neha), while garages expect 10% invoice tolerance (Neha).

## Process Limitations

The diagram represents the regular repair process described by Farah. The unresolved approval boundary is shown separately and does not represent an actual process step.

Accident repairs follow a separate insurer-surveyor process (Farah), which is not explained in detail in the case.

A valid RTO fitness certificate is required before a truck can legally operate (Farah), but the case does not explain when it is checked.

The nine-day invoice delay (Neha) represents the entire time required to clear a held invoice.

The detailed parts-issue and payment procedures are not specified in the case.
