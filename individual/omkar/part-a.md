## A1. FDE versus Ticket-taking Engineer

| Aspect | Ticket-taking Engineer | Forward Deployed Engineer (FDE) |
|---|---|---|
| Requirements | Works on predefined requirements. | Communicates with stakeholders to understand actual business needs. |
| Approach | Focuses on implementing the assigned feature. | Investigates the root cause before deciding on a solution. |
| Responsibility | Takes ownership of the assigned technical task. | Takes ownership of both technical delivery and business outcomes. |
### Reasons
1 A ticket taking engineer with reqquirements aspect he will work on only given requirement. beacause there is aseperate BA for gathering a requirement. and for FDE it will his own responsibility to understant business and gather requirements from clients.

2 A ticket taking engineer with with aspect of approach his responsibility will only to complet assgne task. where FDE will go to root cause before making a solution.

3 A ticket taking Engineer takes responsibility to complete given task . but FDE make sure that technical delivery meets all the clients requiremnets.
### When is the work considered done?

- **Ticket-taking Engineer:** When the assigned feature is implemented, tested and meets the acceptance criteria.
- **FDE:** When the delivered solution is validated with stakeholders and addresses the actual business problem.

### Example

A ticket-taking engineer would directly implement the photo-upload feature requested by Farah.

An FDE would first investigate the reasons behind truck downtime, repeat repairs and approval delays. Based on these findings, the FDE would determine whether the photo-upload feature is sufficient or additional workflow improvements are required.

The main difference is that a ticket-taking engineer focuses on completing the assigned task, while an FDE focuses on solving the underlying business problem.




## A2. Reading a Business

| Statement | Classification | Reason |
|---|---|---|
| Anything above ₹75,000 needs two quotes from garages. | Policy | It defines a mandatory rule for obtaining repair estimates. and there is meaning of the sentence itself its a rule . |
| Repeat repairs: 27%. | KPI | It measures the effectiveness of vehicle repairs and maintenance.it is likely to measure in percentsge. |
| Driver fills defect slip → supervisor opens job card → mechanic or garage repairs → supervisor releases truck. | Business Process | It represents the sequence of activities and responsibilities involved in completing a vehicle repair. |
| Garages get paid late, and two good garages in Nagpur have stopped taking our trucks. | Pain Point | Partner garages face delayed payments, while KFL loses access to reliable repair services. |
| Move customers' loads → collect freight charges. | Value Chain | It represents how KFL delivers value to its customers and generates revenue. |

### Stakeholders affected by the pain point

- Partner garages: Delayed payments affect their cash flow.
- KFL Fleet Operations: Losing reliable garages reduces available repair options and may increase truck downtime.




## A3. Interview Questions

### Question 1

**Original Question:** "Would a dashboard help?"

**Reason:** This is a leading and closed-ended question. It suggests a solution before understanding the actual problem and encourages the client to agree with it.

**Improved Question:** "Can you describe the last time you needed to check the status of an off-road truck? How did you obtain that information, and what difficulties did you face?"

### Question 2

**Original Question:** "The process is really slow, isn't it?"

**Reason:** This question assumes that the process is slow and encourages the client to agree without providing evidence about the actual delays.

**Improved Question:** "Thinking about the last major truck repair, can you walk me through the process from defect reporting to truck release? How long did each stage take, and where did you experience delays?"







## A4. Power-Interest Grid

| Stakeholder | Power | Interest | Classification | Reason |
|---|---|---|---|---|
| Internal Auditors | High | Low | Keep Satisfied | They influence financial compliance and require a clear record of who approved every expense. |
| Drivers | Low | High | Keep Informed | They are directly affected by the defect reporting process but have limited authority over project decisions. |
| Outside Tally Partner | High | Low | Keep Satisfied | They control the availability of Tally integration changes but are not directly involved in daily fleet operations. |
| Farah Sheikh | High | High | Manage Closely | As the project sponsor, she has decision-making authority and is responsible for improving fleet maintenance KPIs. |

### Most Likely Late-stage Blocker

In my assessment, the outside Tally partner is the most likely late-stage blocker because they only accept change requests in April. Missing this window could delay the Tally integration and affect the overall delivery plan.

To avoid this, I would involve the partner early, confirm integration requirements and align the project timeline with their availability.








## A5. Domain Events

| Given Statement | Status | Correct Domain Event | Reason |
|---|---|---|---|
| Approve Estimate | Incorrect | Estimate Approved | The original statement is a command, not an event that has already occurred. |
| WhatsApp photo sent | Incorrect | Defect Reported | Sending a photo describes a communication activity rather than the actual business event. |
| Truck Released | Correct | Truck Released | It represents a completed and meaningful business event. |
| Clicked Save on job card | Incorrect | Job Card Saved | Clicking a button is a UI action, whereas saving a job card represents a business record being saved. |
| Invoice Put On Hold | Correct | Invoice Put On Hold | It represents a meaningful change in the business status of an invoice. |
| Row inserted into jobs table | Incorrect | Job Card Created | Database insertion is a technical activity rather than a business event. |






