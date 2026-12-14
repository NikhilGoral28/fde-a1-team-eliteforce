# Part A: Concept Check (Assignment 1, FleetCare for Konkan Freight Lines)

Source note: numbers are tagged with where they come from, as the assignment asks. Company fact sheet figures (for example 420 trucks) are tagged (Farah) because the fact sheet is the sponsor's own company data and has no tag of its own.

---

## A1. FDE versus ticket-taker

| # | Ticket-taking engineer | Forward Deployed Engineer (FDE) |
|---|---|---|
| 1 | **Starts from the request as written.** For KFL this is "Build us an app so drivers can upload breakdown photos." | **Starts from the problem behind the request.** The same request hides a truck off road 4.5 days on average (Farah), 27% repeat repairs (Farah) and 30% of garage invoices that don't match the estimate (Farah). |
| 2 | **Works from a ticket and rarely meets users.** | **Goes to where the work happens.** Interviews the sponsor, depot manager and accounts, and shadows the Nashik workshop (07:30–09:30) to see the paper register, the WhatsApp group and the whiteboard for real. |
| 3 | **Measures success by features delivered.** A photo upload screen is "a feature". | **Measures success by a business KPI.** For example VOR moving from 4.5 days (Farah) to under 2 days (Farah). |

**When is the work "done"?**

- **Ticket-taker:** the ticket is closed and the feature matches the written request. The photo app works, so the job is done.
- **FDE:** the KPI has moved and the client's people really use the result (for example supervisors using it before 1 June (Farah)). The first thing an FDE ships is understanding, so work is not "done" while the client's real need is still unwritten or untested.

---

## A2. Reading a business

| Statement | Label | Reason |
|---|---|---|
| "Anything above ₹75,000 needs two quotes from garages." | **Policy** | It is a rule about what must happen (two quotes above ₹75,000 (Farah)). It is not a flow of steps and not a measured number. |
| "Repeat repairs: 27%." | **KPI** | It is a number leaders watch (27% (Farah)) and Farah wants it at 10% (Farah). |
| "Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck." | **Business process** | It is an ordered sequence of steps done by roles to get a job done. |
| "Garages get paid late, and two good garages in Nagpur have stopped taking our trucks." | **Pain point** | A problem with a cost attached. **Who feels it:** the partner garages feel the late payment first. KFL operations feels it next, because two good garages in Nagpur (Farah) no longer take its trucks. Accounts also feels it, as it is chased about held invoices (Neha). |
| "Move customers' loads → collect freight charges." | **Value chain** | It shows the high-level activities by which KFL creates and earns value (move loads, then collect freight charges). It is not a detailed process. |

---

## A3. Interview questions (two weak questions in Farah's interview)

**Weak question 1**

- **Copied exactly:** "Would a dashboard help?"
- **What is wrong:** It is a leading, yes/no question that pushes a solution. Farah can only say yes, and the answer ("Oh yes.") tells us nothing about what she does today. It asks for an opinion about the future, not about a real event.
- **Better question about a real past event:** "Think of the last time you needed to know which trucks were off road. How did you find out, who did you ask, and how long did it take?"

**Weak question 2**

- **Copied exactly:** "The process is really slow, isn't it?"
- **What is wrong:** It is a leading, closed question that already contains the answer. Farah replied "Yes, very." with no facts, dates or numbers. It also asks her to agree with the interviewer's view.
- **Better question about a real past event:** "Think of the last estimate that came from a partner garage. Walk me through what happened from the moment it arrived until the garage started work: who saw it, and how long did each step take?"

*Note:* "Is six days normal?" is also a closed question, but I judged it less weak because Farah's answer gave a figure (4.5 days (Farah)) and led to the VOR definition.

---

## A4. Power-interest grid

| Stakeholder | Box | One-line reason |
|---|---|---|
| (a) Internal auditors | **Keep satisfied** | High power: their "zero tolerance" advice is why invoices go on hold (Neha) and they want to see who approved every rupee (Farah). Low day-to-day interest: only 2 people (Farah) who do not run repairs. |
| (b) Drivers | **Keep informed** | 520 drivers (Farah) will use it and care about it, but each has little power over the project. They need to hear what changes (defect slip, photos). |
| (c) Outside Tally partner | **Keep satisfied** | High power over the schedule because they take change requests only in April (Farah). Low interest in FleetCare itself. |
| (d) Farah | **Manage closely** | Sponsor, approves estimates above ₹1.5 lakh (Farah), owns the KPI targets and the 1 June deadline (Farah). High power and high interest. |

**Most likely to block the project late: the outside Tally partner.** Their interest is low, so they will not raise problems on their own. Their April-only change window (Farah) is a hard calendar constraint. If any FleetCare feature needs a Tally change (for example invoice matching) and the team finds this after April, the next chance is a year away. The auditors are a close second: they could reject the approval design at the end, but unlike the Tally partner they can be consulted early.

---

## A5. Domain events

A correct domain event is something that **already happened**, written in **past tense** and in **business words** (not a command, a click or a database action).

