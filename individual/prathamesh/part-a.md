# Part A - Concept Check

## A1. FDE versus Ticket-Taker

| Ticket-taking engineer | Forward Deployed Engineer |
|---|---|
| Works on requirements already given to them. | Understands the client's problem before defining the requirements. |
| Mainly focuses on developing the requested functionality. | Focuses on whether the functionality will actually solve the client's problem. |
| Measures success based on feature completion. | Measures success based on the value delivered to the business. |

For a ticket-taking engineer, the work is done when the assigned feature is developed, tested and delivered.

For an FDE, the work is successful when the solution addresses the actual business problem and delivers the expected outcome.

In FleetCare, uploading breakdown photos is the requested feature, but reducing vehicle downtime is the actual business need.

## A2. Reading a Business

| Statement | Classification | Reason |
|---|---|---|
| Anything above ₹75,000 (Farah) needs two garage quotes. | Policy | It is a business rule that must be followed. |
| Repeat repairs: 27% (Farah). | KPI | It measures repair effectiveness. |
| Driver fills defect slip, supervisor opens job card, mechanic or garage repairs and supervisor releases truck. | Business process | It explains the sequence of activities involved in repairing a truck. |
| Garages get paid late, and two garages in Nagpur have stopped accepting trucks (Farah). | Pain point | Delayed payments affect the garages and create repair difficulties for KFL. |
| Move customers' loads and collect freight charges. | Value chain | It explains how KFL provides value to customers and earns revenue. |

The pain point is mainly experienced by partner garages and KFL's fleet operations team.

## A3. Interview Questions

### Question 1

**Original:** "Would a dashboard help?"

**What is wrong:** The engineer is directly suggesting a solution without understanding why the client needs better visibility.

**Improved question:** Tell me about the last time you needed to check which trucks were off road. How did you get that information?

### Question 2

**Original:** "The process is really slow, isn't it?"

**What is wrong:** This question already assumes the process is slow and encourages Farah to agree rather than explain the problem.

**Improved question:** Can you walk me through the last repair that took longer than expected and explain where the delay happened?

## A4. Power-Interest Grid

| Stakeholder | Power | Interest | Quadrant | Reason |
|---|---|---|---|---|
| Internal auditors | High | Low | Keep satisfied | They can raise compliance concerns but are not involved in everyday repair activities. |
| Drivers | Low | High | Keep informed | They will use the system regularly but have limited decision-making authority. |
| Outside Tally partner | High | Low | Keep satisfied | The team depends on them for Tally changes, but they are not directly involved in KFL's daily fleet operations |
| Farah | High | High | Manage closely | She is the project sponsor and is responsible for improving fleet operations. |

I think the outside Tally partner is most likely to block the project at a later stage because they accept change requests only in April (Farah). If the team misses this opportunity, the accounting integration may get delayed.

## A5. Domain Events

| Given statement | Correct or incorrect | Corrected event | Reason |
|---|---|---|---|
| Approve Estimate | Incorrect | Estimate Approved | It is a command, not a completed event. |
| WhatsApp photo sent | Incorrect | Defect Reported | The actual business event is the reporting of a defect. |
| Truck Released | Correct | - | It represents a completed workshop activity. |
| Clicked Save on job card | Incorrect | Job Card Recorded | Clicking a button is a technical action rather than a business event. |
| Invoice Put On Hold | Correct | - | It represents an important event in the invoice process. |
| Row inserted into jobs table | Incorrect | Job Card Opened | A database operation does not describe the actual business activity. |

## A6. Risk, Assumption or Open Question

| Statement | Type | Reason |
|---|---|---|
| Drivers will use an Android phone app. | A | We do not know which phones the drivers use. |
| GPS API may not return reliable odometer readings. | R | Incorrect readings could affect service scheduling. |
| What price difference should accounts accept? | Q | Accounts and garages have different expectations. |
| Each garage will have one person who logs in. | A | Farah suggested this but has not confirmed it. |
| Who approves when a depot manager is on leave? | Q | An alternative approving authority has not been defined. |
| Tally partner may not make changes before next April. | R | This could delay the integration work. |

## A7. Kinds of Requirements

| Requirement | Type | Reason |
|---|---|---|
| Supervisor can see every past job card for a truck. | Functional | It describes what the system should allow the supervisor to do. |
| Vendor bank details are visible only to accounts. | NFR | It is related to data security and access control. |
| Tally remains the system for payments. | Constraint | We must work with the existing accounting system. |
| Garages will email estimates as PDFs. | Assumption | The case does not confirm how garages will submit estimates. |

## A8. INVEST

### Story 1: As a developer, I want a job_cards table so that I can store repairs.

- **N – Negotiable:** It directly specifies a database table instead of allowing the team to decide the implementation.
- **V – Valuable:** It focuses on storing data rather than explaining the benefit to a business user.

### Story 2: As a user, I want a fast and easy app so that maintenance is better.

- **V – Valuable:** The actual user and business benefit are unclear.
- **E – Estimable:** The team cannot estimate the work because the requirements are unclear.
- **S – Small:** Developing an entire application is too much work for one story.
- **T – Testable:** There is no clear measurement for fast, easy or better.

### Story 3: As accounts, I want the full Tally integration with all vendor, invoice and payment flows.

- **I – Independent:** It depends on the outside Tally partner and combines several integration activities.
- **E – Estimable:** The integration requirements and capabilities are not fully known.
- **S – Small:** Vendor, invoice and payment integration should be divided into smaller stories.
- **T – Testable:** It does not clearly define the expected result of each integration activity.

## A9. Scrum, Kanban, Ready and Done

**1.** From an FDE perspective, I would not consider the story fully validated yet. The code and tests may be complete, but we still need to check whether the delivered functionality meets Farah's business requirements. Its formal Done status depends on the agreed Definition of Done.

**2.** I would prefer Kanban because garage issues can arrive at any time after go-live. Kanban allows the team to continuously prioritize and resolve incoming issues instead of waiting for another sprint.

## A10. Delivery Models and Slicing

**1.** I would use a hybrid delivery model for Tally integration. The integration requirements and dependencies need to be planned in advance because the Tally partner accepts change requests only in April (Farah). The internal development and testing can be done iteratively.

**2. Walking Skeleton:** A basic working version that covers the complete business process from start to finish.

Example: Reporting a defect, opening a job card, approving an estimate, recording the repair, releasing the truck and checking the garage invoice.

**MVP:** The smallest usable version of the product that delivers measurable business value.

Example: Digital job cards, repair history and estimate approval tracking that help reduce average VOR from 4.5 days (Farah) to under two days (Farah).