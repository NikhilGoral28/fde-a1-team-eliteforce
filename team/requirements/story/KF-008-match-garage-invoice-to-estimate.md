---
id: KF-008
title: Match a garage invoice to the approved estimate
author: Prathamesh Jadhao
reviewer: Omkar Jadhav
epic: Garage invoicing and payment
release: R1
moscow: Must
points: 5
nfr: [NFR-PERF-02, NFR-SEC-01, NFR-SCAL-01]
status: Estimated
---

## Story

As **accounts**, I want **to check a garage invoice against the approved estimate recorded on its job card, identify differences and put unmatched invoices on hold**, so that **matching invoices can proceed through the existing payment process and the current clearance time of about 9 days (Neha) for held invoices can be reduced**.

## Acceptance criteria

- AC1 Given a garage invoice linked to a job card with a recorded approved estimate and matching amounts and recorded work details, When accounts checks the invoice, Then it is marked as matched and ready for the existing payment process, without marking it as paid or sending it automatically to Tally.
- AC2 Given a garage invoice contains extra parts or different labour compared with the approved estimate, When accounts checks the invoice, Then it is put on hold with the differences recorded, even if the total amount is unchanged.
- AC3 Given a garage invoice is ₹1 above the approved estimate (assumption: boundary test value), When accounts checks the invoice, Then it is put on hold in accordance with the current zero-tolerance rule (Neha).
- AC4 Given a garage invoice has no recorded approved estimate or insufficient information to establish a match, When accounts checks the invoice, Then it is put on hold with the reason recorded and is not marked ready for payment.
- AC5 Given a user outside accounts requests access to vendor bank details, When access is attempted, Then access to those details is denied (NFR-SEC-01).

## Open questions

- **Q-04:** Accounts currently applies zero tolerance (Neha), while garages want a tolerance of 10% (Neha). The current rule remains in effect until a different rule is agreed.
- **A-04:** R1 assumes a garage invoice linked to a single job card. Confirm with accounts whether monthly invoices can cover several job cards.
- **Q-08:** Confirm with accounts and internal auditors how an invoice with no recorded prior approval should be resolved. It must not be automatically cleared through retrospective approval.
- **Q-10:** Confirm the identifier that links a garage invoice to the correct job card and the ownership of partner garage/vendor records.
- **Invoice matching details:** Confirm with accounts how parts and labour are represented in estimates and invoices, and what information is required to establish a match. Comparing the recorded work details in R1 is a proposed acceptance rule to validate with accounts.
- **KF-009:** Validate the controlled handover of matched invoices to the existing payment process. Automatic Tally integration is outside this story.

## Dependencies

- KF-002: the relevant job card must exist.
- KF-003 and KF-004: the partner garage estimate and its approval must be recorded for the R1 approval path.
- R1 supporting capabilities: valid partner garage records, accounts access and a controlled invoice handover.
- R1 scope assumes a single-job-card invoice with comparable recorded work details. Consolidated invoices and further integration require confirmation and separate sizing where needed.
- Garage invoices must comply with the GST invoice requirement (Farah). Detailed GST validation is outside this story until accounts confirms the required checks.

The initial estimate of 5 points (assumption) is subject to team planning poker and validation of the invoice-matching scope.

## Before

This story rewrites AI draft 2 from the assignment:

> As the system, I want to sync all invoices with Tally, so that accounts is happy.
> Given an invoice, When it is saved, Then it goes to Tally.

INVEST letters the draft failed:

- **I (Independent):** the proposed sync depends on the capabilities of Tally and an outside partner.
- **N (Negotiable):** it commits to synchronization before confirming how accounts needs matched invoices handed over.
- **V (Valuable):** the system is not the business beneficiary, and the benefit does not identify a measurable improvement for accounts or garages.
- **E (Estimable):** the Tally interface, invoice structure and integration effort are unknown.
- **S (Small):** synchronizing all invoices is too broad for a small, clearly bounded story.
- **T (Testable):** the acceptance criterion does not define successful transfer, how to verify it, or how mismatched invoices and failures should be handled.

## Trace

- Code: (empty until built)
- Tests: test_KF008_matching_invoice_listed_ready, test_KF008_extra_parts_goes_on_hold, test_KF008_one_rupee_difference_held, test_KF008_no_approval_held, test_KF008_insufficient_matching_information_held, test_KF008_bank_details_hidden_from_non_accounts
- Release: R1
