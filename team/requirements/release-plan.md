# C3: Release Plan

**Case:** FleetCare for Konkan Freight Lines (KFL)

The release plan is based on the team discovery documents, event storming and story map. We have divided FleetCare into five releases so that the team can validate the basic workflow first and then improve the business outcomes.

The release plan prioritizes KFL's business needs, operational constraints and KPI targets. Proposed intermediate targets are marked as assumptions.

## 1. Business KPIs

| KPI | Current value | Client target | Source |
|---|---|---|---|
| Average VOR | 4.5 days (Farah) | Under 2 days (Farah) | (Farah) |
| Repeat repairs | 27% (Farah) | 10% (Farah) | (Farah) |
| Overdue servicing | 35% (Farah) | Under 5% (Farah) | (Farah) |
| Held invoice clearance | Approximately 9 days (Neha) | Not specified | (Neha) |

## 2. Release Plan

| Release | Name | Outcome (KPI and target) | Key stories and capabilities | Fixed date or constraint |
|---|---|---|---|---|
| R1 | Walking skeleton | One job card completes the basic lifecycle from defect reporting to invoice verification and payment handover at Nashik (assumption). | KF-001, KF-002, KF-003, KF-004, KF-007, KF-008, KF-009 and supporting work listed in the story map. | Keep the scope independent of changes to Tally. Confirm the payment handover through KF-009. |
| R2 | MVP — Reduce vehicle downtime | Reduce average VOR from 4.5 days (Farah) to 3.5 days (assumption), moving towards Farah's target of under 2 days. | KF-005, KF-006, KF-010, approval reminders, alternative approver, expected out date, enhanced auditor view, previous job card loading, driver status, breakdown classification, training and pilot. | Workshop supervisors must be using FleetCare by 1 June (Farah). Allow time for testing and adoption. |
| R3 | Service planning | Reduce overdue servicing from 35% to under 5% (Farah). | Service due dates, service reminders, GPS odometer integration after validation and essential EV readiness. | Electric trucks arrive from April (Farah). Complete essential EV preparation before their introduction. Plan service capabilities before the monsoon freeze. |
| R4 | Invoice clearing | Reduce held-invoice clearance from approximately 9 days (Neha) to under 3 days (assumption). | Invoice difference notifications, agreed tolerance, vendor and garage reconciliation, and conditional Tally integration. | Tally partner accepts change requests only in April (Farah). Avoid the invoice peak and complete any planned deployment before 15 June, if feasible. |
| R5 | Fleet visibility and advanced EV capabilities | Work towards Farah's final average VOR target of under 2 days (Farah). | Fleet availability dashboard, off-road trucks displayed on a map and advanced electric truck fault terminology. | Plan non-fix changes after 30 September (Farah). Earlier releases must already support essential operational needs. |

## 3. R1 — Walking Skeleton

The purpose of R1 is to confirm that the complete job card lifecycle works at a basic level.

We propose starting with one external repair at Nashik (assumption):

Defect slip → Job card → Partner garage estimate → Recorded approval → Repair completion → Truck release → Invoice verification → Existing Tally payment process.

The pilot will use an estimate strictly below ₹25,000 (assumption), subject to confirmation of the approval policy. The unresolved boundary at exactly ₹25,000 remains in Q-01.

The required repair, vehicle, user and partner garage records must be available before the workflow can be demonstrated.

KF-009 is a supporting research spike. It will help determine how accounts receives matched invoices without requiring an immediate change to Tally.

R1 does not claim an immediate improvement in Farah's KPIs.

## 4. R2 — Minimum Viable Product

The main objective of R2 is to reduce vehicle downtime by improving estimate approval, repair coordination and access to earlier job cards.

Farah reported that estimates can wait a day or two with depot managers. We propose reducing average VOR from 4.5 days (Farah) to 3.5 days (assumption) as an intermediate milestone.

### Estimated financial impact

Monthly repairs causing VOR = 260 (Farah).

Estimated lost revenue per truck per day = ₹18,000 (Farah).

Proposed average VOR improvement = 4.5 − 3.5 = 1 day (calculation; assumption).

Potential monthly revenue recovered:

260 × 1 × ₹18,000 = ₹46,80,000 (calculation).

This is an illustrative revenue-recovery scenario, not guaranteed savings. It assumes the average VOR across the relevant repairs actually improves by one day and sufficient freight demand exists.

Not every repair requires depot manager approval. We need to validate how many repairs are affected by approval delays and how much of that delay can be removed.

### How We Will Validate the Outcome

- Confirm the VOR measurement rules with Farah (Q-06).
- Compare repair and approval timestamps before and after the pilot.
- Measure actual average VOR against the original baseline.
- Review whether supervisors are using FleetCare consistently.
- Monitor repeat repairs against the existing 27% baseline and Farah's 10% target after previous job cards have been loaded.

The intermediate VOR target must be confirmed with Farah. Her final target remains under 2 days (Farah).

## 5. Fixed Dates and Their Impact on the Plan

| Date or window | Source | Impact on the release plan |
|---|---|---|
| 1 June | (Farah) | Supervisors must already be using the system. Schedule the pilot, training and feedback before this date. |
| 15 June to 30 September | (Farah) | No changes except fixes. Complete planned feature deployments before the freeze or defer them until October. |
| April — Tally change-request window | (Farah) | Conduct KF-009 early. Submit any required change request during April. The implementation date depends on the partner's confirmed lead time. |
| April — 150 electric trucks arriving at Goa | (Farah) | Confirm maintenance terminology, service schedules and basic EV job card support before the vehicles arrive. Advanced EV capabilities can be delivered later. |
| First 5 days of each month | (Neha) | About 60% of garage invoices arrive during this period. We propose avoiding accounting-related deployments during this peak (assumption). |
| 07:00–10:00 | (Farah) | Almost half of defect slips arrive during the morning peak. We propose scheduling deployments outside this period (assumption). |
| June to September | (Farah) | Job card volume increases by approximately 50%. Performance and scalability testing must consider monsoon workload. |

## 6. Integration and Business Dependencies

Tally remains the system for payments.

R1 and R2 will use a controlled handover to accounts without modifying Tally, subject to validation through KF-009. R4 may include further integration if required and supported by the outside partner.

GPS integration depends on the API investigation recorded in R-04.

Approval limits must follow the confirmed decision in DEC-001. The team will not decide Farah's approval-policy conflict independently.

The invoice tolerance must follow the current zero-tolerance rule (Neha) until an alternative is formally agreed.

Accident repair handling remains outside the proposed standard workflow, subject to confirmation of Q-09.

## 7. Delivery Forecast

The current draft forecast in `backlog.md` is:

- R1: 15–29 January 2027 (provisional calculation).
- R2: 12 February–12 March 2027 (provisional calculation).

These dates are based on first-pass estimates and do not yet account for all the revised story map capabilities.

The forecast must be recalculated during C6 after planning poker, dependency review and T-shirt sizing of the remaining R1 and R2 work.

R3 and R4 are tentatively planned before the monsoon freeze, subject to capacity, confirmed integration lead times and client decisions.

R5 is planned after the monsoon freeze.

Our aim is to have R2 in use before 1 June (Farah), but this depends on actual delivery progress, testing, training and supervisor adoption.

If the forecast shows that this deadline cannot be met, we will inform Farah early, explain the trade-offs and agree on a reduced scope that protects essential business and audit requirements.