# C1: Bounded contexts

**Case:** FleetCare for Konkan Freight Lines (KFL). Built from `event-storming.md`. Event names and policy IDs (POL-) are from that file.
**Source tags:** (Farah) (Rohan) (Neha) (shadowing) (assumption).
A bounded context is an area of the business inside which each word has exactly one meaning.

## 1. The contexts

| Context | Owned by (role) | Key terms | Events it owns |
|---|---|---|---|
| **Workshop** (repair work on a truck) | Workshop supervisor | defect slip, breakdown, fault, job card, mechanic, parts chit, expected out date, truck released, VOR, repeat repair | Defect Slip Handed In, Breakdown Reported, Job Card Opened, Repeat Repair Found, Job Sent To Mechanic, Job Sent To Partner Garage, Parts Requested, Expected Out Date Set, Expected Out Date Missed, Repair Completed, Truck Released |
| **Estimate approval** (who may say yes to a repair cost) | Farah owns the limits; depot managers run them day to day | estimate, two quotes, approved estimate, approval limit, approver | Estimate Received, Two Quotes Obtained, Estimate Approved, Work Started Without Recorded Approval |
| **Garage invoicing and payment** | Accounts (the Accounts Executive, Neha, speaks for it) | vendor, GSTIN, garage invoice, held invoice, revised invoice, tolerance, books close on the 5th | Garage Invoice Received, Invoice Matched, Invoice Put On Hold, Revised Invoice Received, Invoice Paid, Garage Stopped Taking KFL Trucks |
| **Service planning** (routine servicing) | Workshop supervisor, for Farah's KPI | service due date, overdue for service, RTO fitness certificate | Service Became Overdue |
| **Dispatch** (outside FleetCare) | Dispatch | delivery trip, load released, job (meaning the trip) | Load Released (not modelled by us) |
| **GPS data** (outside FleetCare) | The GPS company | location, odometer reading | none we model |

Workshop, Estimate approval, Garage invoicing and payment, and Service planning are the contexts FleetCare would build in. Dispatch and GPS data are outside parties we pass information to or receive it from.

Why approval is its own context and not part of Workshop: it has its own owner (Farah's limits), its own rules (POL-4, POL-5, POL-6) and its own reader (the auditors), and the conflict over limits (H1, H2) lives there.

## 2. Context map

```mermaid
flowchart LR
 WS["Workshop<br/>(owner: workshop supervisor)"]
 AP["Estimate approval<br/>(owner: Farah, depot managers)"]
 INV["Garage invoicing and payment<br/>(owner: Accounts, runs in Tally)"]
 SVC["Service planning<br/>(owner: workshop supervisor)"]
 DSP["Dispatch<br/>(outside FleetCare)"]
 GPS["GPS data<br/>(outside FleetCare)"]

 WS -- "Estimate Received: job card, truck, amount" --> AP
 AP -- "Estimate Approved: work may start" --> WS
 AP -- "Estimate Approved: amount and approver" --> INV
 WS -- "Truck Released: job card, garage, work done" --> INV
 SVC -- "Service due notice: truck and due date, becomes a job card" --> WS
 WS -- "Truck Released: truck is fit to drive" --> DSP
 DSP -- "Is the job done? Status asked per truck" --> WS
 GPS -- "Odometer reading per truck (API not verified, R-04)" --> SVC
 INV -. "Anti-corruption layer: vendor in Tally = partner garage in Workshop (Q-10)" .-> WS
```

**Relationship types**
- Workshop and Estimate approval: partners. Each needs the other to finish its work, so they change together.
- Estimate approval to Garage invoicing: upstream/downstream. Accounts matches invoices against what approval recorded, so approval is upstream.
- Garage invoicing and Workshop: needs a translation layer, because one party has two names and two records (see word 3 below).
- Dispatch and GPS data: outside parties. FleetCare does not change how they work.

## 3. Words that change meaning between contexts

| Word | Context A and meaning | Context B and meaning | Quote that proves it |
|---|---|---|---|
| **released** | **Workshop:** the workshop has signed the truck fit to drive. | **Dispatch:** the load has been handed to the driver. | "When I say a truck is released, I mean the workshop has signed it fit to drive. When dispatch says a load is released, they mean it's been handed to the driver." (Rohan) |
| **job** | **Workshop:** a job is a repair, kept on a job card. | **Dispatch:** a job is the delivery trip. | "They mean the delivery trip. We mean the job card." (Rohan) |
| **garage / vendor** | **Workshop (Operations):** a partner garage, an outside workshop that repairs trucks. | **Garage invoicing (Accounts):** a vendor, a record in Tally with a GSTIN and bank details. The same garage can be in Tally twice. | "We call them vendors. In Tally each vendor has a GSTIN and bank details. Operations calls them garages." (Neha) |
| **breakdown** | **Drivers:** any fault at all. | **Workshop:** the truck can't move and we have to send someone out. | "Drivers say "breakdown" for everything. A broken mirror is a breakdown to them. For us, a breakdown means the truck can't move and we have to send someone out." (Rohan) |

## 4. The 150 electric trucks: new context, new terms, or neither?

Neither, for now, and the team should revisit this once we know more. An electric truck still goes through the same flow as any other truck (defect, job card, estimate, approval, invoice), so the four contexts stay as they are. What will change is the vocabulary inside Workshop, because "Battery problems are a different world" (Farah) and the case gives us no words for them yet. We also do not know whether electric repairs follow a different route, since "Nobody here knows how to maintain them yet" (Farah), so if they need their own skills, approvals or suppliers they would then earn a context of their own. Until then we add the new terms to the Workshop glossary as we learn them and track the gap in R-06.
