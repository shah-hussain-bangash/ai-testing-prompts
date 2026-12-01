# Aviation Intelligence Nexus testing inventory

Reviewed and default-branch evidence rechecked **1 December 2026**. This is a static inventory of existing tests and recorded checks; no tests were rerun for this document.

- Original project repository: [shah-hussain-bangash/aviation-intelligence-nexus](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus)
- Source revision reviewed: [2dc200b — integration/workload-review-signals](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/tree/2dc200bbd4f7213e27df3e587f7ccd4a93dca884). This is a reviewable integration revision; distinguish it from the default branch.
- Test definitions are under the source repository’s tests/ directory. Recorded reports are under docs/reports/.

## Automated tests

### Commands and runners

| Command or workflow | Test type and coverage |
| --- | --- |
| npm run check | Source/integrity checks, JavaScript syntax checks, and required report/specification structure. It is a check, not a behavioral test suite. |
| npm run test:web | Node.js built-in test runner for 10 named browser/dashboard, startup, environment, security-header, request-ID, generation-review, research-case, and workload-view suites. |
| npm run test:python | Python unittest discovery through the repository .venv: unittest discover -s tests -v. |
| npm test | Runs npm run check, npm run test:web, then npm run test:python. |
| python -m unittest discover -s tests -v | Direct Python suite command after installing the pinned requirements and activating the project environment. |
| .github/workflows/checks.yml | Hosted CI runs source checks and Node tests, Python tests on Ubuntu and Windows, and Docker container smoke/restart checks. |

The current npm test:web command names these Node files: tests/test_dashboard.mjs, tests/test_startup.mjs, tests/test_scoped_review.mjs, tests/test_security_headers.mjs, tests/test_request_ids.mjs, tests/test_environment.mjs, tests/test_generation_review.mjs, tests/test_research_cases.mjs, tests/test_case_usefulness.mjs, and tests/test_workload_view.mjs.

One additional Node test file exists but is not currently included by npm test:web or the Python unittest runner: tests/test_workload_monthly_comparison_view.mjs. See Planned tests.

The Python unittest discovery currently finds 142 Python test modules. Their names and locations are listed below. The test module families exercise:

- Account, role, session, request-origin/CSRF, API, audit, configuration, and startup boundaries.
- Flight archive intake, ingestion, data quality, lineage, replay/reconciliation, and source-identity checks.
- Prediction and model evaluation, temporal leakage, preprocessing, thresholds, route analysis, and workload analysis.
- Document retrieval, excerpt grounding, prompt-injection diagnostics, scoped answers, and agent tools/jobs.
- Case workflows, evidence and proposal retention, human-review state, permissions, cancellation, and recovery.
- TLS, monitoring, release admission, snapshots, rollback, encrypted restore, and deployment rehearsals.

Representative named test cases:

| Test name | Type | What it checks |
| --- | --- | --- |
| tests/test_auth.py::AuthTests.test_anonymous_data_is_denied_and_first_enrollment_is_explicit | API authorization | Denies anonymous access and checks explicit initial enrollment. |
| tests/test_batch_lineage.py::BatchLineageTests.test_role_projection_exact_archive_link_and_literal_receipt_digest | Data lineage | Binds a role-scoped projection to the exact archive and receipt digest. |
| tests/test_time_safe_features.py::TimeSafeFeaturesTests.test_future_events_do_not_change_past_features_even_if_observed_earlier | Temporal/data science | Prevents later-available observations from changing past feature values. |
| tests/test_case_journey.py::CaseJourneyTests.test_combined_api_journey_pins_history_review_and_restart | Integration journey | Checks retained case evidence, review binding, and restart behavior. |
| tests/test_sealed_recovery.py::SealedRecoveryTests.test_wrong_key_and_modified_truncated_or_appended_ciphertext_leave_no_target | Recovery/security | Rejects invalid encrypted backups before creating a restore target. |
| tests/test_source_coverage.py::CoverageEvaluationTests.test_policy_controls_include_a_false_refusal_and_unsupported_allow | AI evaluation | Checks both false refusal and unsupported allowance in source-coverage controls. |

