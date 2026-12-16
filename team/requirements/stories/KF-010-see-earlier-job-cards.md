---
id: KF-010
title: See a truck's earlier job cards when opening a job card
author: Prajwal Supekar
reviewer: Nikhil Goral
epic: Workshop
release: R2
moscow: Should
points: 5
nfr: [NFR-PERF-01, NFR-SCAL-01]
status: Estimated
---

## Story
As a **workshop supervisor**, I want **to see all earlier job cards for a truck when I open a new one**, so that **I spot a repeat repair before work starts (27% of repairs repeat (Farah), target 10%)**.

## Acceptance criteria
- AC1 Given a truck with 3 earlier job cards, When I open a new job card for it, Then all 3 are shown, newest first, with the fault, the date, the garage and whether it was a repeat.
- AC2 Given the same truck had a repair released 29 days ago, When I open a new job card, Then the earlier repair is marked as inside the 30 days of a repeat repair (a possible repeat).
- AC3 Given the same truck had a repair released 31 days ago, When I open a new job card, Then the earlier repair is shown but not marked as a possible repeat.
- AC4 Given a truck with no earlier job card in FleetCare (a new truck, or history still on paper in the depot files), When I open a new job card, Then it says there are no earlier job cards in FleetCare.
- AC5 Given a possible repeat is marked, When I decide the fault is not the same, Then I can clear the mark and my decision is recorded with my name.

## Open questions
- **Q-14:** a repair released exactly 30 days earlier: is it inside "within 30 days"? Not decided, so no criterion is written for day 30.
- Q-05: how the 27% was counted, and what "same fault" means, when slips are free text on paper.
- Paper history in the depot job card files (Farah) is not in FleetCare until it is loaded. Loading it is a separate backlog item.

## Trace
- Code: (empty until built)
- Tests: test_KF010_shows_all_earlier_job_cards, test_KF010_29_days_marked_possible_repeat, test_KF010_31_days_not_marked, test_KF010_no_history_message, test_KF010_supervisor_clears_mark
- Release: R2
