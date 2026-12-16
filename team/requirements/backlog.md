# C6: Backlog, estimates, Sprint 1 and forecast

**Case:** FleetCare for Konkan Freight Lines (KFL).

**Estimate status:** Proposed estimates (assumption), pending actual team planning poker and readiness review. Story IDs, release allocations and MoSCoW labels follow the C3 plan and existing C4 story files. Confirm any revised estimates with the story authors before updating their metadata.

## 1. Reference story

**KF-002 — Open a job card from a defect slip: 3 points (assumption).** This is the reference because it has a clear actor, business outcome and testable acceptance criteria. It is sized against the required truck records and driver reporting capability, which are accounted for separately.

## 2. Estimates

Planning poker scale: 1, 2, 3, 5, 8, 13 (assignment). The points below are proposed, not recorded team votes. The team will read each story and its acceptance criteria, estimate independently, discuss differences and agree a value. Confirm estimates against the reference story, including linked NFRs and dependencies.

| Story | Title | Release | Proposed points (assumption) | Reason |
|---|---|---|---:|---|
| KF-001 | Hand in a defect slip with photos from the phone | R1 | 8 | Offline storage, synchronization, duplicate prevention, photos and phone compatibility (A-02, A-07) make this larger than the reference. |
| KF-002 | Open a job card from a defect slip | R1 | 3 | Reference story; create a linked job card and prevent duplicates. |
| KF-003 | Send a job to a partner garage and receive its estimate | R1 | 3 | Record garage assignment and estimate, using existing authorized access and garage records once available. |
| KF-004 | Approve an estimate up to ₹25,000 (Farah) before work starts | R1 | 5 | Approval permissions, boundary handling and recorded evidence. Q-01 and DEC-001 remain open. |
| KF-005 | Approve above ₹25,000 (Farah): depot manager and Farah | R2 | 5 | Approval routing and permission checks for the remaining bands. Confirm Q-01, Q-03 and DEC-001. |
| KF-006 | Require two quotes above ₹75,000 (Farah) before approval | R2 | 3 | Enforce quotation evidence across all applicable approval bands. |
| KF-007 | Release a truck once it is signed fit to drive | R1 | 3 | Fit-to-drive sign-off, status and timestamps; repair completion is separately sized. VOR definition remains open (Q-06). |
| KF-008 | Match a garage invoice to the approved estimate | R1 | 5 | Compare amounts and recorded work details, hold differences, protect bank details and prepare matching invoices for existing payment. Reconfirm the estimate because matching details remain open. |
| KF-009 | Spike: what can Tally take without a change request? | R1 | 3 | Time-boxed research, including fallback and documented unknowns; no integration implementation. |
| KF-010 | See a truck's earlier job cards when opening a job card | R2 | 5 | View repair history and identify possible repeats; loading previous records is separately sized. |
| | **Total** | | **43 (calculation)** | |

KF-001 is the only written story currently estimated at 8 points or more. Its offline delivery, retries and device compatibility justify its size. No written story is currently estimated at 13 points; if planning poker produces a 13, split the story or precede it with a time-boxed spike.

## 3. Priorities (MoSCoW)

| Story | Points (assumption) | MoSCoW | Reason |
|---|---:|---|---|
| KF-001 | 8 | Must | Driver reporting starts the walking skeleton. |
| KF-002 | 3 | Must | Repair work needs a job card. |
| KF-003 | 3 | Must | The external repair path needs a garage and estimate. |
| KF-004 | 5 | Must | Prior approval evidence is necessary; 15% of garage repairs had no approval recorded before work started (Neha). |
| KF-007 | 3 | Must | Record workshop release after repair completion. |
| KF-008 | 5 | Must | The walking skeleton includes invoice verification. |
| KF-009 | 3 | Must | Investigate the accounting handover before the April change-request window (Farah). |
| KF-005 | 5 | Should | Adds the remaining approval bands for R2. |
| KF-006 | 3 | Should | Adds the quotation control for the higher-value R2 approval paths. |
| KF-010 | 5 | Should | Repair history supports the repeat-repair target of 10% (Farah). |

Must points = 8 + 3 + 3 + 5 + 3 + 5 + 3 = 30 (calculation).

Should points = 5 + 3 + 5 = 13 (calculation).

Total = 30 + 13 = 43 (calculation).

Must percentage = 30 ÷ 43 × 100 = 69.8% (calculation).