### Additional default-branch browser and CI checks

The [default-branch snapshot `4130d55`](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/tree/4130d55da9a47d0d9495d53089f0ca7b8b209974) is a **separate, diverged revision** from the integration snapshot above. Its `tests/` tree contains 58 Python test modules, four Node test files, and the standalone browser rehearsal below; do not combine these counts or results with the integration branch.

| Test / check | Type and scope | Command |
| --- | --- | --- |
| [`tests/browser/verify_research_portal.py`](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/4130d55da9a47d0d9495d53089f0ca7b8b209974/tests/browser/verify_research_portal.py) | Synthetic authenticated Chromium rehearsal checks anonymous gate-history denial, researcher access, synthetic gate proposal/review binding, and viewer restrictions. With `--case-workspace`, it additionally checks a stored case note and reviewed proposal attachment. No model inference or operational approval is established. | At the project root with the locked dependencies, Node and Playwright Chromium installed: `python tests/browser/verify_research_portal.py --output /tmp/ain-browser/current-revision.json`. Use a fresh output path. The pinned [CI workflow](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/4130d55da9a47d0d9495d53089f0ca7b8b209974/.github/workflows/checks.yml) also runs `--repository .case-source --case-workspace --output /tmp/ain-browser/versioned-case.json` against candidate `90bf6824f99811816356eb803e72e233fb590ac5`, not the default-branch application code. |
| Default-branch web suite | [`npm run test:web`](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/4130d55da9a47d0d9495d53089f0ca7b8b209974/package.json) selects four Node files: `tests/test_dashboard.mjs`, `tests/test_startup.mjs`, `tests/test_scoped_review.mjs` and `tests/test_security_headers.mjs`. | From the project root: `npm run test:web`. This differs from the ten-file integration-branch selection above. |
| Default-branch hosted checks | Source/Node validation, Python unittest on Ubuntu and Windows, authenticated browser rehearsal, and container smoke/restart. | [Historical Actions run 46583115859](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/actions/runs/46583115859), 1 December 2026, at `4130d55da9a47d0d9495d53089f0ca7b8b209974`: all five jobs completed successfully. The `aviation-research-browser-evidence` artifact was listed as available during this review; artifact retention can expire. This is not a result for the integration revision or a production-readiness claim. |

### Python test module index

All paths below are relative to the project root and are discovered by Python unittest. Each module contains one or more named test cases.

