# B4. As-Is Process

## Current Process

```mermaid
flowchart TD

subgraph Driver
A[Submit defect slip or call depot - M]
end

subgraph Workshop Supervisor
B[Open job card - M]
C{Repair type?}
D[Approve estimate - M]
E[Check and release truck - M]
end

subgraph Mechanic
F[Repair truck]
end

subgraph Partner Garage
G[Send estimate - M]
H[Repair truck]
I[Send invoice]
end

subgraph Depot Manager
J[Approve estimate - M]
end

subgraph Farah
K[Approve estimate - M]
end

subgraph Accounts
L{Invoice matches estimate?}
M[Process payment]
N[Hold invoice]
end

A -->|25 min observed| B
B --> C
C -->|Internal| F
C -->|External| G
G -->|Up to 25k| D
G -->|25k to 1.5 lakh| J
G -->|Above 1.5 lakh| K
D --> H
J -->|1-2 days approval wait| H
K --> H
F --> E
H --> E
E -->|External repair| I
I --> L
L -->|Yes| M
L -->|No| N
N -->|9 days to clear hold| L
```

## Major Delays

| Delay | Time | Impact |
|---|---|---|
| **Estimate approval** | 1-2 days (Farah) | Increased truck downtime. |
| **Invoice on hold** | Around 9 days (Neha) | Delayed garage payments. |
| **Defect slip submission** | 25 minutes in one observed case (shadowing) | Delayed repair initiation. |

## Business Rules

- Estimates above ₹75,000 require two quotes (Farah).
- Rohan personally approves estimates above ₹10,000 (Rohan).
- The approval authority at exactly ₹25,000 needs clarification.
- Unmatched invoices are put on hold (Neha).

M = Manual activity.
