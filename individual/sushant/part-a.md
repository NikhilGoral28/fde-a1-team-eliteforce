# Part A: Concept Check
## FleetCare for Konkan Freight Lines

### A1. FDE versus ticket-taker

**Three differences**

| | Ticket-taking engineer | Forward Deployed Engineer (FDE) |
|---|---|---|
| 1. Starting point | Implements what the client explicitly requests. | Investigates the underlying business problem. KFL requested an app for breakdown photos, but the broader issues include VOR, repeat repairs and overdue invoices. |
| 2. Way of working | Works primarily from a defined ticket or specification. | Interviews and shadows users to understand their actual workflow, needs and constraints. |
| 3. Measure of success | Tickets completed and acceptance criteria met. | Measurable business outcomes, such as reducing VOR from 4.5 days to under 2 days (Farah). |

**When is the work "done"?**

- **Ticket-taker:** When the ticket's acceptance criteria are met, the implementation is tested and the code is merged.
- **FDE:** When the solution is delivered, adopted and demonstrably contributes to the agreed business outcome—not merely when a feature is shipped.

### A2. Reading a business

| Statement | Label | Reason |
|---|---|---|
| "Anything above ₹75,000 needs two quotes from garages." | Policy | It is a rule governing estimate approval. |
| "Repeat repairs: 27%." | KPI | It is a measurable business indicator with a target of 10% (Farah). |
| "Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck." | Business process | It describes the sequence of activities required to complete a repair. |
| "Garages get paid late, and two good garages in Nagpur have stopped taking our trucks." | Pain point | **Felt by:** partner garages due to delayed payments and Nagpur Operations because it has lost two reliable garages. |
| "Move customers' loads → collect freight charges." | Value chain | It represents the core activities through which KFL delivers its service and earns revenue. |

### A3. Interview questions

**Weak question 1:** "Is six days normal?"

- **What is wrong:** It is a closed question and anchors Farah to a suggested duration instead of exploring an actual experience.
- **Better:** "Tell me about the last major repair that kept a truck off the road. What happened from the time the defect was reported until the truck was released?"

**Weak question 2:** "The process is really slow, isn't it?"

- **What is wrong:** It is leading and encourages agreement rather than an unbiased description.
- **Better:** "Think about the last estimate you received from a garage. What happened between receiving it and authorising the repair?"

### A4. Power-interest grid

| Stakeholder | Box | One-line reason |
|---|---|---|
| (a) Internal auditors | Keep satisfied | They have significant influence through audit requirements and invoice controls, but are not daily system users. |
| (b) Drivers | Keep informed | The 520 drivers (Farah) will report defects regularly, but have limited decision-making authority over the project. |
| (c) Outside Tally partner | Keep satisfied | They control the timing of Tally changes because they accept change requests only in April (Farah), but are not primary FleetCare users. |
| (d) Farah | Manage closely | She is the sponsor, approves amounts above ₹1.5 lakh (Farah), and owns the key business targets. |

**Most likely to block the project late: the outside Tally partner.**

- They accept change requests only in April (Farah), while the target go-live is 1 June.
- If the integration requirements are not agreed and submitted within that window, the next opportunity may be a year later.
- KFL cannot directly control the partner's schedule.

### A5. Domain events

A domain event describes something that has already happened in the business, preferably using past-tense business language.

| Given | Correct? | Fix |
|---|---|---|
| "Approve Estimate" | No | **Estimate Approved.** The original is a command; the corrected version describes a completed business event. |
| "WhatsApp photo sent" | Yes | It describes a completed action in the current business process. |
| "Truck Released" | Yes | It describes a business outcome. Rohan says release means the workshop has signed the truck fit to drive. |
| "Clicked Save on job card" | No | **Job Card Created** or **Job Card Updated**, depending on what actually occurred. The original describes a UI action rather than a business event. |
| "Invoice Put On Hold" | Yes | **Invoice Put On Hold** describes a business exception that has occurred. |
| "Row inserted into jobs table" | No | **Job Card Created.** The original describes a database operation rather than a business event. |

### A6. Risk, assumption or open question