| Statement | Correct? | Fix |
|---|---|---|
| "Approve Estimate" | No. It is a command (an action someone takes). | **Estimate Approved** |
| "WhatsApp photo sent" | No. It describes a tool and is not a business fact. | **Defect Reported** (or **Breakdown Photos Received**) |
| "Truck Released" | **Yes.** Past tense, business word, and Rohan defines it: the workshop has signed it fit to drive. | None |
| "Clicked Save on job card" | No. It is a screen action. | **Job Card Opened** |
| "Invoice Put On Hold" | **Yes.** Past tense, business meaning, and it is the unhappy path when an invoice doesn't match the approved estimate (Farah: about 30% (Farah)). | None |
| "Row inserted into jobs table" | No. It is a database detail. | **Job Card Opened** |

---

## A6. Risk, assumption or open question?

| Statement | Mark | Why |
|---|---|---|
| "Drivers will use an Android phone app." | **A** | Nobody said what phones drivers have. We are assuming it. Check by asking depots which phones drivers carry. |
| "The GPS company's API may not return odometer readings reliably." | **R** | Something that could go wrong and hurt a plan. The GPS company says it has an API (Farah) but we have not tested it. |
| "What price difference between invoice and estimate should accounts accept?" | **Q** | We need an answer from someone. Audit says zero tolerance (Neha) and garages want 10% (Neha). Farah or the auditors must decide. |
| "Each garage will have one person who logs in." | **A** | Farah only said "one login each, I suppose", so it is a guess. Check with the garages. |
| "Who approves when a depot manager is on leave?" | **Q** | The case does not say. Farah can answer it. |
| "The Tally partner may not be able to make changes before next April." | **R** | The partner only takes change requests in April (Farah), so a missed window could delay Tally work. |

---

## A7. Kinds of requirement

| Statement | Kind | Why |
|---|---|---|
| "A supervisor can see every past job card for a truck." | **Functional** | It is something the system does. It answers the repeat-repair problem (27% (Farah)). |
| "Vendor bank details are visible only to accounts." | **NFR** | It says how well/how safely the system behaves (security and access control), not a feature. |
| "Tally remains the system for payments." | **Constraint** | A fixed limit that the project cannot change. Tally is already KFL's accounts system (Farah). |
| "Garages will email estimates as PDFs." | **Assumption** | Nobody said how garages send estimates. We are guessing. Check with partner garages. |

---

## A8. INVEST

| Story | Letters failed | One-line reason for each |
|---|---|---|
| "As a developer, I want a job_cards table so that I can store repairs." | **V, N, T** | **V (Valuable):** the role is a developer and the benefit is internal. Supervisors and Farah get nothing they can see. **N (Negotiable):** it fixes a database design instead of describing what a supervisor needs. **T (Testable):** "store repairs" has no business pass/fail check. |
| "As a user, I want a fast and easy app so that maintenance is better." | **V, E, S, T** | **V:** "user" is vague and "maintenance is better" has no KPI (such as VOR 4.5 days (Farah)). **E (Estimable):** nobody can estimate "an app". **S (Small):** it covers everything. **T:** "fast", "easy" and "better" cannot be checked. |
| "As accounts, I want the full Tally integration with all vendor, invoice and payment flows." | **S, E, T, I** | **S:** it bundles vendors, invoices and payments, which is far more than one sprint. **E:** too big and unclear to estimate, and the Tally partner only takes changes in April (Farah). **T:** "full" has no clear finish line. **I (Independent):** it depends on the Tally partner's April window and on fixing duplicate vendors (about 12% (Neha)). |

---

## A9. Scrum, Kanban, Ready and Done

**1. Is a story "done" if the code is merged and tests pass, but Farah hasn't seen it?**
**No.** Merged code with passing tests is "developed", not "done". A story is done when it meets the team's Definition of Done and the product owner has accepted it against the acceptance criteria. In FleetCare, Farah is the sponsor and the person whose KPIs we want to move. If she has not seen, for example, "supervisor can see every past job card for a truck", we do not know it solves the real problem. Tests prove it works as we understood it, and only Farah (or her representative) can say that was what the business needed. So acceptance at the sprint review should be part of our Definition of Done.

**2. After go-live, garages report issues at random times. Scrum or Kanban?**
**Kanban.** Issues arrive at unpredictable times, are usually small, and need a quick fix rather than waiting for the next sprint planning. Kanban has a continuous flow with a work-in-progress limit, so the team can pull the most urgent issue. This also fits Farah's rule of no changes between 15 June and 30 September except fixes (Farah): during the monsoon the work is mostly fixes. Scrum's fixed 2-week sprints suit planned feature building (before 1 June (Farah)) better.

---

## A10. Delivery models and slicing

**1. Which delivery model fits the Tally integration, and why?**
**A plan-driven (waterfall-style) model with a fixed submission date.** The Tally partner takes change requests only in April (Farah). That means we cannot change the integration every sprint and try again. We must write a complete, agreed specification (what invoice and vendor data must reach Tally), get audit and accounts to confirm it, and submit it as one change request before April. The rest of FleetCare (job cards, photos, approvals) can stay Agile, with the Tally work kept separate so it does not slow the other work.

**2. Walking skeleton and MVP**

- **Walking skeleton:** the thinnest version that works from start to finish through every step, at a very basic level.
  **FleetCare example:** one job card goes from a defect slip entered on the phone, to the supervisor opening the job card, to a mechanic fixing it, to the supervisor marking the truck released. There are no garages, approvals or dashboard yet.
- **MVP:** the smallest release that moves a real business KPI.
  **FleetCare example:** supervisors can see every past job card for a truck, so repeat repairs can fall from 27% (Farah) towards Farah's goal of 10% (Farah).
