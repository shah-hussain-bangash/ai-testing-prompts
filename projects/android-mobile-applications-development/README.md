# Android-Mobile-Applications-Development — NAWA mobile testing

Reviewed **1 December 2026**. Original repository: [Android-Mobile-Applications-Development](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development). Test locations below are pinned to [reference revision `305da07`](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/tree/305da0749560bab358fbb26ce8856b5221f98310), under `apps/nawa-native-android/`.

This is a testing-only inventory of the native Android project. It is separate from the NAWA portal project's existing entry in this collection. **No original application files were changed and no application tests were rerun for this documentation task.** Work-session results below are historical local runs from **30 November 2026**. Additional committed reports have unknown execution dates and are labelled separately. None are claimed as hosted CI or new December results. Reports do not embed a Git commit or APK digest, so the reference revision supplies file locations; it is not proof that every recorded UI run exercised that exact final revision. The final device-install integrity observation is recorded separately.

## Automated tests

### Backend test inventory

Type: pytest integration/regression suites with security and unit-style cases. Counts below are named test declarations parsed from the referenced files, **not** parameterized execution counts or independent pass results. Individual declaration names are listed below the table; linked files contain the assertions. The historical full-suite report records 279 executions passed in total.

Run from the original project's `apps/nawa-native-android/server` directory with its existing test environment:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m pytest tests/integration/test_mobile_updates.py tests/integration/test_ocr_geometry.py -q
```

For any table row, replace the file argument with `tests/integration/<test file>` to run that suite. Use disposable test data. Do not substitute the live runtime database for pytest fixtures.

| Test suite and source location | Declared names | What it verifies |
| --- | ---: | --- |
| [test_answer_feedback_counts.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_answer_feedback_counts.py) | 4 | Feedback queue paging, counts, outcomes, activity and role/tenant visibility. |
| [test_backup_bundle.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_backup_bundle.py) | 2 | Backup bundle verification and restore integrity checks. |
| [test_backup_windows_handles.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_backup_windows_handles.py) | 4 | Windows file-handle behaviour during backup operations. |
| [test_devtools.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_devtools.py) | 11 | Development-tool boundary and execution checks. |
| [test_extraction.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_extraction.py) | 13 | English/Arabic quotation fields, decimal values, source provenance, ambiguous/missing values and review requirements. |
| [test_free_local.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_free_local.py) | 3 | Local model endpoint policy, local identity preparation and related configuration guards. |
| [test_grounding.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_grounding.py) | 15 | Evidence-grounded responses, source constraints and retrieval boundaries. |
| [test_history.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_history.py) | 8 | Document versions, extraction reviews, source changes, reports and review independence. |
| [test_intelligence.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_intelligence.py) | 9 | Intelligence/retrieval and OCR-related regressions. |
| [test_local_recovery.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_local_recovery.py) | 4 | Targeted account reset, session revocation, unchanged peer credentials and production restrictions. |
| [test_lock_platforms.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_lock_platforms.py) | 3 | Dependency-lock platform checks. |
| [test_mobile_identity.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_mobile_identity.py) | 5 | Mobile handoff verifier binding, state/expiry, membership and single-use ticket protection. |
| [test_mobile_updates.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_mobile_updates.py) | 5 | Authenticated metadata/download, exact release bytes, stale digest rejection and invalid/missing manifest handling. |
| [test_ocr_geometry.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_ocr_geometry.py) | 2 | Exact OCR raster dimensions and refusal of malformed/zero-size geometry. |
| [test_parser_encoding.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_parser_encoding.py) | 3 | Parser output encoding and Unicode preservation. |
| [test_password_login.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_password_login.py) | 8 | Password sign-in, salted storage, normalisation, generic rejection, lockout and session protection. |
| [test_policy_counts.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_policy_counts.py) | 10 | Policy reporting/count consistency. |
| [test_process_control.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_process_control.py) | 9 | Process-control behaviour and restrictions. |
| [test_quality_runner.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_quality_runner.py) | 3 | Quality-runner evaluation and result-handling checks. |
| [test_release_metadata.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_release_metadata.py) | 2 | Release metadata validation. |
| [test_retrieval_profile.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_retrieval_profile.py) | 8 | Retrieval profile configuration and bounded retrieval behaviour. |
| [test_run_leases.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_run_leases.py) | 2 | Processing/execution lease behaviour and related concurrency protection. |
| [test_source_update.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_source_update.py) | 5 | Source update/version invalidation and evidence consistency. |
| [test_worker_recovery.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_worker_recovery.py) | 3 | Worker recovery and processing-state handling. |
| [test_workspace.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/integration/test_workspace.py) | 23 | Workspace API authorisation, tenant isolation, procurement, documents, reports, preferences and sign-out. |

<details>
<summary>Individual backend test names (source declarations)</summary>


**test_answer_feedback_counts.py**

- `test_answer_feedback_counts_include_old_reports_and_exclude_other_tenants`
- `test_answer_feedback_queue_paginates_and_searches_only_the_current_tenant`
- `test_answer_report_resolution_notes_are_scoped_and_survive_reopening`
- `test_outcome_counts_use_latest_resolution_and_current_tenant`

**test_backup_bundle.py**

- `test_verified_bundle_restores_database_and_originals`
- `test_restore_rejects_tampered_original_and_path_traversal`

**test_backup_windows_handles.py**

- `test_backup_and_restore_close_handles_before_cleanup_and_publication`
- `test_corrupt_database_backup_releases_handles_and_preserves_source`
- `test_corrupt_database_restore_releases_handle_without_publishing`
- `test_backup_closes_source_when_opening_destination_fails`

**test_devtools.py**

- `test_utf8_bom_quotes_and_literal_values`
- `test_invalid_env_never_echoes_value`
- `test_env_initialiser_preserves_user_content_and_is_idempotent`
- `test_shell_binding_wins_without_copying_secret`
- `test_invalid_ports_fail_clearly`
- `test_checked_command_preserves_failure`
- `test_occupied_port_stops_before_spawning`
- `test_exited_child_is_not_reported_as_success`
- `test_same_ports_are_rejected`
- `test_smoke_refuses_remote_or_credential_urls`
- `test_auto_ports_avoid_occupied_and_duplicate_ports`

**test_extraction.py**

- `test_complete_english_with_source_provenance`
- `test_arabic_labels_digits_and_decimal_separators`
- `test_missing_conflicting_or_unsupported_values_are_not_guessed`
- `test_invalid_amounts_are_not_coerced`
- `test_untrusted_instructions_do_not_create_fields`
- `test_draft_route_permissions_version_and_audit`
- `test_unready_sources_and_csrf_are_rejected`
- `test_ocr_word_boxes_separate_quotation_columns`
- `test_ocr_arabic_labels_handle_bidi_without_guessing_values`
- `test_ocr_can_pair_an_explicit_validity_label_with_one_aligned_date`
- `test_ocr_never_pairs_a_date_with_two_aligned_values`
- `test_ocr_pairs_separate_supplier_and_currency_cells_in_a_clear_table`
- `test_ocr_keeps_clean_column_beside_damaged_labelled_cell`

**test_free_local.py**

- `test_local_model_does_not_weaken_external_route_policy`
- `test_ollama_uses_local_route_without_api_key_and_validates_citations`
- `test_local_identity_material_is_private_and_not_overwritten`

**test_grounding.py**

- `test_supplier_name_and_price_are_not_bank_account_evidence`
- `test_exact_reported_failure_against_seeded_workspace`
- `test_supported_field_in_lower_ranked_source_is_found_without_semantic_service`
- `test_supported_polite_field_request_remains_grounded`
- `test_another_supplier_cannot_supply_the_requested_value`
- `test_unknown_or_unspecified_supplier_cannot_use_the_only_available_account`
- `test_prices_placeholders_and_nonbank_customer_accounts_do_not_pass`
- `test_conflicting_fields_are_withheld`
- `test_arabic_fields_and_digits_and_legal_suffix_normalisation`
- `test_requested_field_families_need_actual_labelled_values`
- `test_invalid_iban_and_missing_second_requested_field_are_not_supported`
- `test_multiple_suppliers_and_cross_page_provenance_remain_bound`
- `test_policy_guidance_does_not_require_a_literal_account_number`
- `test_missing_field_never_calls_embedding_or_generation_provider`
- `test_tenant_role_domain_version_and_withdrawal_apply_before_field_use`

**test_history.py**

- `test_versions_keep_old_pages_files_and_reject_stale_upload`
- `test_review_history_is_append_only_and_matches_case_values`
- `test_replacement_invalidates_pending_approval_and_requires_repin`
- `test_terminal_report_remains_pinned_to_old_version`
- `test_history_permissions_and_withdrawal`
- `test_composite_database_constraints_reject_cross_tenant_version`
- `test_old_schema_upgrade_backfills_versions_and_case_pins`
- `test_local_migration_creates_readable_preupgrade_sqlite_backup`

**test_intelligence.py**

- `test_mixed_pdf_cannot_silently_drop_unprocessed_page`
- `test_real_english_arabic_ocr_on_synthetic_scans`
- `test_ocr_missing_tools_and_page_limit_are_explicit`
- `test_bm25_ranks_focused_evidence_and_normalises_arabic`
- `test_hybrid_recovers_paraphrase_and_never_embeds_blocked_classes`
- `test_hybrid_acl_filters_before_embedding`
- `test_invalid_embedding_response_fails_closed`
- `test_hybrid_route_and_capacity_are_enforced`
- `test_capabilities_requires_session_and_exposes_no_credentials`

**test_local_recovery.py**

- `test_recover_one_account_revokes_sessions_and_preserves_other_passwords`
- `test_unknown_target_does_not_change_existing_credentials`
- `test_recovery_is_not_available_in_production`
- `test_target_requires_explicit_reset`

**test_lock_platforms.py**

- `test_windows_psycopg_timezone_dependency_is_locked`
- `test_windows_pytest_console_dependency_is_locked`
- `test_every_universal_lock_entry_is_pinned_and_hashed`

**test_mobile_identity.py**

- `test_valid_handoff_creates_native_session_once`
- `test_wrong_verifier_does_not_consume_ticket`
- `test_expired_ticket_and_revoked_membership_fail`
- `test_finish_issues_short_lived_challenge_bound_callback`
- `test_native_start_requires_oidc_and_valid_challenge`

**test_mobile_updates.py**

- `test_update_routes_require_sign_in`
- `test_signed_in_user_gets_exact_published_release`
- `test_invalid_release_is_not_served`
- `test_missing_update_does_not_break_workspace`
- `test_corrupt_manifest_fails_closed`

**test_ocr_geometry.py**

- `test_ocr_preserves_exact_raster_dimensions_for_mobile_overlays`
- `test_bad_ocr_raster_is_not_published`

**test_parser_encoding.py**

- `test_parser_round_trips_unicode_through_redirected_stdout`
- `test_scanned_pdf_parser_with_legacy_stdout`
- `test_retry_existing_arabic_scan_preserves_source_under_legacy_stdout`

**test_password_login.py**

- `test_password_login_creates_valid_scoped_session`
- `test_password_storage_is_salted_and_never_plaintext`
- `test_email_normalisation_and_password_case`
- `test_invalid_unknown_revoked_and_locked_accounts_share_message`
- `test_repeated_failures_lock_and_expiry_allows_login`
- `test_success_resets_failures_and_does_not_accept_requested_role`
- `test_password_login_disabled_for_oidc_and_production`
- `test_role_demo_can_be_disabled_while_credentials_work`

**test_policy_counts.py**

- `test_live_counterexamples_are_answered_from_their_actual_evidence`
- `test_supported_minimum_statements_are_not_hardcoded_to_two`
- `test_unknown_negated_conditional_or_nonminimum_wording_stays_unverified`
- `test_other_question_types_keep_their_existing_route`
- `test_minimum_number_wording_is_a_count_question`
- `test_deleted_hr_and_quotation_amounts_are_not_policy_counts`
- `test_unknown_required_policy_wording_cannot_be_silently_overridden`
- `test_real_api_uses_readable_policy_evidence_and_records_bounded_reason`
- `test_source_page_version_and_literal_passage_must_match`
- `test_actual_api_excludes_other_tenant_and_role_restricted_counts`

**test_process_control.py**

- `test_only_proven_project_processes_are_selected`
- `test_handle_creation_time_prevents_pid_reuse`
- `test_stop_does_not_target_other_project_processes`
- `test_operation_lock_blocks_parallel_setup_and_run_and_recovers`
- `test_old_hidden_npm_lock_does_not_prove_install_succeeded`
- `test_setup_preflight_happens_before_install_and_keeps_data`
- `test_failed_install_invalidates_success_marker`
- `test_production_stop_is_refused`
- `test_native_windows_job_cleans_up_its_child`

**test_quality_runner.py**

- `test_quality_reads_bilingual_dataset_under_legacy_default_encoding`
- `test_quality_closes_database_before_cleanup_when_search_fails`
- `test_quality_command_loads_local_config_and_forwards_output`

**test_release_metadata.py**

- `test_release_bump_leaves_every_dependency_record_unchanged`
- `test_repair_restores_entire_lock_preserves_metadata_and_backup`

**test_retrieval_profile.py**

- `test_explicit_source_language_is_separate_from_query_language`
- `test_gemma_protocol_keeps_source_text_unchanged`
- `test_page_script_can_correct_a_stale_upload_language_label`
- `test_semantic_source_heads_survive_many_weak_lexical_overlaps`
- `test_only_weak_ambiguous_dense_only_matches_abstain`
- `test_overlapping_pages_of_one_source_are_not_distinct_source_ambiguity`
- `test_language_scope_applies_before_embedding_and_field_grounding`
- `test_captured_real_model_scores_improve_cross_language_targets_without_regression`

**test_run_leases.py**

- `test_interrupted_run_can_replay_only_after_lease_expiry`
- `test_stale_executor_cannot_publish_after_lease_reclaimed`

**test_source_update.py**

- `test_update_preserves_config_data_and_keeps_source_backup`
- `test_update_rejects_custom_source_and_running_launcher_before_mutation`
- `test_update_cannot_target_runtime_or_parent_paths`
- `test_update_checksum_failure_does_not_write_source`
- `test_update_restores_earlier_source_if_later_file_write_fails`

**test_worker_recovery.py**

- `test_expired_worker_lease_recovers_without_competing_for_live_work`
- `test_exhausted_retries_stop_and_manual_retry_is_explicit`
- `test_worker_cannot_resurrect_withdrawn_source_or_finish_revoked_membership`

**test_workspace.py**

- `test_health_and_unauthenticated_access`
- `test_seed_and_restart_persistence`
- `test_csrf_and_origin`
- `test_forbidden_workflow_roles`
- `test_tenant_isolation_read_write_search`
- `test_decimal_comparison_and_independent_review`
- `test_stale_approval_after_revision`
- `test_run_idempotency`
- `test_missing_evidence_goes_to_information`
- `test_upload_retrieval_delete_and_role_acl`
- `test_upload_content_validation_and_scan_status`
- `test_revoked_membership_blocks_existing_session`
- `test_arabic_evidence_and_injection_does_not_act`
- `test_service_request_and_preferences`
- `test_real_data_profile_fails_closed_and_hosted_no_fallback`
- `test_production_rejects_demo_mode`
- `test_unknown_fields_and_amounts_are_rejected`
- `test_report_permissions`
- `test_confidential_evidence_does_not_leak_via_case`
- `test_withdrawal_invalidates_pending_review`
- `test_admin_cannot_approve_own_run`
- `test_oidc_verified_callback_with_mocked_provider`
- `test_print_report_permissions_and_escaping`

</details>

### Native UI, live API and Android validation

Commands below are test commands, not new run claims. UI checks need the Android SDK/ADB, an already installed matching APK, the local test API and privately generated test accounts. Live/API and UI workflows can create synthetic records; run against a disposable test workspace. The completion suite sets and clears a synthetic emulator PIN. Use a disposable emulator, never a personal phone, for that suite or the APK fixture checks.

| Test name / type | Source location | What it verifies | Command key |
| --- | --- | --- | --- |
| Connection/offline acceptance — automated emulator E2E | [native_completion_ui.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_completion_ui.py) | Origin persistence before sign-in, safe network retry, installed-package update check, device-credential offline unlock and sign-out removal. | C1 |
| APK integrity/signing acceptance — automated negative/positive emulator E2E | [native_update_ui.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_update_ui.py) | Wrong signer and corrupt digest rejection, matching-signer acceptance and Android installation approval handoff. | C2 |
| Update fixture — test harness, not a passed test | [native_update_fixture.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_update_fixture.py) | Loopback-only APK responses and local API forwarding used by C2; it must not be exposed through the private proxy. | C2 |
| Scanned-source overlay — automated OCR/UI E2E | [native_overlay_ui.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_overlay_ui.py) | Synthetic scan ingestion, source-pinned highlight controls, word search and screenshot capture. Pixel alignment is a separate manual observation. | C3 |
| Private HTTPS journey — automated live API/security | [native_remote_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_remote_journey.py) | TLS readiness, account sign-in, tenant workspace, authenticated APK metadata/bytes/digest, logout and signed-out rejection. | C4 |
| Native experience — automated emulator regression | [native_experience_ui.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_experience_ui.py) | Home navigation, encrypted draft restoration, case submission/tabs, totals, reports, filters, chat, Arabic RTL/large text and sign-out. | C5 |
| Portal alignment UI — automated emulator regression | [native_parity_ui.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_parity_ui.py) | Answer reporting and resolution, activity, analytics, security/export controls and session cleanup. | C6 |
| Native smoke — automated emulator smoke | [native_ui_smoke.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_ui_smoke.py) | Credential sign-in, native navigation/dashboard and return to sign-in after logout; no standalone report selected here. | C7 |
| Local API workflow — automated API E2E | [native_live_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/native_live_journey.py) | Synthetic document ingestion/review, comparison, independent review, report export, OCR availability, tenant isolation and logout. | C8 |

Android validation: [Gradle task definitions](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/app/build.gradle.kts) — `assembleLocalRelease` builds the signed testable package and `lintLocalRelease` runs Android static analysis. A successful build is not a runtime-test pass. See the historical build log and lint warning summary below.

Run these commands from `apps/nawa-native-android/` in the original repository, substituting operator-owned endpoints and fixture paths. The scripts' `--output` JSON files are test reports.

```powershell
# C1 — disposable emulator only; private HTTPS origin is an operator-supplied test target
.\server\.venv\Scripts\python.exe server/tests/native_completion_ui.py --serial emulator-5554 --server-origin https://YOUR-PC.YOUR-TAILNET.ts.net:9443 --output connection-offline-ui.json

