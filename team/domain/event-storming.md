# C1: Event storming

**Case:** FleetCare for Konkan Freight Lines (KFL). Built from the merged discovery files in `team/discovery/` (pain points P1 to P18 in `interview-notes.md`, open items R-, A-, Q- in `open-questions.md`).
**Source tags:** (Farah) (Rohan) (Neha) (shadowing) (assumption). Events are in the past tense and in KFL's words: job card, defect slip, partner garage, VOR, released.
**Failure events** are marked **⚠**. Hot spots (H1 to H11) are listed in section 3.

Where the case does not say who does a step, the actor is shown as "(not stated)" and the step is tagged (assumption), not guessed.

## 1. The event storm, in order

| # | Actor | Command | Event | Policy triggered | Hot spot |
|---|---|---|---|---|---|
| 1 | Driver | Report defect (fill defect slip at the depot) | Defect Slip Handed In | | H4 driver waits at the desk (shadowing) |
| 2 | Driver | Report breakdown (call depot or send photos on WhatsApp) | Breakdown Reported | POL-1 | H5 no network; H6 "breakdown" means two things |
| 3 | Workshop supervisor | Open job card | Job Card Opened | POL-2 | H7 history not visible |
| 4 | (not stated) | Compare with earlier job cards | ⚠ Repeat Repair Found | POL-2 | H7 |
| 5 | Workshop supervisor | Send job to mechanic | Job Sent To Mechanic | POL-3 | |
| 6 | Workshop supervisor | Send job to partner garage | Job Sent To Partner Garage | POL-3 | |
| 7 | Mechanic | Write parts chit | Parts Requested | | H11 parts wait not measured |
| 8 | Partner garage | Send estimate | Estimate Received | | |
| 9 | Workshop supervisor | Get two quotes | Two Quotes Obtained | POL-4 | |
| 10 | Workshop supervisor, depot manager or Farah | Approve estimate | Estimate Approved | POL-5, POL-6 | H1 ₹25,000 boundary; H2 Rohan's ₹10,000; H3 who covers when away |
| 11 | Partner garage | Start work | ⚠ Work Started Without Recorded Approval | POL-6 | H3, H9 |
| 12 | Workshop supervisor | Write expected out date | Expected Out Date Set | | |
| 13 | (not stated) | (none: the date passes) | ⚠ Expected Out Date Missed | | H4 whiteboard is out of date (shadowing) |
| 14 | Mechanic or partner garage | Complete repair | Repair Completed | | |
| 15 | Workshop supervisor | Check truck and sign fit to drive | Truck Released | POL-8 | H8 "released" means two things; VOR stop point |
| 16 | Partner garage | Send invoice | Garage Invoice Received | POL-7 | H10 vendor and garage are one party with two names |
| 17 | Accounts | Match invoice to approved estimate | Invoice Matched | POL-7 | |
| 18 | Accounts | Hold invoice | ⚠ Invoice Put On Hold | POL-7 | H9 zero tolerance versus 10% |
| 19 | Partner garage | Send revised invoice | Revised Invoice Received | | H9 nine days to clear |
| 20 | Accounts | Pay invoice in Tally | Invoice Paid | POL-9 | |
| 21 | Partner garage | Stop taking KFL trucks | ⚠ Garage Stopped Taking KFL Trucks | | H9 late payment (Farah) |
| 22 | (time) | (none: the due date passes) | ⚠ Service Became Overdue | | H11 dates are in Excel; 35% overdue (Farah) |

**Count:** 22 events, of which **6 are failure events** (rows 4, 11, 13, 18, 21, 22). Every event a person causes has a command and an actor. Rows 4, 13 and 22 are not caused by a person. Dispatch's "load released" is a different event in another context (see `bounded-contexts.md`).

## 2. Policies ("Whenever X, then Y")

