# Assignment 1 · Part A: Concept check

**Student: Siddhi Patil**  |  **Case:** FleetCare for Konkan Freight Lines (KFL)

> **Source tags used:** (Farah) (Rohan) (Neha) = said in interview · (shadowing) = Nashik shadowing note · (calculation) = worked out · (assumption) = a guess, with a way to check it · (case fact sheet) = Section 1.2 of the assignment.
> Every answer gives **Answer** and **Reason**.

---

## A1. FDE versus ticket-taker

**Answer: three differences**

| # | Difference | Ticket-taking engineer | Forward Deployed Engineer (FDE) | FleetCare example |
|---|---|---|---|---|
| 1 | Starting point | Builds the request exactly as written. | Treats the request as a symptom and finds the business problem behind it. | The ask is "Build us an app so drivers can upload breakdown photos." The problems behind it are trucks off road 4.5 days on average (Farah), repeat repairs at 27% (Farah), slow approvals and unpaid garage invoices. |
| 2 | Where the facts come from | Reads the ticket or spec. | Goes to the people and the place: interviews with the sponsor, a depot manager and accounts, plus shadowing. | Shadowing at Nashik found a 140-member WhatsApp group and 3 trucks past their "expected out" date on a whiteboard (shadowing). Neither was in the request. |
| 3 | What they own | Owns the code delivered against the ticket. | Owns the outcome, as the glossary says: "owns the outcome, not just the code". | Success is measured by VOR moving from 4.5 days to under 2 days (Farah), not by an upload screen existing. |

**When each considers the work "done":**

- **Ticket-taker:** the ticket's acceptance box is ticked. The code is merged, tests pass and the ticket is closed, even if nothing improves for KFL.
- **FDE:** the client's KPI has moved and people actually use the system. For FleetCare that means VOR falling from 4.5 days towards under 2 days (Farah), and workshop supervisors using it by 1 June (Farah).

**Reason:** the case sets two principles: "The first thing an FDE ships is understanding." and "A requirement you can't test is just a wish." Until the KPI moves, the FDE has shipped understanding and pieces, not the outcome.

---

## A2. Reading a business

