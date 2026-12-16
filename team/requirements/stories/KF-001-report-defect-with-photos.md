---
id: KF-001
title: Hand in a defect slip with photos from the phone
author: Nikhil Goral
reviewer: Sushant Sonawane
epic: Workshop
release: R1
moscow: Must
points: 8
nfr: [NFR-PERF-01, NFR-AVAIL-01, NFR-AVAIL-02, NFR-SEC-02]
status: Ready
---

## Story
As a **driver**, I want **to hand in a defect slip with photos from my phone, even with no mobile network**, so that **the workshop supervisor can open the job card without me waiting at the desk (25 minutes for one driver (shadowing)) and the repair starts sooner (VOR 4.5 days to under 2 (Farah))**.

## Acceptance criteria
- AC1 Given a driver at the Nashik depot with a mobile network, When he hands in a defect slip for his truck with one or more photos, Then the slip is recorded against that truck with his name and the time, the workshop supervisor of that depot can see it, and the driver is told it was received.
- AC2 Given a driver on the Nagpur–Raipur highway with no mobile network for an hour (Rohan), When he hands in a defect slip, Then it is kept on his phone and reaches the workshop supervisor within 5 minutes of signal returning (A-07), and he is told it has not been delivered yet until then.
- AC3 Given a defect slip kept on the phone while offline, When signal returns and the phone sends it twice because the signal drops and returns, Then the workshop supervisor sees one defect slip, not two.
- AC4 Given a partner garage login or any role other than driver, When it tries to hand in a defect slip for a truck, Then it is refused. (Only a driver hands one in.)

## Open questions
- A-02: the case does not say what phone drivers have. Check before building.
- Q-11: how often does a driver hand in a defect slip? Sizing only.
- Q-14: the slip is paper today. FleetCare keeps the name "defect slip" (assumption).
- What counts as a breakdown (the truck can't move) versus a smaller fault is not decided here. The supervisor decides after reading the slip.

## Before
This story rewrites AI draft 1, which read:

> As a user, I want to upload breakdown photos in an intuitive interface, so that repairs are faster.
> Given the user is logged in, When they click "Upload", Then the camera opens.

INVEST letters it failed:
- **V (Valuable):** "user" is not a role in the glossary, and "repairs are faster" has no KPI or number.
- **N (Negotiable):** clicking Upload and the camera opening fix the screen before anyone has talked to a driver.
- **T (Testable):** "intuitive" cannot be tested, and there is one criterion with no unhappy path (no network, duplicate sends).
- **E (Estimable):** nothing says what happens with no signal, how many photos, or who receives the report, so the team cannot size it.

## Size
Why 8: offline keep-and-send, photos, and a phone build that must run on drivers' phones (A-02). The biggest story in R1.

## Trace
- Code: (empty until built)
- Tests: test_KF001_slip_with_photos_reaches_supervisor, test_KF001_offline_slip_delivered_after_signal, test_KF001_duplicate_send_makes_one_slip, test_KF001_non_driver_refused
- Release: R1
