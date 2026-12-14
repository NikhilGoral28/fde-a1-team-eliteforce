# B4 – Current Process (As-Is)

The diagram shows the normal repair path and one invoice-mismatch path. **(M)** means the step is manual. ⏱ marks a wait supported by a case figure. The three **bold delays** are the most damaging because they keep trucks off the road, delay repair decisions or delay garage payment.

```mermaid
flowchart LR

subgraph Driver
  D1["Fill defect slip (M)"]
  D2["Call depot / send WhatsApp photo (M)"]
end

subgraph "Workshop supervisor"
  S1["Open job card in register (M)"]
  S2["Inspect truck (M)"]
  S3["Choose internal mechanic or partner garage (M)"]
  S4["Check completed repair and release truck (M)"]
  S5["Send invoice query to garage (M)"]
end

subgraph Mechanic
  M1["Repair truck (M)"]
  M2["Write parts chit and take it to store (M)"]
end

subgraph "Partner garage"
  G1["Prepare estimate (M)"]
  G2["Repair truck (M)"]
  G3["Send invoice (M)"]
  G4["Send revised invoice (M)"]
end

subgraph "Depot manager"
  DM1["Review estimate (M)"]
  DM2["Approve or reject estimate (M)"]
end

subgraph Farah
  F1["Review high-value estimate (M)"]
  F2["Approve or reject estimate (M)"]
end

subgraph Accounts
  A1["Receive garage invoice (M)"]
  A2["Compare invoice with approved estimate (M)"]
  A3["Hold mismatched invoice (M)"]
  A4["Process matching invoice for payment (M)"]
end

D1 -->|"⏱ 25 min wait (shadowing)"| S1
D2 --> S1
S1 --> S2 --> S3
S3 -->|"Internal repair"| M1
M1 --> M2 --> S4
S3 -->|"External repair"| G1
G1 -->|"⏱ **1–2 days approval wait** (Farah interview)"| DM1
DM1 --> DM2
DM2 -->|"Within manager limit"| G2
DM2 -->|"Above manager limit"| F1
F1 --> F2 --> G2
G2 --> S4
S4 --> G3
G3 --> A1 --> A2
A2 -->|"Matches estimate"| A4
A2 -->|"Does not match: unhappy path"| A3
A3 -->|"⏱ **About 9 days to clear a held invoice** (Neha interview)"| S5
S5 --> G4 --> A2
```

## Manual steps shown

- Driver fills a paper defect slip or calls/sends a WhatsApp photo.
- Supervisor opens a job card in a register.
- Supervisor inspects the truck and chooses who will repair it.
- Mechanic writes a parts chit and carries it to the store.
- Garage prepares and sends an estimate.
- Manager or Farah reviews and approves/rejects the estimate.
- Mechanic or garage carries out the repair.
- Supervisor checks the repair and releases the truck.
- Accounts compares the invoice with the approved estimate and may hold it.
- Supervisor contacts the garage and the garage sends a revised invoice.

## Three worst delays and their pain points

1. **25-minute defect-slip wait** – one driver waited this long while the supervisor was on a garage call. This delays reporting and job-card creation. Source: Nashik workshop shadowing.
2. **1–2-day approval wait** – estimates can sit with depot managers. This extends repair time and increases vehicle downtime. Source: Farah interview.
3. **About 9 days to clear a held invoice** – a mismatch leads to calls and a revised invoice. This delays garage payment and damages garage relationships. Source: Neha interview.

A separate VOR measure is also important: major repairs average **4.5 days off the road** today. That is the total repair downtime measure, not an additional wait to add to the three process waits above. Source: Farah interview.

## Important process differences to confirm

- Rohan says Nagpur approvals above ₹10,000 come to him, which differs from Farah's general approval policy.
- Accident repairs follow a separate insurer-surveyor process and should not be forced into this normal repair flow.
- “Truck released” means the workshop has confirmed the vehicle is fit to drive. It does not mean a dispatch load or delivery trip has been released.