| # | Statement | Label | Reason |
|---|---|---|---|
| 1 | "Anything above ₹75,000 needs two quotes from garages." | **Policy** | It is a rule that controls a decision (when to get a second quote). It is not a measurement and not a sequence of steps. The ₹75,000 limit comes from Farah. |
| 2 | "Repeat repairs: 27%." | **KPI** | It is a measured number leaders watch, with a target of 10% (Farah). |
| 3 | "Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck." | **Business process** | It is an ordered flow of steps across roles that produces one result: a repaired truck that is released. |
| 4 | "Garages get paid late, and two good garages in Nagpur have stopped taking our trucks." | **Pain point** | It is a problem with a cost: lost garage capacity. **Who feels it:** the partner garages (paid late) first, then the Nagpur depot (Rohan's workshop), which lost 2 garages (Farah) from its pool of about 25 (Farah). |
| 5 | "Move customers' loads → collect freight charges." | **Value chain** | It is the main chain of activities by which KFL earns money. Maintenance supports this chain by keeping trucks moving. |

---

## A3. Interview questions

Farah's interview (Section 1.3) contains two weak questions.

| | Weak question (copied exactly) | What is wrong with it | Better question about a real past event |
|---|---|---|---|
| 1 | "Would a dashboard help?" | It is closed (yes or no) and leading: it hands her a solution and invites "yes". It is also a hypothetical, not a past event. Her answer ("Oh yes. A dashboard with every truck on a map...") repeated the solution and told us nothing about the need. | "Think of the last time you needed to know which trucks were off road. How did you find out, who did you ask, and how long did it take?" |
| 2 | "The process is really slow, isn't it?" | It is leading: it puts the answer in her mouth. It is also closed. Her reply ("Yes, very.") gave no evidence of where or how long. | "Take the Igatpuri clutch truck from last Tuesday. From the driver's call to the day it was released, where did it wait, and for how long each time?" |

**Note:** "Is six days normal?" is also a closed question. I did not count it as weak because it checks a real event (the six-day clutch case) and led straight to the 4.5-day average (Farah).

---

## A4. Power-interest grid

| Stakeholder | Box | One-line reason |
|---|---|---|
| (a) Internal auditors | **Keep satisfied** | High power over the design: "the auditors want to see who approved every rupee" (Farah), and zero tolerance on invoices exists "because that's what audit told us" (Neha). Interest is narrow (the approval trail) and there are only 2 of them (Farah), so they do not need daily involvement. |
| (b) Drivers | **Keep informed** | 520 users (Farah) with high daily interest, but little individual power over the project. Inform, train and collect feedback. |
| (c) Outside Tally partner | **Keep satisfied** | High power over anything that touches Tally: "The partner only takes change requests in April." Low interest in FleetCare. |
| (d) Farah | **Manage closely** | The sponsor: high power (approves above ₹1.5 lakh (Farah), sets targets, owns the 1 June deadline) and high interest. |

**Most likely to block the project late: the internal auditors.**

**Reason:**
1. Their requirement (a recorded approval for every rupee) cannot be traded away like a feature.
2. They would check it near the end, when the evidence is reviewed.
3. Today approvals happen on WhatsApp ("I approve some of them from a photo of a quote" (Farah)), and 15% of garage repairs had no approval recorded before work started (Neha).
4. If the approval trail does not meet their test, they can refuse it even when users like it. Rework would then collide with the 1 June go-live and the freeze from 15 June to 30 September (Farah).

The Tally partner is the runner-up. Its April-only window is already known, so it can be planned for now and is a less likely late surprise.

---

## A5. Domain events

| Event as written | Correct? | Reason | Fix |
|---|---|---|---|
| "Approve Estimate" | ❌ | It is a command (present tense, an action). A domain event says something already happened. | **Estimate Approved** |
| "WhatsApp photo sent" | ❌ | Past tense, but it names a tool and not a business fact. The business fact is that a problem was reported. | **Breakdown Reported** (if the truck cannot move) or **Defect Reported** (if it can). Rohan separates the two terms. |
| "Truck Released" | ✅ | Past tense, in business words. Rohan defines it: the workshop has signed the truck fit to drive. | Keep. |
| "Clicked Save on job card" | ❌ | It is a screen action, not a business event. | **Job Card Opened** |
| "Invoice Put On Hold" | ✅ | Past tense, business words. Neha describes the hold when an invoice does not match the estimate. | Keep. |
| "Row inserted into jobs table" | ❌ | It is a database detail, and "jobs table" is not the client's word. | **Job Card Opened** |

---

## A6. Risk, assumption or open question?

| # | Statement | Mark | Reason and how to close it |
|---|---|---|---|
| 1 | "Drivers will use an Android phone app." | **A** | Nobody said what phones drivers have. Check: a short survey or a depot manager's headcount of phone types. |
| 2 | "The GPS company's API may not return odometer readings reliably." | **R** | It could go wrong and hurt the plan. Farah only says the company "say they have an API", which is unproven. Mitigation: test the API early. |
| 3 | "What price difference between invoice and estimate should accounts accept?" | **Q** | It is a question with no answer yet. Accounts applies zero tolerance (Neha) and garages want 10% (Neha). Owner: Farah with audit. |
| 4 | "Each garage will have one person who logs in." | **A** | Farah only said "one login each, I suppose". Check: ask 3 or 4 garages who sends their estimates and invoices. |
| 5 | "Who approves when a depot manager is on leave?" | **Q** | The case gives no cover rule. Owner: Farah. |
| 6 | "The Tally partner may not be able to make changes before next April." | **R** | The partner "only takes change requests in April" (Farah). If a Tally change is needed sooner, the plan slips. Mitigation: keep Tally changes out of the first releases. |

---

## A7. Kinds of requirement

| # | Statement | Type | Reason |
|---|---|---|---|
| 1 | "A supervisor can see every past job card for a truck." | **Functional** | It names something a user can do. It answers the repeat-repair pain: 27% (Farah) and "Nobody can see the history." |
| 2 | "Vendor bank details are visible only to accounts." | **NFR** | It is about how well the system protects data (security and access), not a new feature. Bank details live with the vendor in Tally (Neha). |
| 3 | "Tally remains the system for payments." | **Constraint** | It limits the solution: KFL already uses Tally for accounts (Farah) and has no plan to replace it. Confirm with Farah that Tally stays the payment system. |
| 4 | "Garages will email estimates as PDFs." | **Assumption** | The case says the garage sends an estimate but never says in what format. Check with 3 or 4 garages. |

---

## A8. INVEST

| Story | Letters failed | One-line reason per letter |
|---|---|---|
| "As a developer, I want a job_cards table so that I can store repairs." | **V, N, T** | **V (Valuable):** the benefit goes to the developer, not to supervisors or a KPI. **N (Negotiable):** it fixes the design ("a job_cards table") instead of stating a need. **T (Testable):** there is no pass/fail check a supervisor or Farah could run. |
| "As a user, I want a fast and easy app so that maintenance is better." | **V, E, S, T** | **V:** "maintenance is better" is not tied to a KPI such as VOR, and "user" is not a role. **E (Estimable):** "an app" has no clear scope to size. **S (Small):** it covers the whole product. **T:** "fast" and "easy" have no numbers, so nobody can pass or fail them. |
| "As accounts, I want the full Tally integration with all vendor, invoice and payment flows." | **I, E, S, T** | **I (Independent):** it depends on the Tally partner, who takes changes only in April (Farah), and on vendor clean-up (about 12% duplicates (Neha)). **E:** "full" and "all vendor, invoice and payment flows" are not defined, so they cannot be sized. **S:** it is an epic of many flows. **T:** "full" cannot be checked. |

---

## A9. Scrum, Kanban, Ready and Done

**1. Merged code, passing tests, but Farah has not seen it: is it "done"?**

**Answer: No.** It is built, not done.

**Reason:** Tests passing show it works as the team understood the story. They do not show it meets Farah's need. "A requirement you can't test is just a wish", so a story is done only when all of these hold:

1. Every acceptance criterion passes, including the unhappy-path and boundary criteria.
2. The NFR targets linked to the story are met.
3. The people the story serves have seen it working. For approval work that means Farah (sponsor), a depot manager and a workshop supervisor. Only Farah can say whether it solves her problem, so her acceptance is part of finishing the story.
4. Open questions that change the behaviour are answered, or written down as open.

**Worked example: acceptance criteria for "approve a garage estimate", written from Farah's approval rules**

| AC | Type | Given / When / Then |
|---|---|---|
| AC1 | Happy path | **Given** a ₹20,000 estimate on a job card, **when** it is submitted for approval, **then** it goes to the workshop supervisor and the approval keeps the approver's name and role, the amount, the date and time, and the job card (Farah's band: supervisor up to ₹25,000). |
| AC2 | Role-based routing | **Given** a ₹60,000 estimate, **when** it is submitted, **then** it goes to the depot manager, not the supervisor (band: ₹25,000 to ₹1.5 lakh (Farah)). |
| AC3 | Business rule | **Given** an estimate of ₹80,000, **when** the supervisor submits it with one quote, **then** it cannot go for approval until two garage quotes are attached ("Anything above ₹75,000, the supervisor must get two quotes from garages" (Farah)). |
| AC4 | Top band | **Given** a ₹2,00,000 estimate, **when** it is submitted, **then** it goes to Farah, and her approval is recorded with the quotes it was based on. |
| AC5 | Boundary (open) | **Given** an estimate of exactly ₹25,000, **then** the approver is **an open question**: Farah gives "Up to ₹25,000" to the supervisor and "From ₹25,000" to the depot manager. This is not guessed in the criteria. |

