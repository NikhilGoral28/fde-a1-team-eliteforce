# Part A – Concept Check

**Name:** Prajwal  
**Project:** FleetCare for Konkan Freight Lines (KFL)  
**Submission path:** `individual/prajwal/part-a.md`

---

## A1. FDE versus ticket-taker

Here are three main differences:

1. A ticket-taking engineer usually works on the task given by the client. An FDE first tries to understand the actual problem the client is facing.
2. A ticket-taking engineer mainly focuses on completing assigned tickets. An FDE talks to users, observes their work and helps decide what should be built.
3. A ticket-taking engineer checks whether the requested feature works. An FDE also checks whether the solution is useful to the business.

**When is the work done?** A ticket-taking engineer is done when the ticket is completed as requested. An FDE considers the work done when the real problem has been addressed and the users can get the expected result.

## A2. Reading a business

1. **Policy** – “Anything above ₹75,000 needs two quotes from garages.” This is a rule that employees must follow.
2. **KPI** – “Repeat repairs: 27%.” This is a number used to measure how well repairs are being managed.
3. **Business process** – “Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck.” These are the steps followed to complete a repair.
4. **Pain point** – “Garages get paid late, and two good garages in Nagpur have stopped taking our trucks.” Garages face delayed payments, while KFL's operations team faces a shortage of trusted repair partners.
5. **Value chain** – “Move customers' loads → collect freight charges.” These are the main activities through which KFL provides its service and earns money.

## A3. Interview questions

**Weak question 1 (exact wording):** “Is six days normal?”

- **What is wrong:** This question can be answered with just yes or no. It does not help us understand what caused the delay.
- **My improved question:** “Can you take me through the last repair that kept a truck off the road for several days? What happened from the time the driver reported the problem until the truck was ready again?”

**Weak question 2 (exact wording):** “The process is really slow, isn't it?”

- **What is wrong:** This question already suggests that the process is slow, so it may influence the answer.
- **My improved question:** “Please describe the most recent repair approval that took longer than expected. Where was it waiting, and what caused the delay?”

## A4. Power-interest grid

- **Internal auditors – Manage closely:** Their audit requirements are important, and they need to see clear records of who approved each expense.
- **Drivers – Keep informed:** Drivers will use the system to report defects, so they need clear instructions and updates. However, they are not the main decision-makers.
- **Outside Tally partner – Keep satisfied:** The partner is important for Tally changes, but does not need to be involved in every daily FleetCare decision.
- **Farah – Manage closely:** Farah is the project sponsor and has strong influence over the project and its success.

**Who may block the project late?** The outside Tally partner is a possible late blocker. They accept change requests only in April, so missing that window could delay the Tally integration.

## A5. Domain events

A domain event tells us that an important business activity has happened. It is usually written in the past tense.

1. **“Approve Estimate” – Not correct.** This sounds like an instruction. A better event name is **“Estimate Approved”**, because it records what happened.
2. **“WhatsApp photo sent” – Not a good domain event.** It focuses on the app used instead of the business activity. A better name is **“Defect Photo Received.”**
3. **“Truck Released” – Correct.** It records that the truck has been checked and released for use.
4. **“Clicked Save on job card” – Not correct.** This describes a button click. A better event is **“Job Card Created”** or **“Job Card Updated.”**
5. **“Invoice Put On Hold” – Correct.** It records an important accounts decision about an invoice.
6. **“Row inserted into jobs table” – Not correct.** This is a database activity, not a business event. A better event is **“Job Card Created.”**

## A6. Risk, assumption or open question?

1. **A – Assumption:** “Drivers will use an Android phone app.” We are expecting this to be true, but it still needs confirmation.
2. **R – Risk:** “The GPS company's API may not return odometer readings reliably.” If this happens, service tracking may become inaccurate.
3. **Q – Open question:** “What price difference between invoice and estimate should accounts accept?” KFL has not yet confirmed this rule.
4. **A – Assumption:** “Each garage will have one person who logs in.” This is an expectation about garage users that needs checking.
5. **Q – Open question:** “Who approves when a depot manager is on leave?” The team needs to clarify the backup approval process.
6. **R – Risk:** “The Tally partner may not be able to make changes before next April.” This could delay the integration.

## A7. Kinds of requirement

1. **Functional:** “A supervisor can see every past job card for a truck.” This tells us what the system should allow a supervisor to do.
2. **NFR (Non-Functional Requirement):** “Vendor bank details are visible only to accounts.” This is a security requirement about who can access sensitive information.
3. **Constraint:** “Tally remains the system for payments.” This is a fixed condition that limits how we design the solution.
4. **Assumption:** “Garages will email estimates as PDFs.” This is an expected way of working, but it has not been confirmed.

## A8. INVEST

INVEST stands for **Independent, Negotiable, Valuable, Estimable, Small and Testable**.

1. **“As a developer, I want a job_cards table so that I can store repairs.”**
   - **V – Valuable:** It describes a technical task, not a clear benefit for a KFL user.
   - **N – Negotiable:** It decides the database design instead of explaining the need and leaving room for the team to choose a solution.

2. **“As a user, I want a fast and easy app so that maintenance is better.”**
   - **V – Valuable:** The user and the actual benefit are not clear.
   - **E – Estimable:** Words like “fast” and “easy” do not explain enough work for the team to estimate it.
   - **S – Small:** Asking for an entire app is too large for one story.
   - **T – Testable:** There are no clear measures for what “fast”, “easy” or “better” mean.

3. **“As accounts, I want the full Tally integration with all vendor, invoice and payment flows.”**
   - **I – Independent:** Vendor, invoice and payment functions may depend on one another.
   - **E – Estimable:** The scope is too broad to estimate confidently as one item.
   - **S – Small:** It combines several large pieces of work into one story.
   - **T – Testable:** It does not explain which exact Tally actions or results must work.

## A9. Scrum, Kanban, Ready and Done

1. **Is the story done?** Not necessarily. Merged code and passing tests are good, but the agreed acceptance criteria must also be satisfied. If Farah's review is part of those criteria, the story is not fully done until she has reviewed it.
2. **Kanban is a better fit after go-live.** Garages may report problems at any time, and the work arrives unpredictably. Kanban helps the team handle issues as they come in and set priorities without waiting for the next sprint.

## A10. Delivery models and slicing

1. **Tally integration – Plan-driven delivery for the fixed April window.** The partner accepts changes only in April, so the requirements and dependencies should be prepared in advance. The integration can then be completed and tested during the available window. Other FleetCare work can still be delivered in smaller iterations.
2. **Walking skeleton:** A very small working version that connects the main parts of a system. **FleetCare example:** A driver submits a defect and the supervisor can see it in a basic job list.
3. **MVP (Minimum Viable Product):** The smallest useful version that solves a real user problem. **FleetCare example:** Drivers can report defects, supervisors can create job cards and track repairs, and estimates can go through a basic approval process at one depot.
