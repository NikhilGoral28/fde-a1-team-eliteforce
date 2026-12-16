# FleetCare for Konkan Freight Lines (KFL)

**Assignment 1, Team Eliteforce** (repository `fde-a1-team-eliteforce`; the brief asks for a team number, so confirm the repo name with the trainer).

## Team and roles

Roles below are proposed from the assignment's role list (Section 4.6). The team has six members, so the sixth role is a supporting one. Confirm or change them in a pull request.

| Name | GitHub | Role | Owns |
|---|---|---|---|
| Nikhil Goral | `NikhilGoral28` | Repo lead | Repository, pull request rules, README, traceability, individual pull requests, final tag |
| Sushant Sonawane | `SONAWANE-SUSHANT` | Domain lead | C1: event storming and bounded contexts |
| Siddhi Patil | `siddhi-patil-06` | Glossary lead | C2: glossary and AI review |
| Prathmesh Jadhav | `Prathmesh-Jadhao` | Planning lead | C3: story map and release plan; C6: backlog and Sprint 1 |
| Omkar Jadhav | `Omkarj240303` | NFR lead | C5: NFRs and decision note |
| Prajwal Supekar | `Prajwal-Supekar` | Team member (quality and traceability support) | Checks quotes and cross-references |

## KFL's real problem and our plan

KFL asked for an app so drivers can upload breakdown photos. Behind that request, trucks stand idle for 4.5 days on average per major repair (Farah), about 260 such repairs a month (Farah), at roughly ₹18,000 of lost revenue per truck per day (Farah): about ₹2.1 crore a month (calculation). 27% of repairs are repeats because nobody can see a truck's history (Farah), estimates wait a day or two for approval (Farah), 15% of garage repairs had no approval on record (Neha), and about 30% of garage invoices do not match the approved estimate (Farah), so garages are paid late and two have left (Farah).
Our plan is five small releases. R1 is a walking skeleton that takes one job card through every step. R2 is the first release that moves a KPI: it puts approvals on the record and cuts the wait for them, moving VOR from 4.5 to 3.5 days (assumption). R3 to R5 add service planning, invoice clearing and the fleet view, around the dates Farah gave: in use by 1 June, no changes from 15 June to 30 September except fixes, and the Tally partner's April window. We ask Farah for one decision, in `DEC-001`: who approves estimates up to what amount.

## Team files

| File | What it is | Owner |
|---|---|---|
| [team/discovery/interview-notes.md](team/discovery/interview-notes.md) | Merged pain points, goals, requests and needs | Repo lead |
| [team/discovery/stakeholders.md](team/discovery/stakeholders.md) | Stakeholder map and the two most likely blockers | Repo lead |
| [team/discovery/process-as-is.md](team/discovery/process-as-is.md) | As-is swimlane map, three worst delays | Repo lead |
| [team/discovery/process-to-be.md](team/discovery/process-to-be.md) | To-be swimlane map and every change | Repo lead |
| [team/discovery/users.md](team/discovery/users.md) | Personas, sizing, concurrency | Repo lead |
| [team/discovery/merge-log.md](team/discovery/merge-log.md) | 18 differences found in six individual files and how we settled them | Repo lead |
| [team/discovery/open-questions.md](team/discovery/open-questions.md) | Risks, assumptions and questions | Repo lead |
| [team/domain/event-storming.md](team/domain/event-storming.md) | Events, commands, policies, hot spots | Domain lead |
| [team/domain/bounded-contexts.md](team/domain/bounded-contexts.md) | Contexts, context map, electric trucks | Domain lead |
| [team/domain/ai-glossary-review.md](team/domain/ai-glossary-review.md) | Review of the AI draft glossary | Glossary lead |
| [team/domain/glossary.md](team/domain/glossary.md) | Corrected glossary and roles | Glossary lead |
| [team/requirements/story-map.md](team/requirements/story-map.md) | Backbone and 27 story titles | Planning lead |
| [team/requirements/release-plan.md](team/requirements/release-plan.md) | Five releases and fixed dates | Planning lead |
| [team/requirements/stories/](team/requirements/stories/) | 10 user stories | Everyone |
| [team/requirements/nfr.md](team/requirements/nfr.md) | 11 non-functional requirements | NFR lead |
| [team/requirements/decisions/DEC-001-approval-threshold.md](team/requirements/decisions/DEC-001-approval-threshold.md) | Decision note for Farah | NFR lead |
| [team/requirements/backlog.md](team/requirements/backlog.md) | Estimates, priorities, Sprint 1, forecast | Planning lead |
| [team/requirements/traceability.md](team/requirements/traceability.md) | Story to criteria, NFRs, tests, release | Repo lead |

## Stories: who wrote and who reviewed

Authors and reviewers below are the plan. The Git history and pull requests are the record, and the table must be corrected to match them before the tag. The brief expects 10 story files for a team of five. With six members, four members write two stories and two write one.

| Story | Title | Author | Reviewer |
|---|---|---|---|
| KF-001 | Hand in a defect slip with photos | Nikhil Goral | Sushant Sonawane |
| KF-002 | Open a job card from a defect slip | Nikhil Goral | Sushant Sonawane |
| KF-003 | Send a job to a partner garage, receive its estimate | Sushant Sonawane | Siddhi Patil |
| KF-004 | Approve an estimate up to ₹25,000 | Sushant Sonawane | Siddhi Patil |
| KF-005 | Approve above ₹25,000: depot manager and Farah | Siddhi Patil | Prathmesh Jadhav |
| KF-006 | Require two quotes above ₹75,000 | Siddhi Patil | Prathmesh Jadhav |
| KF-007 | Release a truck once signed fit to drive | Prathmesh Jadhav | Omkar Jadhav |
| KF-008 | Match a garage invoice to the approved estimate | Prathmesh Jadhav | Omkar Jadhav |
| KF-009 | Spike: what can Tally take without a change request? | Omkar Jadhav | Prajwal Supekar |
| KF-010 | See a truck's earlier job cards | Prajwal Supekar | Nikhil Goral |

## Unfinished, and why

- **Glossary "Checked by"** is "pending" on every row: a teammate who did not write the glossary must check each quote against the case pack.
- **Estimates in `backlog.md`** are first-pass numbers. The team still has to run planning poker and confirm them.
- **DEC-001** is blank by design: the decision is Farah's.
- **Open questions**: Q-01 (exactly ₹25,000), Q-03, Q-04, Q-06 and Q-14 are not answered. No criterion is written for those edges.
- **Pull requests:** the C0 to C6 files were drafted in one pass. Each must go in through a branch and a pull request, reviewed and merged by someone other than its author.
- **Presentation (C7):** not yet rehearsed. Every member must speak.
- **Part B individual files** are left as submitted. Two members' file names differ from Section 3.2 (see `merge-log.md`).
