# C2: Glossary (corrected)

**Case:** FleetCare for Konkan Freight Lines (KFL). Used by every user story (C4): a story's roles and terms must come from this file.
Meanings are in the client's words. Every quote is word for word from the case pack, one quote per term.
**Checked by:** a teammate (not the writer) must check each quote against the case pack. The column shows **pending** until that is done. Writer: Glossary lead.

## 1. Terms

| Term | Meaning (client's words) | Context | Example | Avoid | Source quote | Checked by |
|---|---|---|---|---|---|---|
| **job card** | The workshop's record of one repair job, kept by the workshop supervisor in a register. | Workshop | The supervisor opens a job card for the Igatpuri clutch. | work order, ticket, job | "The workshop supervisor opens a job card in the register." (Farah) | pending |
| **defect slip** | The paper form a driver fills in at the depot to report a problem. | Workshop | One driver waited 25 minutes to hand in a defect slip at Nashik. | complaint, ticket, digital form | "At the depot the driver fills a defect slip, on paper." (Farah) | pending |
| **fault** | The problem on a truck that needs fixing. Small or big. | Workshop | A clutch fault; a broken mirror. | issue, bug, defect (on its own) | "Twenty-seven percent of repairs are repeat repairs: same fault, same truck, within 30 days." (Farah) | pending |
| **breakdown** | The truck can't move and we have to send someone out. | Workshop | A truck stops near Igatpuri with a pharma load. | any fault, mirror problem | "For us, a breakdown means the truck can't move and we have to send someone out." (Rohan) | pending |
| **VOR** | Vehicle off road: a truck that can't work because it is being repaired. Counted in days for a major repair. | Workshop, fleet operations | The Igatpuri truck was off road six days. | downtime, Vehicle Out of Revenue | "We call it VOR, vehicle off road." (Farah) | pending |
| **repeat repair** | The same fault on the same truck within 30 days of a repair. | Workshop | The clutch repaired at an outside garage three weeks earlier. | rework, recurring fault | "Twenty-seven percent of repairs are repeat repairs: same fault, same truck, within 30 days." (Farah) | pending |
| **truck released** | The workshop has signed the truck fit to drive. | Workshop | The supervisor checks the truck, then releases it. | dispatched, handed over, load released | "When I say a truck is released, I mean the workshop has signed it fit to drive." (Rohan) | pending |
| **load released** | Dispatch has handed the load to the driver. Not the same as a truck released. | Dispatch | Dispatch releases the load after the truck is fit. | truck released | "When dispatch says a load is released, they mean it's been handed to the driver." (Rohan) | pending |
| **delivery trip** | What dispatch means when it asks "is the job done?" | Dispatch | A trip to Raipur with an FMCG load. | job, job card | "They mean the delivery trip. We mean the job card." (Rohan) | pending |
| **partner garage** | An outside workshop that repairs KFL trucks, about 25 across the three depots. | Workshop, estimate approval | A Nagpur garage that has stopped taking KFL trucks. | vendor (in workshop talk), supplier | "About 25 partner garages across the three depots." (Farah) | pending |
| **vendor** | The same outside garage, as Accounts keeps it in Tally, with a GSTIN and bank details. | Garage invoicing and payment | The same garage appears twice in Tally. | garage (in accounts talk) | "We call them vendors. In Tally each vendor has a GSTIN and bank details." (Neha) | pending |
| **estimate** | What the partner garage sends before it does the work. Someone approves it. | Estimate approval | A garage sends an estimate for a clutch job. | quotation | "The garage sends an estimate, someone approves it, the garage does the work, the supervisor checks the truck and releases it." (Farah) | pending |
| **two quotes** | Quotes from two garages, needed for an estimate above ₹75,000. | Estimate approval | A ₹90,000 estimate needs two garage quotes. | competitive bid, RFQ | "Anything above ₹75,000, the supervisor must get two quotes from garages." (Farah) | pending |
| **approved estimate** | An estimate a supervisor, depot manager or Farah has said yes to, by amount: up to ₹25,000, ₹25,000 to ₹1.5 lakh, above ₹1.5 lakh. | Estimate approval | The depot manager approves a ₹60,000 estimate. | sanction, PO | "Up to ₹25,000, the workshop supervisor. From ₹25,000 to ₹1.5 lakh, the depot manager. Above ₹1.5 lakh, me." (Farah) | pending |
| **garage invoice** | The bill a garage sends after the work. Garages send theirs monthly. | Garage invoicing and payment | About 60% arrive in the first five days of the month. | bill, receipt | "About 60% of garage invoices arrive in the first five days of the month, because garages bill monthly." (Neha) | pending |
| **held invoice** | A garage invoice that does not match the approved estimate. It takes about nine days to clear. | Garage invoicing and payment | An invoice with extra parts goes on hold. | rejected invoice, disputed invoice | "An invoice goes on hold if it doesn't match the approved estimate." (Neha) | pending |
| **service due date** | The date a truck is due for routine service. Tracked in Excel at each depot today. | Service planning | 35% of trucks were overdue last month. | PM, maintenance schedule | "Service due dates are tracked in an Excel sheet at each depot." (Farah) | pending |
| **RTO fitness certificate** | A government certificate that a truck is safe to drive. | Service planning | A truck without a valid one can't legally run. | permit, licence | "RTO fitness certificates: a truck without a valid one can't legally run." (Farah) | pending |
| **monsoon** | June to September, when KFL gets about 50% more job cards. No changes except fixes from 15 June to 30 September. | All | Supervisors must be using the system by 1 June. | rainy season, peak (on its own) | "Monsoon. From June to September we get about 50% more job cards." (Farah) | pending |

**Term count:** 19.

## 2. Roles (for user stories)

Stories use these role names only.

| Role | Meaning (client's words) | Context | Avoid | Source quote | Checked by |
|---|---|---|---|---|---|
| **driver** | Fills a defect slip at the depot, or calls or sends photos on the road. 520, including relief drivers. | Workshop | operator, user | "On the road they call the depot, or send photos on WhatsApp to the supervisor." (Farah) | pending |
| **workshop supervisor** | Opens the job card, approves up to ₹25,000, checks the truck and releases it. Three per depot. | Workshop | maintenance manager, technician | "The workshop supervisor opens a job card in the register." (Farah) | pending |
| **mechanic** | KFL's own mechanic, who fixes small jobs. 40 of them. | Workshop | technician, engineer | "If it's small, our own mechanics fix it." (Farah) | pending |
| **depot manager** | Approves estimates from ₹25,000 to ₹1.5 lakh. Three of them. | Estimate approval | site manager | "From ₹25,000 to ₹1.5 lakh, the depot manager." (Farah) | pending |
| **Farah** (Head of Fleet Operations) | Approves estimates above ₹1.5 lakh and sets the KPIs. | Estimate approval | PM, project manager | "Above ₹1.5 lakh, me." (Farah) | pending |
| **accounts** | Matches garage invoices to approved estimates and pays them. Six people. | Garage invoicing and payment | finance team | "Accounts says about 30% of garage invoices don't match the approved estimate: extra parts, different labour." (Farah) | pending |
| **internal auditor** | Wants to see who approved every rupee. Two people. | Estimate approval | compliance officer | "And the auditors want to see who approved every rupee." (Farah) | pending |
| **dispatch** | Hands loads to drivers and keeps calling supervisors to ask if the job is done. | Dispatch | logistics | "Dispatch keeps calling my supervisors to ask" (Rohan) | pending |

**Role count:** 8. Partner garages use the term **partner garage** from section 1.
