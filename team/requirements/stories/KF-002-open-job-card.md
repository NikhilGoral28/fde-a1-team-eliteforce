---
id: KF-002
title: Open a job card from a defect slip
author: Nikhil Goral
reviewer: Sushant Sonawane
epic: Workshop
release: R1
moscow: Must
points: 3
nfr: [NFR-PERF-01, NFR-AUD-02, NFR-AVAIL-02]
status: Ready
---

## Story
As a **workshop supervisor**, I want **to open a job card from a driver's defect slip, tied to the truck**, so that **I stop copying slips into the paper register and the repair starts sooner (VOR 4.5 days to under 2 (Farah))**.

## Acceptance criteria
- AC1 Given a defect slip for truck X at my depot, When I open a job card from it, Then the job card shows the truck, the driver, the depot, the photos, the time of the slip and my name.
- AC2 Given a job card has been opened from a defect slip, When another workshop supervisor tries to open a second job card from the same slip, Then no second job card is made and he is shown the first one.
- AC3 Given a job card, When anyone changes its status, Then the change is logged with the user and the time (NFR-AUD-02).
- AC4 Given 125 users online between 07:00 and 10:00 in a monsoon month, When a supervisor opens a job card, Then it completes in under 2 seconds for 95% of openings (NFR-PERF-01).

## Open questions
- Does every defect slip become a job card? Most job cards are small: lights, tyres, a leaking pipe (Farah). Assumed yes for R1.

## Size
This is the team's reference story (3 points): everyone understands opening a job card, and it is small, clear and testable.

## Trace
- Code: (empty until built)
- Tests: test_KF002_job_card_from_slip, test_KF002_second_open_shows_first, test_KF002_status_change_logged, test_KF002_peak_load_under_2s
- Release: R1