| ID | Policy | Quote from the case | Source |
|---|---|---|---|
| POL-1 | Whenever a truck can't move, then someone is sent out to it. | "For us, a breakdown means the truck can't move and we have to send someone out." | (Rohan) |
| POL-2 | Whenever the same fault comes back on the same truck within 30 days of a repair, then it counts as a repeat repair. | "Twenty-seven percent of repairs are repeat repairs: same fault, same truck, within 30 days." | (Farah) |
| POL-3 | Whenever a job is small, then KFL's own mechanics fix it. Whenever it is big or KFL lacks the skill, then it goes to a partner garage. | "If it's small, our own mechanics fix it. If it's big, or we don't have the skill, it goes to a partner garage." | (Farah) |
| POL-4 | Whenever an estimate is above ₹75,000, then the supervisor must get two quotes from garages. | "Anything above ₹75,000, the supervisor must get two quotes from garages." | (Farah) |
| POL-5 | Whenever an estimate is up to ₹25,000, then the workshop supervisor approves. Whenever it is ₹25,000 to ₹1.5 lakh, then the depot manager approves. Whenever it is above ₹1.5 lakh, then Farah approves. | "Up to ₹25,000, the workshop supervisor. From ₹25,000 to ₹1.5 lakh, the depot manager. Above ₹1.5 lakh, me." | (Farah) |
| POL-6 | Whenever an estimate is approved, then the auditors must be able to see who approved it. | "And the auditors want to see who approved every rupee." | (Farah) |
| POL-7 | Whenever a garage invoice does not match the approved estimate, then it goes on hold. | "An invoice goes on hold if it doesn't match the approved estimate." | (Neha) |
| POL-8 | Whenever the workshop has signed the truck fit to drive, then the truck is released. | "When I say a truck is released, I mean the workshop has signed it fit to drive." | (Rohan) |
| POL-9 | Whenever the 5th of the month arrives, then accounts closes the books. | "We close the books on the 5th of every month." | (Neha) |
| POL-10 | Whenever a truck has no valid RTO fitness certificate, then it can't legally run. | "RTO fitness certificates: a truck without a valid one can't legally run." | (Farah) |
| POL-11 | Whenever the repair is an accident repair, then it goes through the insurer's surveyor, not the normal flow. | "Accident repairs go through the insurer's surveyor." | (Farah) |

POL-1 and POL-8 restate a definition as a rule. We kept them because FleetCare must tell a breakdown from a smaller defect and must know when a truck is fit to leave.

## 3. Hot spots

| ID | Type | Hot spot | Evidence | Linked item |
|---|---|---|---|---|
| H1 | Question | Which side of ₹25,000 does an estimate of exactly ₹25,000 fall on? Both "up to" and "from" include it. | "Up to ₹25,000, the workshop supervisor. From ₹25,000 to ₹1.5 lakh, the depot manager." (Farah) | Q-01 |
| H2 | Conflict | Farah's policy says supervisors approve up to ₹25,000. Rohan approves everything above ₹10,000. | "At Nagpur I approve every estimate above ₹10,000 myself." (Rohan) | Q-02, DEC-001, P18 |
| H3 | Question | Who approves when a depot manager is away or Farah is travelling? | "My problem is I'm in the yard all day. I see the estimates on WhatsApp at night." (Rohan) | Q-03, P3, P4 |
| H4 | Pain | Drivers wait at the desk, and the whiteboard's expected out dates are out of date. | "One driver waited 25 minutes to hand in a defect slip because the supervisor was on the phone with a garage." (shadowing) | P13, P15 |
| H5 | Pain | An hour with no mobile network on the Nagpur–Raipur highway. | "On the Nagpur–Raipur highway there's no mobile network for an hour at a stretch." (Rohan) | R-05, P16 |
| H6 | Conflict | "Breakdown" means any fault to drivers and "can't move" to the workshop. | "A broken mirror is a breakdown to them." (Rohan) | P17 |
| H7 | Pain | Repair history sits in paper files at each depot, so repeats are not seen. | "Nobody can see the history. It's in the job card files at each depot." (Farah) | Q-05, P2 |
| H8 | Conflict | "Released" means signed fit to drive for the workshop and handed to the driver for dispatch. This decides when VOR stops. | "When dispatch says a load is released, they mean it's been handed to the driver." (Rohan) | Q-06, P17 |
| H9 | Conflict | Zero tolerance on invoices versus the 10% garages want. Held invoices take about nine days and garages are leaving. | "The garages say parts prices change, and they want 10%." (Neha) | Q-04, P7, P8, P9 |
| H10 | Pain | Operations says garage, accounts says vendor, and about 12% of vendor records are duplicates. | "I think about 12% of our vendor records are duplicates." (Neha) | Q-10, P12 |
| H11 | Question | Waits for parts and Farah's WhatsApp approvals are not measured, and service due dates live in Excel at each depot. | "Service due dates are tracked in an Excel sheet at each depot." (Farah) | Q-07, Q-03, P11 |