# C2 — first terminal: isolated fixture (8791 is loopback-only; never proxy it publicly)
.\server\.venv\Scripts\python.exe server/tests/native_update_fixture.py --good-apk 'C:\TEST-FIXTURES\matching-signer-different-build.apk' --wrong-signer-apk 'C:\TEST-FIXTURES\wrong-signer.apk'
# C2 — second terminal: requires that fixture and the local test API
.\server\.venv\Scripts\python.exe server/tests/native_update_ui.py --serial emulator-5554 --output apk-update-ui.json

# C3 — creates a synthetic scanned document and records a testing screenshot
.\server\.venv\Scripts\python.exe server/tests/native_overlay_ui.py --serial emulator-5554 --output ocr-overlay-ui.json --screenshots test-screenshots
# C4
.\server\.venv\Scripts\python.exe server/tests/native_remote_journey.py --origin https://YOUR-PC.YOUR-TAILNET.ts.net:9443 --output private-https.json
# C5
.\server\.venv\Scripts\python.exe server/tests/native_experience_ui.py --serial emulator-5554 --output native-experience-ui.json
# C6
.\server\.venv\Scripts\python.exe server/tests/native_parity_ui.py --serial emulator-5554 --output native-parity-ui.json
# C7
.\server\.venv\Scripts\python.exe server/tests/native_ui_smoke.py --serial emulator-5554 --output native-ui-smoke.json
# C8 — creates synthetic documents/cases/reviews
.\server\.venv\Scripts\python.exe server/tests/native_live_journey.py --origin http://127.0.0.1:8787 --output live-api.json
# Android build and static analysis; prerequisites must already be installed
.\gradlew.bat assembleLocalRelease lintLocalRelease --console=plain
```

C2 fixture requirements: both files must be valid APKs for the tested package with a non-decreasing version code; the positive fixture must differ from the installed build and share its signing identity, while the negative fixture uses another signing identity. Keep generated test APKs and all signing keys outside this testing repository. For C5–C7, use a local emulator configuration; a previously saved HTTPS origin can block an implicit loopback override. C1 explicitly switches its disposable emulator to the intended local test origin. Do not bypass these checks on a personal device.

### Additional committed browser and quality tests

These are implemented automated checks in the included server test tree. Their presence is not a run result. They target a compatible disposable web/demo test environment, not the Android UI; none of the mobile result counts above/below should be attributed to these browser scripts. No matching browser-run report is included in this inventory.

| Test / type | File location | What it verifies |
| --- | --- | --- |
| Playwright browser E2E — `browser_journey.py` | [browser_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/e2e/browser_journey.py) | Page navigation, cited search, upload, procurement run/review, mobile viewport navigation, Arabic RTL and browser errors. |
| Playwright browser E2E — `grounding_journey.py` | [grounding_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/e2e/grounding_journey.py) | Unsupported-field warnings, supported-field citations, historical-version pinning and Arabic retrieval. |
| Playwright browser E2E — `history_journey.py` | [history_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/e2e/history_journey.py) | Saved extraction correction, replacement version, old source/download access and mobile history rendering. |
| Playwright browser E2E — `ocr_journey.py` | [ocr_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/e2e/ocr_journey.py) | English/Arabic scanned upload, actual OCR, source review warning, original viewer/download and browser errors. |
| Playwright browser E2E — `quotation_draft_journey.py` | [quotation_draft_journey.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/tests/e2e/quotation_draft_journey.py) | Source passages, review gate, draft application, empty unknown fields and prevention of accidental submission. |
| Synthetic retrieval/OCR evaluation — `evaluate_quality.py` | [scripts/evaluate_quality.py](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/scripts/evaluate_quality.py) | Recall@4, reciprocal rank, retrieval-candidate emptiness on unsupported questions and labelled OCR field metrics. Developer-authored draft fixtures are not held-out independent ground truth; no new score is claimed here. |

Commands from `apps/nawa-native-android/server/`, after a compatible disposable web/API test environment and Playwright browser are already available:

```powershell
$env:WEB_TEST_URL = 'http://127.0.0.1:5173'
$env:PYTHONPATH = 'backend/src;.'
.\.venv\Scripts\python.exe tests/e2e/browser_journey.py
.\.venv\Scripts\python.exe tests/e2e/grounding_journey.py
.\.venv\Scripts\python.exe tests/e2e/history_journey.py
.\.venv\Scripts\python.exe tests/e2e/ocr_journey.py
.\.venv\Scripts\python.exe tests/e2e/quotation_draft_journey.py
.\.venv\Scripts\python.exe scripts/evaluate_quality.py --output artifacts/quality-report.json
```

Browser journeys can create synthetic data and screenshots under `artifacts/screenshots`. Their original demo-role controls must be available; the currently configured password-only native API is not automatically a compatible web fixture. The quality runner uses draft synthetic evaluation sets and a temporary evaluation database; inspect its configured test environment before repeating it. No application setup files or evaluation datasets are copied here.

### Historical automated results and existing reports

All rows below describe **30 November 2026 local evidence**. They are separate runs/builds and must not be summed as unique coverage or presented as current CI. No fresh execution was performed on 1 December.

| Historical test/run | Recorded result | Existing evidence |
| --- | --- | --- |
| Backend pytest suite, 1.3 work session | **279 passed, 1 warning**, 78.93 seconds | [Sanitized pytest log](evidence/backend-pytest-2026-11-30.txt) |
| Signed local Android build + lint, final delivery work session | **BUILD SUCCESSFUL**, 49 seconds; 52 actionable tasks | [Sanitized build/lint log](evidence/android-build-lint-2026-11-30.txt) |
| Android lint | **0 errors, 24 warnings, 2 hints**; lifecycle custom lint checks were skipped due to an invalid library lint API | [Summary extracted from existing lint report](evidence/lint-summary-2026-11-30.json). This is not a warning-free result. |
| Connection/offline emulator acceptance, 1.3 work session | **5 recorded checks passed** | [Original JSON](evidence/connection-offline-ui-2026-11-30.json) |
| Real APK negative/positive emulator acceptance, 1.3 work session | **4 recorded checks passed** | [Original JSON](evidence/apk-update-ui-2026-11-30.json). Its final label records installation-permission handoff; the referenced source later added a stricter foreground-window assertion that was not separately rerun. |
| Scanned-source overlay emulator checks, 1.3 work session | **2 recorded checks passed** | [Original JSON](evidence/ocr-overlay-ui-2026-11-30.json) and [testing screenshot](evidence/ocr-word-search-2026-11-30.png) |
| Private HTTPS API and APK download, 1.3 work session | **9 recorded checks passed** | [Original JSON](evidence/private-https-2026-11-30.json) |
| Earlier native experience, 1.2 work session | **11 recorded checks passed** | [Original JSON](evidence/native-experience-v1.2-2026-11-30.json) |
| Earlier final local UI checks, 1.2 work session | **3 recorded checks passed** | [Original JSON](evidence/local-final-v1.2-2026-11-30.json). No standalone committed driver was identified for this supplemental report. |
| Earlier portal-alignment native UI, 1.1 work session | **7 recorded checks passed** | [Original JSON](evidence/portal-parity-ui-v1.1-2026-11-30.json) |
| Earlier native export checks, 1.1 work session | **3 named successful checks**, readable PDF reported as 4 pages | [Original JSON](evidence/native-export-v1.1-2026-11-30.json). No standalone committed driver was identified for this supplemental report. |
| Earlier local API journey, 1.1 work session | **39 recorded checks passed**, synthetic workflow | [Original JSON](evidence/live-api-v1.1-2026-11-30.json) |

JSON reports are copied unchanged from existing local artifacts. Text logs retain results/warnings and replace machine/user paths with placeholders. The lint summary is explicitly a derived summary; it omits report code excerpts. The original uncommitted report locations were `work/completion-*.json`, `work/completion-backend-tests.log`, `work/completion-delivery-build.log`, `work/native-experience-ui.json`, `work/final-local-ui.json`, `work/native-parity-ui.json`, `work/native-export-ui.json`, and `work/parity-live-journey.json`; they were not GitHub Actions artifacts. The original lint report location was `app/build/reports/lint-results-localRelease.txt` under the project. No credentials, runtime database, application source, general project documents, APKs or signing keys are copied here. Additional committed-report copies are attributed individually in the next section.

The reports confirm only their named checks. They do not establish a complete Arabic linguistic review, all-device compatibility, full offline operations, production identity-provider acceptance or store-release readiness. Intermediate failed restart/scroll checks occurred before the successful five-check acceptance report; the earlier failure is not claimed as a pass or a current unresolved result. Not every UI check was repeated after the final evidence-preserving text-rendering adjustment.

### Additional historical reports already committed in the original repository

These reports **do not contain execution timestamps**. Their presence in a 30 November commit is a publication/history fact, not proof of the run date. Copies are unchanged and named `undated` to avoid assigning invented execution dates.

| Existing report / location | Recorded result | Evidence and limits |
| --- | --- | --- |
| [native-ui-verification.json](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/native-ui-verification.json) | **17 named native UI checks passed** | [Unchanged report](evidence/committed-native-ui-smoke-undated.json); source history last touched it in `c9f6788` on 30 November. Associated driver: `server/tests/native_ui_smoke.py`. Not a new 1.3 regression run. |
| [native-live-verification.json](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/native-live-verification.json) | **39 local API checks passed** | [Unchanged report](evidence/committed-native-live-api-undated.json); a separate synthetic case ID from the work-session 39-check report above. Associated driver: `server/tests/native_live_journey.py`. Do not count both as unique test coverage. |
| [retrieval-smoke-report.json](https://github.com/shah-hussain-bangash/Android-Mobile-Applications-Development/blob/305da0749560bab358fbb26ce8856b5221f98310/apps/nawa-native-android/server/docs/implementation/retrieval-smoke-report.json) | **6 of 6 synthetic retrieval examples passed** | [Unchanged report](evidence/committed-retrieval-smoke-undated.json); last touched by source commit `7d8a7e1` on 30 November. Report explicitly says developer-authored, not held-out/human-independent. No exact standalone reproduction driver was identified for this six-example artifact; the current quality runner is a different evaluation. |

## Manual checks

These are **historical operator/user observations from 30 November 2026**, separate from automated report counts.

| Check name / type | What was observed | Evidence and limitation |
| --- | --- | --- |
| Outside-network sign-in — user-performed connectivity check | User reported that the dashboard loaded on mobile data with Wi-Fi off and Tailscale connected. | Conversation-only confirmation; no independently archived manual-run report is included. It does not prove access with Tailscale disconnected or the PC offline. |
| HONOR installation integrity — operator-led command check | Android reported versionCode 5 / versionName 1.3.0; the pulled installed APK's SHA-256 matched the final locally built APK. | Historical tool observation in the work session; no standalone retained hash-comparison report is included. Do not infer the final APK digest from the UI JSON files. |
| OCR highlight alignment — manual screenshot review | In the synthetic one-page quotation, searching `Supplier` highlighted the matching word in the original PDF rendering. | [Existing testing screenshot](evidence/ocr-word-search-2026-11-30.png). One page/word observation; not a pixel-diff test or all-page geometry certification. |

Commands for repeating the **manual installation verification** (on an authorised test device; not executed for this inventory):

```powershell
adb -s YOUR_TEST_DEVICE shell dumpsys package com.nawa.mobile
adb -s YOUR_TEST_DEVICE shell pm path com.nawa.mobile
# Use the exact package path returned above; pull only the APK, not app data.
adb -s YOUR_TEST_DEVICE pull '/data/app/RETURNED_PACKAGE_PATH/base.apk' installed-test.apk
Get-FileHash .\installed-test.apk -Algorithm SHA256
Get-FileHash .\app\build\outputs\apk\localRelease\app-localRelease.apk -Algorithm SHA256
```

Relevant screenshot from the historical OCR test (synthetic quotation only):

![Historical emulator test: searching Supplier highlights the OCR word in a synthetic PDF](evidence/ocr-word-search-2026-11-30.png)

## Planned tests — not executed / no result claimed

These are proposed follow-up checks, not implemented test files or evidence of a pass. No command or file is invented for them.

| Planned test name / type | Intended verification | Result status |
| --- | --- | --- |
| Final-revision repeatability — release regression | Rebuild the pinned release and rerun every UI report against one recorded APK hash, including the stricter installation-foreground assertion; capture revision/hash in reports. | Planned; no consolidated exact-revision run recorded here. |
| Android install completion — manual device acceptance | Complete a matching-signer update on a test phone, verify the new installed hash/version and preservation of server settings; test denied install permission too. | Planned; the update UI evidence covers verification/handoff, not a completed installer transaction. |
| Offline expiry/removal matrix — security/negative testing | Expiry after 24 hours, cancelled unlock, absent device lock, origin changes, cleared Keystore, and attempted cross-account access on shared devices. | Planned matrix; current five-check report covers unlock/read-only display/sign-out cleanup only. |
| Network recovery matrix — resilience testing | Wi-Fi/mobile-data transitions, DNS failure, Tailscale disconnect, server restart and responses lost after an attempted write; verify no write replay. | Planned broader matrix; one connection-failure/retry check and a user mobile-data observation already exist. |
| OCR geometry matrix — visual/accessibility testing | Arabic scans, rotated and multi-page PDFs, absent geometry, filtering/toggle state and TalkBack at multiple display sizes. | Planned broader matrix; one English synthetic scan/word was exercised. |
| Arabic linguistic/device accessibility acceptance — manual testing | Human-reviewed interface/error copy, RTL, large text, keyboard and screen-reader behaviour across representative physical devices. | Planned comprehensive review; earlier limited Arabic/large-text UI checks are historical above. |
| Windows restart availability — operator-led reliability testing | After a real Windows sign-in, independently verify the startup launcher, API readiness and phone access, including sleep/offline recovery. | Planned end-to-end startup acceptance; configuring a launcher is not evidence of a reboot test. |
| Company identity and distribution acceptance — environment-specific security/manual testing | Real configured identity/MFA and store/distribution installation behaviour in an approved test environment. | Not exercised by these local runs; no production acceptance claimed. |
