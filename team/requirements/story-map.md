# C3: Story Map

**Case:** FleetCare for Konkan Freight Lines (KFL)

The story map is based on the business activities identified in `team/domain/event-storming.md` and the problems documented in `team/discovery/interview-notes.md`.

The main activities are arranged from left to right in the order the work happens. Stories under each activity are arranged based on their importance and delivery dependencies.

Existing KF story IDs are retained. Items marked as backlog are capabilities that still need detailed user stories and estimates.

## 1. Backbone and Story Map

| Priority | Report a problem | Open job card | Choose who repairs | Get and approve estimate | Repair and release truck | Check invoice and pay | Plan service | Watch the fleet |
|---|---|---|---|---|---|---|---|---|
| Highest | KF-001: Hand in a defect slip with photos (R1) | KF-002: Open job card from defect slip (R1) | KF-003: Send job to partner garage and receive estimate (R1) | KF-004: Record supervisor approval within the confirmed limit (R1) | Record repair completion (Backlog, R1) | KF-008: Match garage invoice to approved estimate (R1) | Show service due dates (Backlog, R3) | Show trucks currently off road (Backlog, R5) |
| High | Show driver the status of their job card (Backlog, R2) | KF-010: See earlier job cards of a truck (R2) | Record parts required by mechanic (Backlog, R1) | KF-005: Depot manager and Farah approvals (R2) | KF-007: Release truck after fit-to-drive sign-off (R1) | Hand over matched invoices to accounts for payment through the existing Tally process (Backlog, R1) | Notify supervisor before service is due (Backlog, R3) | Show trucks on map, with off-road trucks in red (Backlog, R5) |
| Medium | Distinguish breakdown from smaller faults (Backlog, R2) | Load previous job cards from depot files (Backlog, R2) | - | KF-006: Require two quotes above ₹75,000 (Farah) (R2) | Record and display expected out date (Backlog, R2) | KF-009: Tally integration spike (R1, supporting research) | Read odometer from GPS provider after API validation (Backlog, R3) | Support additional electric truck fault terms (Backlog, R5) |
| Further improvements | - | - | - | Remind approver when estimate is pending (Backlog, R2) | — | Notify supervisor and garage about invoice differences (Backlog, R4) | — | — |
| Further improvements | - | - | - | Route approval to confirmed alternative approver (Backlog, R2, Q-03) | — | Apply agreed invoice tolerance (Backlog, R4, Q-04) | — | — |
| Further improvements | - | - | - | Provide read-only approval trail for auditors (Backlog, R2 enhancement) | — | Reconcile partner garage and vendor records (Backlog, R4, Q-10) | — | — |

The priority rows apply within each activity. The release slices below determine which capabilities are delivered together.

KF-009 is an early supporting research activity and is not a step in the operational invoice workflow.

## 2. Connection with Event Storming

| Backbone activity | Event storm reference |
|---|---|
| Report a problem | Defect Slip Handed In, Breakdown Reported -events 1 and 2 |
| Open job card | Job Card Opened, Repeat Repair Found - events 3 and 4 |
| Choose who repairs | Job Sent To Mechanic, Job Sent To Partner Garage, Parts Requested - events 5 to 7 |
| Get and approve estimate | Estimate Received, Two Quotes Obtained, Estimate Approved, Work Started Without Recorded Approval - events 8 to 11 |
| Repair and release truck | Expected Out Date Set, Repair Completed, Truck Released - events 12 to 15 |
| Check invoice and pay | Garage Invoice Received, Invoice Matched, Invoice Put On Hold, Revised Invoice Received, Invoice Paid - events 16 to 20 |
| Plan service | Service Became Overdue - event 22 |
| Watch the fleet | Derived from expected out dates, truck release events and Farah's dashboard request |

## 3. Supporting Capabilities

The following work is needed to support the business stories but does not form a separate step in the job card lifecycle.

| Capability | Release | Reason |
|---|---|---|
| Logins and role-based access | R1 | Users need authorized access to perform their responsibilities. |
| Truck and driver records | R1 | Defect slips and job cards must be linked to valid records. |
| Basic partner garage records | R1 | KF-003 requires a valid list of partner garages. |
| Tally handover and fallback validation | R1 | Accounts must be able to continue its existing payment process. Depends on KF-009. |
| Training and pilot across depots | R2 | Supervisors must be using FleetCare by 1 June (Farah). |
| Basic electric truck readiness | R3, or earlier if needed before April | Electric trucks arrive at Goa from April (Farah). Maintenance requirements must be confirmed with Farah and the supplier. |

These items must be included in the relevant release estimates. Any work not covered by an existing KF story must be sized separately in `backlog.md`.

## 4. Release Slices

| Release | Scope |
|---|---|
| R1 - Walking skeleton | KF-001, KF-002, KF-003, KF-004, KF-007, KF-008 and KF-009. Supporting work includes logins, truck and driver records, basic partner garage records, parts recording, repair completion and controlled invoice handover. |
| R2 - MVP | KF-005, KF-006 and KF-010. Approval reminders, alternative approver, expected out date, enhanced auditor approval view, previous job card loading, driver status, breakdown classification, training and pilot. |
| R3 - Service planning | Service due dates, service reminders, GPS odometer integration subject to validation, and essential electric truck maintenance readiness. |
| R4 - Invoice clearing | Invoice difference notifications, agreed invoice tolerance, vendor and partner garage reconciliation, and conditional Tally integration. |
| R5 - Fleet view and electric trucks | Fleet-wide availability view, map showing off-road trucks in red and advanced electric truck fault terminology. |

## 5. Why We Chose This Order

R1 covers a basic end-to-end job card lifecycle at Nashik, from defect reporting to invoice verification and payment handover. The pilot scope uses an estimate strictly below ₹25,000 (assumption), avoiding the unresolved boundary in Q-01. Approval evidence is recorded before repair authorization.

R2 focuses on reducing delays in repair approvals and improving access to previous job cards. These capabilities address vehicle downtime and repeat repairs.

Service planning is included in R3 to address overdue servicing before the monsoon.

R4 focuses on reducing invoice clearance delays while respecting the existing accounting process and the Tally partner's April change-request window.

The full fleet map and advanced electric truck capabilities are planned for R5. Basic electric truck readiness must be addressed earlier because the vehicles arrive from April (Farah).

## 6. Dependencies and Open Questions

- Q-01 and DEC-001: approval boundaries and Nagpur's different approval practice.
- Q-03: alternative approval authority when an approver is unavailable.
- Q-04: acceptable difference between invoice and approved estimate.
- Q-05 and Q-14: repeat-repair identification rules.
- Q-06: confirmed start and stop events for measuring VOR.
- Q-10: partner garage and vendor records.
- Q-11: access requirements for dispatch.
- R-01: Tally change-request window.
- R-04: GPS API reliability.
- R-06: electric truck maintenance requirements.

Additional backlog items will be estimated during C6.