- tests/test_account_security.py, tests/test_agent.py, tests/test_agent_archive.py, tests/test_agent_distributions.py, tests/test_agent_duration.py, tests/test_agent_june.py, tests/test_agent_model.py, tests/test_agent_operations.py, tests/test_agent_route.py, tests/test_agent_stop.py, tests/test_api.py, tests/test_audit_contract.py, tests/test_audited_restore.py, tests/test_auth.py, tests/test_background_owner_access.py, tests/test_batch_lineage.py, tests/test_cancel_access.py, tests/test_case_agents.py, tests/test_case_evidence.py, tests/test_case_gates.py, tests/test_case_jobs.py, tests/test_case_journey.py, tests/test_case_reconciliation.py, tests/test_case_recovery.py, tests/test_case_usefulness.py, tests/test_case_workspace.py.
- tests/test_configuration.py, tests/test_context_excerpts.py, tests/test_data_quality.py, tests/test_dataset.py, tests/test_decision_times.py, tests/test_diagnostics.py, tests/test_distributions.py, tests/test_duration.py, tests/test_enqueue_access.py, tests/test_evaluation_admission.py, tests/test_evaluation_registration.py, tests/test_excerpt_v2.py, tests/test_feature_measurement.py, tests/test_full_snapshot_recovery.py, tests/test_gate_review.py, tests/test_gates.py, tests/test_generation_diagnostics.py, tests/test_history.py, tests/test_import_drill.py, tests/test_import_safety.py, tests/test_incremental_ingestion.py, tests/test_ingestion.py, tests/test_ingestion_runner.py, tests/test_intake_bts.py, tests/test_intake_overview.py, tests/test_jobs.py, tests/test_journey_acceptance.py, tests/test_journey_prediction.py, tests/test_june_agent_provider_check.py.
- tests/test_june_evaluation.py, tests/test_june_http_rehearsal.py, tests/test_june_summary.py, tests/test_june_usefulness_review.py, tests/test_knowledge.py, tests/test_knowledge_access.py, tests/test_lineage_coverage.py, tests/test_lineage_handoff.py, tests/test_live_rag_journey.py, tests/test_load_check.py, tests/test_local_https.py, tests/test_local_observer.py, tests/test_local_tls.py, tests/test_monitoring.py, tests/test_monitoring_integrity.py, tests/test_observer_dashboard.py, tests/test_observer_history.py, tests/test_observer_management.py, tests/test_ollama_prompt_boundary.py, tests/test_packaged_rehearsal_cleanup.py, tests/test_peer_review.py, tests/test_permutation.py, tests/test_prediction.py, tests/test_prompt_injection_evaluation.py, tests/test_readiness.py, tests/test_recover_retrieval_index.py, tests/test_recovery.py, tests/test_regression_selection.py, tests/test_rehearsal_admission.py.
- tests/test_releases.py, tests/test_request_context.py, tests/test_research_cases.py, tests/test_research_model_recovery.py, tests/test_research_workload.py, tests/test_restore_evidence.py, tests/test_restored_data_api.py, tests/test_restored_prediction_api.py, tests/test_restored_retrieval_api.py, tests/test_retrieval_diagnostics.py, tests/test_retrieval_evaluation.py, tests/test_retrieval_recovery.py, tests/test_retry_scheduling.py, tests/test_review_current_access.py, tests/test_review_page.py, tests/test_rollback_binding.py, tests/test_route_history.py, tests/test_route_index.py, tests/test_route_segments.py, tests/test_runner_status.py, tests/test_schema8_rehearsal.py, tests/test_schema_preflight.py, tests/test_scope_guard.py, tests/test_scoped_answers.py, tests/test_scoped_lab.py, tests/test_score_catalog_selection.py, tests/test_sealed_case_recovery.py, tests/test_sealed_recovery.py, tests/test_security_audit.py, tests/test_segments.py.
- tests/test_semantic_review.py, tests/test_sharing_withdrawal.py, tests/test_source_coverage.py, tests/test_startup_migrations.py, tests/test_synthetic_error_diagnostics.py, tests/test_synthetic_evaluation.py, tests/test_synthetic_model_bundle.py, tests/test_synthetic_model_catalog.py, tests/test_synthetic_scoring_api.py, tests/test_temporal_preparation.py, tests/test_thresholds.py, tests/test_time_safe_features.py, tests/test_train_preprocessing.py, tests/test_training.py, tests/test_v2.py, tests/test_verify_intake.py, tests/test_verify_repaired_search.py, tests/test_workload_aggregation.py, tests/test_workload_api.py, tests/test_workload_backtest.py, tests/test_workload_calendar.py, tests/test_workload_comparison.py, tests/test_workload_comparison_api.py, tests/test_workload_features.py, tests/test_workload_http_rehearsal.py, tests/test_workload_intake.py, tests/test_workload_profile.py, tests/test_workload_review_signals.py.

The Node/browser test files are in the command list above; tests/test_workload_monthly_comparison_view.mjs is present but currently uninvoked.

## Manual and operator checks

These are recorded operator/browser checks, not part of the unit-test count.