The Must proportion is above the assignment's approximate 60% guideline because the R1 walking skeleton needs the complete basic external repair workflow and an early Tally investigation. The Should labels reflect sequencing within the overall plan, not optional compliance: R1 is restricted to its agreed approval scope, and R2 cannot authorize higher-value repairs without the applicable approval and quotation rules. Recalculate this distribution if team estimates or priorities change.

## 4. Sprint 1

**Capacity:** 25 points per 2-week sprint (assumption from assignment). Validate with actual team throughput.

**Definition of Ready:** A story or enabling work item can be committed only when it uses glossary terms, has Given/When/Then acceptance criteria, lists relevant NFRs, has a team estimate, has dependencies and open questions resolved or documented, and is small enough to finish within the sprint. A documented question that prevents meaningful implementation or testing still needs resolution or scope restriction before commitment.

The initial proposal prioritizes the basic reporting-to-job-card workflow and the Tally spike. It includes the minimal enabling work required for that workflow, rather than assuming a new system already has logins and truck records.

| Order | Proposed work | Points (assumption) | Running total (calculation) | Readiness gate |
|---|---|---:|---:|---|
| 1 | R1 enabling work: pilot driver and workshop supervisor logins and permissions | 5 | 5 | Confirm pilot access rules, named users and acceptance criteria. |
| 2 | R1 enabling work: pilot truck and driver records | 5 | 10 | Confirm record source, ownership and pilot scope. |
| 3 | KF-001: Hand in a defect slip with photos | 8 | 18 | Confirm phone compatibility and pilot data; offline criteria and NFRs remain in scope. |
| 4 | KF-002: Open a job card | 3 | 21 | Deliver KF-001 and pilot records first; confirm or document the pilot assumption that a valid slip can become a job card. |
| 5 | KF-009: Tally spike | 3 | 24 | Confirm research scope, KFL IT contact and the fallback note if the partner does not respond. |

Planned effort = 5 + 5 + 8 + 3 + 3 = 24 points (calculation). Remaining capacity = 25 − 24 = 1 point (calculation). No further eligible item fits the remaining capacity at current estimates. Do not invent a one-point story to fill the sprint.

The enabling slices above are provisional allocations from the login and master-data estimates in section 6, not additional points. Proposed pilot acceptance criteria for refinement:

- Pilot access: Given a registered pilot driver or workshop supervisor, When that person signs in, Then only the permitted pilot actions are available and the user identity is recorded. Given an unauthorized user, When a protected action is attempted, Then access is denied (NFR-SEC-02; coordinate with NFR lead).
- Pilot records: Given a validated pilot truck and driver record, When a driver submits a defect slip and the supervisor opens a job card, Then the correct truck, driver and depot are linked. Given an unknown record, When the link is attempted, Then it is rejected with a reason (NFR-PERF-01, NFR-AUD-02; coordinate with NFR lead).

This is a proposed sprint, not a committed Ready list. Confirm the two enabling slices' acceptance criteria and NFR coverage with the team and conduct planning poker before commitment. If the team estimates change, adjust the selection to fit the capacity. Dependencies may be delivered earlier within the same sprint only if the team confirms the sequence is feasible.

| Deferred work | Reason |
|---|---|
| KF-003 | Requires partner garage records and permissions, and an existing job card. |
| KF-004 | Requires the estimate and applicable approval authority. Keep the R1 scope at Nashik strictly below ₹25,000 (assumption); Q-01 and DEC-001 remain open. |
| KF-007 | Estimated; repair completion must be recorded before release. Q-06 remains unresolved. |
| KF-008 | Estimated; requires an approved estimate, confirmed matching information, accounts access and payment handover. |
| KF-005, KF-006, KF-010 | R2 work, planned after the relevant R1 foundations; resolve blocking policy and history dependencies. |

## 5. Sprint 1 goal

Farah will see a pilot driver's digital defect slip with photos become a job card linked to the correct truck and driver, and receive the findings on how FleetCare can hand over matched invoices to the existing accounts process.

## 6. Forecast

### Remaining release scope

The following work is not fully covered by the written KF stories. T-shirt conversion is a rough planning assumption: S = 5, M = 8, L = 13, XL = 21 points. These are forecasting sizes for groups of work, not final planning poker estimates for individual stories. Split larger items into sprint-sized stories before delivery. Avoid double-counting any work already included in a written story.

