---
id: KF-004
title: Approve an estimate up to ₹25,000 before work starts
author: Sushant Sonawane
reviewer: Siddhi Patil
epic: Estimate approval
release: R1
moscow: Must
points: 5
nfr: [NFR-AUD-01, NFR-PERF-01]
status: Ready
---

## Story
As a **workshop supervisor**, I want **to approve an estimate up to ₹25,000 and have the approval recorded before the partner garage starts**, so that **no repair starts with no approval on record (15% of garage repairs had none (Neha))**.

## Acceptance criteria
- AC1 Given an estimate of ₹24,999 on a job card, When I approve it, Then the approval records me, the amount and the time, and the partner garage can start the work.
- AC2 Given an estimate of ₹25,001, When I try to approve it, Then I cannot, and it waits for the depot manager (KF-005).
- AC3 Given an estimate that has not been approved, When the partner garage tries to start work, Then it cannot start.
- AC4 Given an approved estimate, When an internal auditor opens the job card, Then he sees who approved it, the amount and the time (NFR-AUD-01).

## Open questions
- **Q-01: an estimate of exactly ₹25,000.** Farah's wording puts it with both the supervisor ("Up to ₹25,000") and the depot manager ("From ₹25,000"). No criterion is written for it until Farah answers. Do not guess.
- DEC-001: Rohan approves everything above ₹10,000 at Nagpur (Rohan). The ₹25,000 here is Farah's stated policy until she decides.
- Q-03: who approves when the supervisor is away.

## Split
Split from the larger story *Approve an estimate by amount*. Pattern: **business rule variations**. One story per approver band: this story (up to ₹25,000, supervisor), KF-005 (above ₹25,000: depot manager and Farah), and KF-006 (two quotes above ₹75,000).

## Trace
- Code: (empty until built)
- Tests: test_KF004_supervisor_approves_24999, test_KF004_25001_refused_to_supervisor, test_KF004_no_work_start_without_approval, test_KF004_auditor_sees_trail
- Release: R1
