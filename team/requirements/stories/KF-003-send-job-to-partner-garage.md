---
id: KF-003
title: Send a job to a partner garage and receive its estimate
author: Sushant Sonawane
reviewer: Siddhi Patil
epic: Workshop
release: R1
moscow: Must
points: 3
nfr: [NFR-PERF-01, NFR-SEC-02]
status: Ready
---

## Story
As a **workshop supervisor**, I want **to send a big job to a partner garage and see its estimate on the job card**, so that **the estimate can be approved without chasing a photo on WhatsApp (estimates sit a day or two (Farah))**.

## Acceptance criteria
- AC1 Given a job card for a job that is big or needs a skill KFL lacks (Farah), When I send it to a partner garage from the list of KFL's partner garages, Then the job card shows that garage and that it is waiting for an estimate.
- AC2 Given a job card sent to a partner garage, When that garage signs in with its own login and sends an estimate with an amount, Then the estimate is on that job card and I can see the amount and the garage.
- AC3 Given two partner garages, When one garage tries to open the other garage's job card, Then it is refused (NFR-SEC-02).
- AC4 Given a garage sends an estimate with no amount, When it submits, Then it is not accepted and the garage is told an amount is needed.
- AC5 Given a garage that is not on KFL's list of partner garages, When I try to send a job to it, Then I cannot.

## Open questions
- Q-10: who owns the one list of partner garages? About 12% of vendor records in Tally are duplicates (Neha), so the list cannot be copied from Tally as it is.
- A-01: one login per partner garage (Farah, "I suppose").

## Trace
- Code: (empty until built)
- Tests: test_KF003_send_to_garage_shows_waiting, test_KF003_estimate_lands_on_job_card, test_KF003_cross_garage_refused, test_KF003_estimate_needs_amount, test_KF003_unlisted_garage_refused
- Release: R1