| Release | Remaining capability | T-shirt | Points (assumption) | Scope and dependency |
|---|---|---|---:|---|
| R1 | Logins and role-based access | M | 8 | Pilot driver and supervisor access (5), remaining access (3); Q-11 and A-01. |
| R1 | Truck and driver records | M | 8 | Pilot records (5), remaining records (3); validate master data. |
| R1 | Basic partner garage records | S | 5 | Valid garage list for KF-003; Q-10. Later vendor reconciliation remains R4. |
| R1 | Record parts needed and repair completion | S | 5 | Required completion record before KF-007; do not include the release sign-off twice. |
| R1 | Controlled invoice handover | S | 5 | Existing payment process; KF-009 investigates options, this item delivers the agreed handover. No Tally change assumed. |
| R2 | Approval reminders and alternative approver | M | 8 | Q-03; confirm authority and escalation rules. |
| R2 | Expected out date | S | 5 | Maintain and share the date on the job card; dispatch access remains Q-11. |
| R2 | Enhanced read-only auditor view | M | 8 | Build on basic approval evidence already in KF-004; do not estimate that evidence twice. |
| R2 | Load previous job cards | L | 13 | Paper history from depots (Farah); assess sample data, Q-05 and Q-14. |
| R2 | Driver sees job card status | S | 5 | Distinct from submitting a defect slip. |
| R2 | Distinguish breakdown from smaller faults | S | 5 | Confirm context-specific meanings with Rohan and workshop supervisors. |
| R2 | VOR measurement and outcome validation | S | 5 | Proposed enabling work for the MVP KPI; confirm start/stop events and baseline (Q-05, Q-06). Coordinate addition to C3. |
| R2 | Training and pilot across depots | L | 13 | Allow for feedback and actual supervisor adoption before 1 June (Farah). |

Basic EV-compatible records are considered within master-data design; essential EV preparation and GPS-dependent service capabilities are R3 work, with a separate pre-April planning constraint (Farah). Confirm any EV-related work required for R1/R2 and include it if not already estimated. NFR verification effort must be included in story or supporting-work estimates, particularly load testing before April, offline testing and audit walkthroughs. The team should check these allowances during estimation.

### Scope totals

R1 written stories = 8 + 3 + 3 + 5 + 3 + 5 + 3 = 30 points (calculation).

R1 remaining capabilities = 8 + 8 + 5 + 5 + 5 = 31 points (calculation).

R1 total = 30 + 31 = 61 points (calculation).

R2 written stories = 5 + 3 + 5 = 13 points (calculation).

R2 remaining capabilities = 8 + 5 + 8 + 13 + 5 + 5 + 5 + 13 = 62 points (calculation).

R2 incremental total = 13 + 62 = 75 points (calculation).

Combined R1 and R2 = 61 + 75 = 136 points (calculation).

Assuming the proposed Sprint 1 delivers its 24 points, remaining R1/R2 effort = 136 − 24 = 112 points (calculation). All estimates remain subject to team agreement.

### Delivery dates

Assume Sprint 1 starts Monday 21 December 2026 (calculation: Monday after the assignment deadline) and subsequent sprints last 2 weeks (assignment). Forecast velocity is 20–30 points per sprint (assumption from assignment). Sprint ends are Fridays; no holidays, leave, external waiting or additional contingency are included (assumption).

| Velocity after Sprint 1 (assumption) | Remaining effort (calculation) | Additional sprints (calculation) | Total sprints (calculation) | R2 finish (calculation) |
|---|---:|---:|---:|---|
| 30 points/sprint | 112 | ceil(112 ÷ 30) = 4 | 5 | Friday 26 February 2027 |
| 20 points/sprint | 112 | ceil(112 ÷ 20) = 6 | 7 | Friday 26 March 2027 |

Date working: 21 December 2026 + (5 × 14 − 3) days = 26 February 2027 (calculation); 21 December 2026 + (7 × 14 − 3) days = 26 March 2027 (calculation).

R1 remaining after Sprint 1 = 61 − 24 = 37 points (calculation). At 30 or 20 points per sprint, R1 requires two additional sprints (calculation), giving a forecast of Friday 29 January 2027 (calculation), assuming R1 work is prioritized before R2.

**Provisional R2 forecast: 26 February to 26 March 2027 (calculation).** This includes the sized R2 training and pilot activities, but does not guarantee actual adoption. Reforecast after planning poker and after each sprint, and update the release plan.

**Can R2 be in use by 1 June?** The capacity forecast is before the supervisor adoption deadline of 1 June (Farah), so it is feasible under the stated assumptions, provided the team resolves policy and data dependencies and validates adoption during the pilot. If progress or external dependencies put the date at risk, tell Farah early and agree a narrower MVP that still moves a KPI and preserves essential approval, audit and adoption requirements; defer nonessential enhancements rather than promising an untested deadline.
