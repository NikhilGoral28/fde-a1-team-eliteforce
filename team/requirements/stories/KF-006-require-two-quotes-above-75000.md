---
id: KF-006
title: Require two quotes above ₹75,000 before approval
author: Siddhi Patil
reviewer: Prathmesh Jadhav
epic: Estimate approval
release: R2
moscow: Should
points: 3
nfr: [NFR-AUD-01]
status: Estimated
---

## Story
As a **workshop supervisor**, I want **the system to stop an approval above ₹75,000 until two quotes from garages are on the job card**, so that **I follow Farah's rule and audit finds the evidence with the approval**.

## Acceptance criteria
- AC1 Given an estimate of ₹75,001 with only one quote on the job card, When an approver tries to approve it, Then the approval cannot be recorded and the job card says two quotes are needed.
- AC2 Given an estimate of exactly ₹75,000, When it is sent for approval, Then no second quote is required, because the rule is "above ₹75,000".
- AC3 Given an estimate of ₹75,001 with two quotes from two different partner garages, When an approver approves it, Then the approval is recorded with both quotes shown.
- AC4 Given two quotes from the same partner garage, When the supervisor adds them, Then they count as one quote.

## Open questions
- Does an estimate that comes from a partner garage count as one of the two quotes? Farah says "two quotes from garages" (Farah), not whether the first estimate is one of them. Ask Farah.
- The two-quote rule sits inside the depot manager band, so it applies together with KF-005.

## Split
Split from *Approve an estimate by amount*. Pattern: **business rule variations** (see KF-004). This story is the evidence rule above ₹75,000.

## Trace
- Code: (empty until built)
- Tests: test_KF006_one_quote_blocks_75001, test_KF006_75000_needs_no_second_quote, test_KF006_two_garages_pass, test_KF006_same_garage_counts_once
- Release: R2