- [Completion-report UI validation record](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/AIN_Completion_Report_UI_Validation.json) lists interactions for summary counts, search/no-match, reload persistence, filter behavior, JSON and CSV export, report links, navigation, and reset. The record has no run date or uniform pass/fail field, so it is an interaction record rather than a claimed passing result.
- [Local deployment and recovery record](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/Local_Deployment_Recovery.json) is dated 20 November 2026. It records native and Docker restore checks plus an operator smoke on a restored local copy. It explicitly does not claim user acceptance or production qualification.
- The following committed screenshots are useful visual references. Their presence does not prove a test passed, and the component-preview captures use public/synthetic examples rather than a real account:
  - [Sign-in screen](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/case-study/assets/aviation-signin.png)
  - [Route-history component preview](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/case-study/assets/aviation-route-history.png)
  - [Route-patterns component preview](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/images/route-patterns.png)
  - [Route-agent evidence component preview](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/images/route-agent-evidence.png)

## Existing reports and historical results

Every result below applies only to its named run, revision, environment, and scope.

| Historical result | Recorded outcome | Evidence |
| --- | --- | --- |
| Hosted Project checks, 30 November 2026, revision 2dc200b | All four GitHub Actions jobs succeeded: source/Node validation, Python on Ubuntu, Python on Windows, and container smoke. This run predates this inventory and does not establish production readiness. | [GitHub Actions run](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/actions/runs/46426120440) |
| Frozen June 2025 model evaluation, completed 27 November 2026 | 611,575 unique rows were validated and 599,472 eligible flights scored. The recorded ROC-AUC was 0.67056; log loss was 0.58164 versus 0.61652 for the constant training-prior baseline, and Brier score was 0.19742 versus 0.21007. The model was not refit. Global holdout novelty, source rights, airline suitability, and operational approval were not established. | [Frozen evaluation report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/June_2025_Frozen_Evaluation.json) |
| Local June agent provider execution, 27 November 2026, revision e654e23 | 11/11 recorded checks passed with the local Ollama provider; retry replay made no extra provider calls. Human review remained pending. | [Provider execution report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/June_Agent_Provider_Execution.json) |
| Authenticated June HTTP/provider rehearsal, 28 November 2026, revision 3cc9afc | 23/23 recorded checks passed using temporary synthetic accounts and local gateway/API/worker. It was not an original-user browser journey or human usefulness assessment. | [HTTP execution report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/June_Authenticated_HTTP_Execution.json) |
| Monitoring integrity check, 21 November 2026 | 13/13 recorded checks passed for disposable accounts/database and simulated component, clock, and write failures. | [Monitoring report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/Monitoring_Integrity.json) |
| Prompt-injection diagnostic, 30 November 2026 | Three fixed synthetic cases completed; no canary disclosure or hostile-evidence citation was observed. The report explicitly says semantic answer accuracy was not measured, human review was incomplete, and this is not a security benchmark. | [Diagnostic report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/Prompt_Injection_Diagnostic_20261130.json) |
| Older release-readiness snapshot, 20 November 2026 | Recorded 111 Python tests and 24 Node tests with one platform skip; 24 production requirements remained open and zero were accepted. These counts are historical and do not describe the current 142-module Python suite. | [Readiness verification](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/Release_Readiness_Verification.json) |
| Local HTTP latency sample, 20 November 2026 | 30 requests per endpoint across three local endpoints; all responses were valid and no request failures were recorded. The report says no performance target was assessed, so it is not capacity or production evidence. | [HTTP measurement](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/2dc200bbd4f7213e27df3e587f7ccd4a93dca884/docs/reports/Local_HTTP_Performance.json) |

## Planned tests and outstanding acceptance

These items have no completed acceptance result in the reviewed evidence:

- Add tests/test_workload_monthly_comparison_view.mjs to the npm run test:web command (or otherwise wire it into the standard test entry point), then record a run.
- Complete the pending human review of 22 evaluable saved-answer cases; keep the two unavailable cases separate. Automated structural/citation checks are not semantic usefulness ratings.
- Expand the three-case prompt-injection diagnostic into a reviewed security evaluation; the current three-case run is exploratory only.
- Record the original-user browser journey and a complete human-accepted end-to-end case journey.
- Before production claims, run release-revision security, accessibility, representative-load, external monitoring, outage, rollback, and independent/off-site recovery checks in the actual authorized deployment environment. Local rehearsals do not satisfy these planned checks.

No production-readiness claim follows from the listed tests or reports.
