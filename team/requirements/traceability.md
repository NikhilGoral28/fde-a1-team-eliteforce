# C6: Traceability matrix

**Case:** FleetCare for Konkan Freight Lines (KFL). One row per story. Story IDs, acceptance criteria and NFR IDs match the files in `stories/` and `nfr.md`. **Code (PR)** stays empty until the story is built. **Tests** are planned test names.
Status values: **Ready** (meets the Definition of Ready, in Sprint 1), **Estimated** (estimated, not yet Ready for a sprint).

| Story | Acceptance criteria | NFRs | Code (PR) | Tests | Release | Status |
|---|---|---|---|---|---|---|
| [KF-001](stories/KF-001-report-defect-with-photos.md) | AC1, AC2, AC3, AC4 | NFR-PERF-01, NFR-AVAIL-01, NFR-AVAIL-02, NFR-SEC-02 | | test_KF001_slip_with_photos_reaches_supervisor, test_KF001_offline_slip_delivered_after_signal, test_KF001_duplicate_send_makes_one_slip, test_KF001_non_driver_refused | R1 | Ready |
| [KF-002](stories/KF-002-open-job-card.md) | AC1, AC2, AC3, AC4 | NFR-PERF-01, NFR-AUD-02, NFR-AVAIL-02 | | test_KF002_job_card_from_slip, test_KF002_second_open_shows_first, test_KF002_status_change_logged, test_KF002_peak_load_under_2s | R1 | Ready |
| [KF-003](stories/KF-003-send-job-to-partner-garage.md) | AC1, AC2, AC3, AC4, AC5 | NFR-PERF-01, NFR-SEC-02 | | test_KF003_send_to_garage_shows_waiting, test_KF003_estimate_lands_on_job_card, test_KF003_cross_garage_refused, test_KF003_estimate_needs_amount, test_KF003_unlisted_garage_refused | R1 | Ready |
| [KF-004](stories/KF-004-approve-estimate-up-to-25000.md) | AC1, AC2, AC3, AC4 | NFR-AUD-01, NFR-PERF-01 | | test_KF004_supervisor_approves_24999, test_KF004_25001_refused_to_supervisor, test_KF004_no_work_start_without_approval, test_KF004_auditor_sees_trail | R1 | Ready |
| [KF-005](stories/KF-005-approve-estimate-above-25000.md) | AC1, AC2, AC3, AC4, AC5 | NFR-AUD-01, NFR-PERF-01 | | test_KF005_manager_approves_25001, test_KF005_exactly_150000_goes_to_manager, test_KF005_150001_only_farah, test_KF005_out_of_band_refused | R2 | Estimated |
| [KF-006](stories/KF-006-require-two-quotes-above-75000.md) | AC1, AC2, AC3, AC4 | NFR-AUD-01 | | test_KF006_one_quote_blocks_75001, test_KF006_75000_needs_no_second_quote, test_KF006_two_garages_pass, test_KF006_same_garage_counts_once | R2 | Estimated |
| [KF-007](stories/KF-007-release-truck-fit-to-drive.md) | AC1, AC2, AC3, AC4 | NFR-AUD-02, NFR-PERF-01, NFR-AVAIL-02 | | test_KF007_sign_fit_releases_truck, test_KF007_incomplete_repair_blocks_release, test_KF007_days_from_slip_to_release, test_KF007_dispatch_sees_fit_not_load_released | R1 | Ready |
| [KF-008](stories/KF-008-match-garage-invoice-to-estimate.md) | AC1, AC2, AC3, AC4, AC5 | NFR-PERF-02, NFR-SEC-01, NFR-SCAL-01 | | test_KF008_matching_invoice_listed_ready, test_KF008_extra_parts_goes_on_hold, test_KF008_one_rupee_difference_held, test_KF008_no_approval_held, test_KF008_bank_details_hidden_from_supervisor | R1 | Estimated |
| [KF-009](stories/KF-009-spike-tally-integration.md) | AC1, AC2, AC3, AC4 | NFR-SUP-01, NFR-SUP-02 | | test_KF009_note_exists_after_box (checked by review, not code) | R1 | Ready |
| [KF-010](stories/KF-010-see-earlier-job-cards.md) | AC1, AC2, AC3, AC4, AC5 | NFR-PERF-01, NFR-SCAL-01 | | test_KF010_shows_all_earlier_job_cards, test_KF010_29_days_marked_possible_repeat, test_KF010_31_days_not_marked, test_KF010_no_history_message, test_KF010_supervisor_clears_mark | R2 | Estimated |

## NFR coverage check

Every NFR in `nfr.md` is linked to at least one story, and every NFR in a story exists in `nfr.md`.

| NFR | Stories |
|---|---|
| NFR-AUD-01 | KF-004, KF-005, KF-006 |
| NFR-AUD-02 | KF-002, KF-007 |
| NFR-AVAIL-01 | KF-001 |
| NFR-AVAIL-02 | KF-001, KF-002, KF-007 |
| NFR-PERF-01 | KF-001, KF-002, KF-003, KF-004, KF-005, KF-007, KF-010 |
| NFR-PERF-02 | KF-008 |
| NFR-SCAL-01 | KF-008, KF-010 |
| NFR-SEC-01 | KF-008 |
| NFR-SEC-02 | KF-001, KF-003 |
| NFR-SUP-01 | KF-009 |
| NFR-SUP-02 | KF-009 |
