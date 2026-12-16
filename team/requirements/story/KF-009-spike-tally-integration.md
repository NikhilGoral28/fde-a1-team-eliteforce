---
id: KF-009
title: Spike: what can Tally take without a change request?
author: Omkar Jadhav
reviewer: Prajwal Supekar
epic: Garage invoicing and payment
release: R1
moscow: Must
points: 3
nfr: [NFR-SUP-01, NFR-SUP-02]
status: Ready
---

## Story
As **Farah**, I want **a written finding, within a fixed time box, on what Tally can accept from FleetCare without a change request**, so that **we know before the April window whether R1 and R2 need the Tally partner, and garage payments (held 9 days (Neha)) are not blocked by a date we cannot move**.

## Acceptance criteria
- AC1 Given a time box of 2 working days (assumption), When it ends, Then a written note exists in the repository, whether or not every question is answered.
- AC2 Given the note, When Farah reads it, Then it answers: can Tally take a file of matched invoices or vendors without a change request; which changes need a change request; and how long the outside Tally partner needs after a request.
- AC3 Given the Tally partner does not answer within the time box, When the box ends, Then the note says what is unknown, who must answer, and describes a fallback in which accounts pays from a list exported from FleetCare.
- AC4 Given the note, When the team plans Sprint 2, Then it says plainly whether R1 and R2 can go ahead with no Tally change, yes or no.

## Open questions
- R-01: the Tally partner only takes change requests in April (Farah). Missing April means the next April (calculation).
- Who is the outside Tally partner's contact? Ask KFL IT.
- Q-10: duplicate vendors in Tally (about 12% (Neha)).

## Spike
Time-boxed research on the riskiest unknown we found: whether FleetCare can work with Tally before the April change window. **Box: 2 working days (assumption).** Output: a note, not code. If the answer is that R1 and R2 need no Tally change, the risk in R-01 closes for those releases.

## Trace
- Code: (empty until built)
- Tests: test_KF009_note_exists_after_box (checked by review, not code)
- Release: R1
