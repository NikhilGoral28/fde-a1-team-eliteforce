---
id: KF-007
title: Release a truck once it is signed fit to drive
author: Prathamesh Jadhao
reviewer: Omkar Jadhav
epic: Workshop
release: R1
moscow: Must
points: 3
nfr: [NFR-AUD-02, NFR-PERF-01, NFR-AVAIL-02]
status: Estimated
---

## Story

As a **workshop supervisor**, I want **to record that a truck has been checked and signed fit to drive after its repair is completed**, so that **dispatch has reliable truck availability information and Farah has the release records needed to measure VOR against the current average of 4.5 days (Farah) and the target of under 2 days (Farah)**.

## Acceptance criteria

- AC1 Given a job card with repair completion recorded, When the workshop supervisor checks the truck and signs it fit to drive, Then the job card shows the truck as released and records the supervisor's identity and the release timestamp (NFR-AUD-02).
- AC2 Given a job card without repair completion recorded, When the workshop supervisor attempts to release the truck, Then the release is refused, the truck's status remains unchanged and the reason is shown.
- AC3 Given a released truck with a recorded defect slip, When the workshop supervisor reviews its job card, Then the recorded defect slip and release timestamps are available for review, without treating the elapsed time as confirmed VOR until Q-06 is resolved.
- AC4 Given a truck has been signed fit to drive, When the workshop supervisor reviews its release information for dispatch, Then it identifies the truck as released without marking any delivery trip or load as released.

## Open questions

- **Q-06:** Farah and the depot managers must confirm the events that start and stop VOR. The fit-to-drive sign-off is a workshop release event (Rohan), not an agreed VOR stop event.
- **Q-11:** Confirm whether dispatch needs direct access or receives release information through the workshop supervisor. Direct dispatch access is not assumed for R1.
- **Q-12:** Confirm the retention period for job card and release records with the internal auditors.
- **RTO fitness certificate:** A truck without a valid fitness certificate cannot legally run (Farah). Confirm with Farah whether certificate validity must be checked at workshop release or at a separate operational step. A workshop release is not by itself confirmation of legal eligibility to operate.

## Dependencies

- KF-002: a job card must exist for the truck.
- R1 repair-completion backlog item: completion must be recorded before the release can be authorized.
- R1 supporting capabilities: valid truck records and authorized workshop supervisor access.
- R1 scope assumes the supervisor provides release information to dispatch until Q-11 is resolved.

The initial estimate of 3 points (assumption) is subject to team planning poker and confirmation that the supporting capabilities are available.

## Trace

- Code: (empty until built)
- Tests: test_KF007_sign_fit_releases_truck, test_KF007_incomplete_repair_blocks_release, test_KF007_release_timestamps_available_without_unconfirmed_vor, test_KF007_release_distinct_from_load_released
- Release: R1
