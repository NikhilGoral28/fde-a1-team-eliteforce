---
id: KF-005
title: Approve an estimate above ₹25,000: depot manager and Farah
author: Siddhi Patil
reviewer: Prathmesh Jadhav
epic: Estimate approval
release: R2
moscow: Should
points: 5
nfr: [NFR-AUD-01, NFR-PERF-01]
status: Estimated
---

## Story
As a **depot manager**, I want **to approve an estimate from ₹25,000 to ₹1.5 lakh, and have Farah approve above ₹1.5 lakh, with each approval recorded**, so that **approvals stop moving to WhatsApp at night (Rohan) and the 1 to 2 day wait (Farah) falls, moving VOR from 4.5 toward 3.5 days (assumption)**.

## Acceptance criteria
- AC1 Given an estimate of ₹25,001, When I, the depot manager, approve it, Then the approval records me, the amount and the time, and the partner garage can start the work.
- AC2 Given an estimate of exactly ₹1.5 lakh (₹1,50,000), When it is sent for approval, Then it goes to the depot manager and not to Farah, because Farah approves above ₹1.5 lakh.
- AC3 Given an estimate of ₹1,50,001, When it is sent for approval, Then only Farah can approve it, and the depot manager cannot.
- AC4 Given an approver outside the band of an estimate (for example a depot manager on an estimate of ₹1,50,001), When he tries to approve it, Then it is refused and the estimate stays waiting.
- AC5 Given an estimate waiting for the depot manager, When the depot manager is on leave, Then the outcome follows Farah's answer to Q-03 (not decided: no test until answered).

## Open questions
- **Q-01** (₹25,000 exactly) is the lower edge of this band and is not decided.
- Q-03: who approves when a depot manager is on leave or Farah is travelling, and the wait limit.
- DEC-001: Nagpur uses ₹10,000.
- The ₹1.5 lakh edge is clear from Farah's words ("to ₹1.5 lakh", then "Above ₹1.5 lakh, me"); we ask Farah to confirm.

## Split
Split from *Approve an estimate by amount*. Pattern: **business rule variations** (see KF-004). This story is the middle and top bands.

## Trace
- Code: (empty until built)
- Tests: test_KF005_manager_approves_25001, test_KF005_exactly_150000_goes_to_manager, test_KF005_150001_only_farah, test_KF005_out_of_band_refused
- Release: R2