| Statement | Mark | Reason |
|---|---|---|
| Drivers will use an Android phone app. | A | The case does not confirm which phones drivers have. Verify this with each depot. |
| The GPS company's API may not return odometer readings reliably. | R | This could affect service-due tracking. Farah only says the company claims to have an API. |
| What price difference between invoice and estimate should accounts accept? | Q | Accounts wants zero tolerance, while garages want 10% (Neha). A decision is required. |
| Each garage will have one person who logs in. | A | Farah says "one login each, I suppose", so this has not been confirmed. |
| Who approves when a depot manager is on leave? | Q | The case does not specify the approval fallback. |
| The Tally partner may not be able to make changes before next April. | R | This could delay integration because the partner only accepts change requests in April. |

### A7. Kinds of requirement

| Requirement | Kind | Reason |
|---|---|---|
| A supervisor can see every past job card for a truck. | Functional | It specifies system behaviour and supports investigation of repeat repairs (27%, Farah). |
| Vendor bank details are visible only to accounts. | NFR (Security) | It defines an access-control and security requirement. |
| Tally remains the system for payments. | Constraint | It restricts the solution because KFL already uses Tally for accounts (Farah). |
| Garages will email estimates as PDFs. | Assumption | The case says garages send estimates but does not confirm their format. |

### A8. INVEST

**Story 1:** "As a developer, I want a job_cards table so that I can store repairs."

- **V (Valuable):** It describes a technical implementation rather than a user benefit or business outcome.
- **N (Negotiable):** It prescribes a specific database table instead of leaving implementation open for discussion.
- **T (Testable):** "Store repairs" does not define what information must be stored or how success will be verified.

**Story 2:** "As a user, I want a fast and easy app so that maintenance is better."

- **V (Valuable):** "User" is not a specific role, and "better maintenance" is not a clear measurable benefit.
- **E (Estimable):** "Fast and easy" is too vague to estimate reliably.
- **S (Small):** An entire maintenance app could include many features and is too broad for one story.
- **T (Testable):** There are no measurable criteria for "fast", "easy" or "better".

**Story 3:** "As accounts, I want the full Tally integration with all vendor, invoice and payment flows."

- **I (Independent):** It depends on the Tally partner's April change window (Farah) and resolving duplicate vendor records (about 12%, Neha), so it is not independently deliverable as written.
- **E (Estimable):** "Full" and "all" leave the scope unclear.
- **S (Small):** Vendor, invoice and payment flows are large areas and should be split into smaller stories.
- **T (Testable):** "Full integration" does not define specific acceptance criteria or a pass/fail outcome.

### A9. Scrum, Kanban, Ready and Done

**1. Merged and tested, but Farah has not seen it. Is it done?**

Not necessarily. Merged code and passing tests show that implementation is complete, but the story must also meet the agreed Definition of Done and acceptance criteria. If sponsor review or demonstration is part of the team's agreed criteria, it is not done until that is completed. Otherwise, Farah's feedback should be captured as validation rather than automatically treated as a universal Definition of Done requirement.

**2. Garage issues arrive at random times after go-live: Scrum or Kanban?**

Kanban is a better fit because incoming issues are unpredictable and need continuous prioritisation. Kanban visualises work, limits work in progress and allows the team to respond as issues arrive. This also fits the restriction that after go-live there are "no changes … between 15 June and 30 September, except fixes" (Farah), allowing eligible fixes to flow continuously.

### A10. Delivery models and slicing

**1. Delivery model for the Tally integration**

Plan-driven (Waterfall-style) delivery is suitable for the Tally partner's integration work because the partner accepts change requests only in April (Farah). Scope and requirements must therefore be agreed and submitted within that window; missing it may delay the work until the next year. The rest of FleetCare can still be delivered iteratively.

**2. Walking skeleton and MVP**

- **Walking skeleton:** The thinnest end-to-end implementation that proves the main workflow can function.
  - *FleetCare example:* A basic job card flows from defect reporting through repair and truck release to invoice handling.
- **MVP:** The smallest usable release that delivers meaningful value and tests whether it can move a business outcome.
  - *FleetCare example:* Truck job-card history and service-due tracking, intended to help reduce overdue service from 35% to under 5% (Farah).