Farah accepting the story means walking through AC1 to AC4 with her on working software, with AC5 answered first.

**2. Garages report issues at random times after go-live: Scrum or Kanban?**

**Answer: Kanban.**

**Reason:**
1. Garage issues arrive unpredictably. Kanban pulls work as it arrives, one item at a time, with a limit on work in progress and a fast lane for urgent items.
2. Scrum plans a fixed 2-week batch, so an urgent garage issue would wait for the next sprint.
3. Farah's freeze from 15 June to 30 September allows "fixes" only, and fixes are exactly this flow of small, unplanned items.

---

## A10. Delivery models and slicing

**1. Tally integration and the April window**

**Answer: a plan-driven (waterfall-style) model for this piece, inside an otherwise agile project.**

**Reason:**
1. The partner "only takes change requests in April" (Farah), so the date is fixed from outside.
2. The scope must be written, reviewed and agreed before April, because iterating inside the partner's calendar is not possible.
3. If the window is missed, the next one is the following April (inference from Farah's statement).
4. The rest of FleetCare (job cards, approvals) can stay agile and avoid depending on Tally changes in the early releases.

**2. Walking skeleton and MVP**

| Term | One-line definition | FleetCare example |
|---|---|---|
| **Walking skeleton** | The thinnest version that works end to end through every step. | One Nashik truck's job card goes through every step in the simplest form: defect slip → job card opened → garage estimate → estimate approved, with the approver's name, role, amount and time kept → repair → "Truck Released" → garage invoice recorded. Every estimate goes to a single approver in this first version. There are no photos, no dashboard and no Tally link. |
| **MVP** | The smallest release that moves a real business KPI. | Estimates are routed to the right role for the amount (table below), the two-quote rule is enforced, and every approval leaves an audit record. This aims at the one to two days estimates sit with depot managers (Farah) and at the VOR average of 4.5 days (Farah), which Farah wants under 2 days (Farah). It also gives the auditors what they ask for: "who approved every rupee". |

**Approval workflow the MVP would carry (role-based routing and audit record)**

| Estimate amount | Who approves | Extra rule | Audit record kept for the approval |
|---|---|---|---|
| Up to ₹25,000 | Workshop supervisor (Farah) | none | Approver name and role, amount, date and time, job card, garage |
| ₹25,000 to ₹1.5 lakh | Depot manager (Farah) | Above ₹75,000: supervisor must first attach two garage quotes (Farah) | Same, plus both quotes when above ₹75,000 |
| Above ₹1.5 lakh | Farah (Farah) | Two quotes, because the amount is above ₹75,000 | Same, plus both quotes |

The routing bands and the ₹75,000 quote rule come from Farah. The audit-record fields are my proposal to answer "the auditors want to see who approved every rupee" (Farah); the auditors have not yet confirmed what evidence they accept.

**Open questions (not guessed in the design):**

- Exactly ₹25,000: the supervisor band ("Up to ₹25,000") and the depot-manager band ("From ₹25,000") both claim it. Owner: Farah.
- Exactly ₹1.5 lakh and exactly ₹75,000: "to ₹1.5 lakh" most likely includes it for the depot manager, and "above ₹75,000" excludes it from the two-quote rule. Both are readings, so confirm them with Farah.
- Rohan approves everything above ₹10,000 at Nagpur (Rohan), which conflicts with the ₹25,000 supervisor limit (Farah). Which rule applies in Nagpur? Owner: Farah.
- Who approves when a depot manager is on leave? Owner: Farah (also A6).
- If the garage's final cost goes above the approved estimate (extra parts or different labour (Farah)), does the work need a new approval? Owner: Farah with accounts and audit.