## A6. Risk, Assumption or Open Question

| Statement | Classification | Reason |
|---|---|---|
| Drivers will use an Android phone app. | Assumption | Android device availability and driver willingness to use the app have not been confirmed. |
| The GPS company's API may not return odometer readings reliably. | Risk | Unreliable odometer readings could affect service scheduling and preventive maintenance. |
| What price difference between invoice and estimate should accounts accept? | Open Question | The acceptable difference requires clarification because accounts and garages have different expectations. |
| Each garage will have one person who logs in. | Assumption | The number of users required by each garage has not been confirmed. |
| Who approves when a depot manager is on leave? | Open Question | An alternative approval authority has not been defined. |
| The Tally partner may not be able to make changes before next April. | Risk | Limited availability of the Tally partner could delay integration and affect the delivery schedule. |




## A7. Kinds of Requirement

| Statement | Classification | Reason |
|---|---|---|
| A supervisor can see every past job card for a truck. | Functional Requirement | It defines a specific system capability that allows supervisors to access the truck's repair history. |
| Vendor bank details are visible only to accounts. | Non-functional Requirement (Security) | It restricts access to sensitive financial information and ensures that only authorized accounts users can view it. |
| Tally remains the system for payments. | Constraint | It limits the solution design by requiring the existing payment system to be retained. |
| Garages will email estimates as PDFs. | Assumption | The estimate format and communication method have not been confirmed with all partner garages. |




## A8. INVEST Principles

### Story 1

"As a developer, I want a job_cards table so that I can store repairs."

| Failed Principle | Reason |
|---|---|
| N - Negotiable | It specifies a database table instead of allowing the team to decide the implementation. |
| V - Valuable | It focuses on technical implementation without explaining the value to fleet operations or business users. |

### Story 2

"As a user, I want a fast and easy app so that maintenance is better."

| Failed Principle | Reason |
|---|---|
| V - Valuable | The intended business value is vague, and the actual user is not identified. |
| E - Estimable | The scope and expected functionality are unclear, making effort estimation difficult. |
| S - Small | It describes an entire application rather than a small, deliverable capability. |
| T - Testable | Terms such as "fast", "easy" and "better" have no measurable acceptance criteria. |

### Story 3

"As accounts, I want the full Tally integration with all vendor, invoice and payment flows."

| Failed Principle | Reason |
|---|---|
| I - Independent | It combines multiple integration workflows that could be delivered as separate stories. |
| E - Estimable | Integration requirements, dependencies and technical details are not sufficiently defined. |
| S - Small | The complete integration is too broad for a single user story. |
| T - Testable | Expected behaviour, data validation and integration failure conditions are not defined. |



## A9. Scrum, Kanban, Ready and Done

### 1. A story's code is merged and its tests pass, but Farah hasn't seen it. Is it "done"?

Not necessarily. Merged code and passing tests demonstrate technical completion, but they do not automatically confirm that the solution meets the agreed business requirements.
## Reason 
  From an FDE perspective, the delivered functionality should also be validated against the acceptance criteria and demonstrated to Farah or the relevant business stakeholder.

The story may satisfy the technical Definition of Done, but business validation is still pending.

### 2. After go-live, garages report issues at random times. Which fits this work better, Scrum or Kanban? Why?

Kanban is more suitable because garage issues arrive unpredictably and may have different levels of urgency.
## Reason
Kanban allows the team to continuously prioritize incoming issues, limit work in progress and resolve critical problems without waiting for the next sprint.

This helps reduce response time and minimize disruption to fleet operations.





## A10. Delivery Models and Slicing

### 1. Delivery Model for Tally Integration

**Delivery Model:** Predictive (Waterfall).

**Reason:** The outside Tally partner only accepts change requests in April (Farah). Therefore, integration requirements, dependencies and testing plans must be finalized in advance. Missing this fixed window could delay the integration.

For the overall FleetCare project, a hybrid delivery model is suitable because Tally integration requires predictive planning, while other features can be developed iteratively using Agile.

### 2. Walking Skeleton and MVP

#### Walking Skeleton

**Definition:** The smallest working end-to-end implementation of a business workflow.

**FleetCare Example:** Driver reports a defect → Supervisor opens a job card → Mechanic completes the repair → Supervisor releases the truck.

**Reason:** It validates the complete workflow, identifies integration gaps early and reduces technical risks before developing additional features.

#### Minimum Viable Product (MVP)

**Definition:** The smallest usable product that delivers measurable business value.

**FleetCare Example:** Digital defect reporting, repair history, estimate approvals and VOR tracking.

**Reason:** These features address delayed repairs, repeated faults and slow approvals. They support Farah's objective of reducing average VOR from 4.5 days to under 2 days (Farah), while allowing the team to collect feedback from actual users.
