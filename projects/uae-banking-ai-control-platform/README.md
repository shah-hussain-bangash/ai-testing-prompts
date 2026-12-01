# UAE Banking AI Control Platform testing

[Original repository](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform) · [Reviewed source revision `37700b1`](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/tree/37700b1935e1eb1d22b7742ee21a65822ba1a7b0) on `codex/connected-dashboard`. The original repository requires authorized GitHub access.

## Automated tests

### Commands

Run from the original repository root. The Actions workflow specifies Python 3.11 and Node.js 22. Tesseract with English language data is needed for the image-only OCR fixture. The bilingual text-layer fixture runs without it.

```text
python -m pip install -r backend/requirements-dev.txt
python -m unittest discover -s backend -v
python -m unittest discover -s backend -p test_service_connections.py -v
node --check backend/app.js
node --check prototype/app.js
node --check prototype/banking-operations.js
node --check prototype/future-data.js
```

The third command runs the connector tests by themselves. The [.github/workflows/platform-checks.yml](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/.github/workflows/platform-checks.yml) workflow defines Ubuntu and Windows jobs, runs the Python suite and JavaScript syntax checks, and installs OCR on Ubuntu. Its additional syntax command for `prototype/datanexus-overview.js` references a path absent from this revision. A hosted Actions result for the reviewed revision was not verified.

### Committed test inventory

The 32 names below are declared Python tests. Several exercise multiple scenarios or subtests.

#### Credit workflow and API integration

[backend/test_app.py](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/backend/test_app.py) · `CreditWorkflowTests`

| Test name | Type | What it verifies |
| --- | --- | --- |
| `test_approver_can_cancel_unused_capacity_and_decline_draft_terms` | API integration | Approver actions cancel unused capacity and reject proposed terms. |
| `test_bilingual_pdf_to_booking_and_covenant` | End-to-end integration | A bilingual text-layer PDF retains cited fields through review, booking, and covenant checks. |
| `test_booking_rejects_changed_approved_terms` | Negative regression | Booking rejects terms that changed after approval. |
| `test_case_evidence_pack_has_role_guards_and_a_verifiable_digest` | Authorization and evidence integration | Evidence export permissions, digest verification, and issuance history controls. |
| `test_concurrent_decisions_commit_once` | Concurrency | Concurrent decisions commit once. |
| `test_connected_dashboard_routes_and_auditor_portfolio` | Route and authorization smoke test | Dashboard routes respond and portfolio access is restricted to the auditor. |
| `test_english_image_only_scan` | OCR integration | An English image-only fixture yields three expected amounts marked as OCR. |
| `test_existing_single_release_migrates_without_duplicate_exposure` | Migration regression | A historical single release migrates without duplicating exposure. |
| `test_expired_group_reservation_reopens_headroom_and_blocks_booking` | State transition | Expired reservations free group headroom and prevent booking against the expired reservation. |
| `test_facility_terms_collateral_and_waiver_lifecycle` | Servicing integration | Versioned terms, collateral, and covenant waivers progress through the expected review steps. |
| `test_full_workflow_and_evidence` | End-to-end integration | Synthetic credit intake, independent review, and approval preserve supporting evidence. |
| `test_group_limit_is_atomic_and_booking_converts_exposure` | Transaction and limit integration | Group limit reservations are atomic and booking moves approved exposure from reserved to booked. |
| `test_intake_replay_and_append_only_audit` | Idempotency and audit | Intake retry is safe and existing audit entries cannot be rewritten. |
| `test_invalid_inputs_and_zero_debt` | Input validation | Invalid inputs are rejected and zero debt does not cause a division error. |
| `test_multi_drawdown_capacity_timeout_and_repayment_reversal` | Servicing integration | Drawdown capacity, timeout recovery, and repayment reversal reconcile correctly. |
| `test_permissions_and_transition_guards` | Authorization and negative integration | Unauthorized roles and invalid workflow transitions are blocked. |
| `test_portal_assets` | HTTP smoke and header check | Core assets and OpenAPI load, and the page declares a same-origin script policy. |

#### Banking operations

[backend/test_banking_operations.py](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/backend/test_banking_operations.py) · `BankingOperationsTests`

| Test name | Type | What it verifies |
| --- | --- | --- |
| `test_all_modules_persist_findings_and_enforce_independent_review` | API integration | Synthetic findings persist across restart and each tested module enforces independent review. |
| `test_delegated_workspaces_preserve_history_without_new_activity` | Authorization and migration regression | Historical delegated records stay readable to authorized roles and reject new activity. |
| `test_disbursement_validates_inputs_and_flags_unready_releases` | Input and rule validation | Invalid inputs fail validation and unconfirmed or out-of-range releases are flagged. |

#### Reporting aggregation

[backend/test_datanexus_overview.py](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/backend/test_datanexus_overview.py) · `DataNexusOverviewTests`

| Test name | Type | What it verifies |
| --- | --- | --- |
| `test_overview_preserves_power_bi_aggregation_and_omits_source_rows` | Unit and data reconciliation | Synthetic reporting inputs aggregate to expected values, omit source rows, and reject an unreconciled snapshot. |

#### Integrated platform

[backend/test_platform.py](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/backend/test_platform.py) · `IntegratedPlatformTests`

| Test name | Type | What it verifies |
| --- | --- | --- |
| `test_integrated_lifecycle` | End-to-end integration | Synthetic evidence, screening, booking recovery, and the reporting feed reconcile with a single committed booking. |
| `test_restriction_cannot_be_overwritten_or_bypassed` | Negative workflow regression | A restricted case cannot be cleared or advanced through other workflow actions. |

#### Reporting consumer

[backend/test_reporting_consumer.py](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/backend/test_reporting_consumer.py) · `ReportingConsumerTests`

| Test name | Type | What it verifies |
| --- | --- | --- |
| `test_conflicting_replay_and_wrong_source_fail` | Negative contract test | Conflicting replay and envelopes from a different source are rejected. |
| `test_page_failure_does_not_advance_checkpoint` | Failure recovery | An incomplete page cannot advance the saved checkpoint. |
| `test_restart_and_replay_over_real_api_contract` | Contract integration | A restarted consumer replays the local API feed safely from its committed checkpoint. |
| `test_source_identity_and_bearer_transport` | Transport contract | Source identity and bearer authentication are enforced for the local feed. |

#### Connected applications and reconciliation

[backend/test_service_connections.py](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/backend/test_service_connections.py) · `ConnectedWorkflowTests`

| Test name | Type | What it verifies |
| --- | --- | --- |
| `test_all_application_sidebar_entries_redirect_to_configured_portals` | Route contract | The four sidebar launch routes use their configured targets. |
| `test_desktop_report_requires_a_local_same_origin_post` | Request validation | Desktop report launch accepts the local same-origin POST and rejects disallowed request forms. |
| `test_facility_comparison_detects_offsetting_amounts_and_unmatched_bookings` | Unit reconciliation | Offsetting amounts, mismatched booking sequences, and missing or unexpected records are detected even when totals agree. |
| `test_finagent_retry_and_review_bound_to_nexus_and_reporting` | Mocked connector and API integration | Referral retry and decision gates, reporting replay, per-facility sign-off, escalation evidence, deadline filters, and workload totals behave as asserted. |
| `test_nawa_portal_link_is_optional_and_rejects_untrusted_url_forms` | Configuration and request validation | The optional NAWA portal link rejects disallowed configured URL forms. |

### Local browser scripts

These Playwright checks live in the local workspace beside the project. The original repository does not track these scripts. Commands below assume Windows, Edge, Node.js, and the harness dependencies in `work/browser-check/package.json`.

| Test name and location | Type | What it verifies | Command from `work/` |
| --- | --- | --- | --- |
| `browser-check/credit-controls.cjs` | Browser end-to-end regression | Synthetic role workflows, evidence, booking and servicing, reconciliation sign-off, filtered escalation history, and deadline workload counts. | `node browser-check/credit-controls.cjs --datanexus` |
| `browser-check/application-menu.cjs` | Responsive browser smoke | Sidebar navigation, active route, mobile menu, and standalone preview. | `node browser-check/application-menu.cjs` |
| `browser-check/all-direct-portals.cjs` | Connected browser smoke | Four configured portal launches, Back navigation, preserved standalone sign-in, and the separate DataNexus desktop report handoff. | `node browser-check/all-direct-portals.cjs` |

The Credit Controls check expects the local isolated launcher `integration-runtime/run-credit-controls.py` at port `8011`, its standard output in `integration-runtime/banking-credit-controls-8011.log`, and a disposable DataNexus projection database. Configure `CREDIT_DATANEXUS_REPO` and `CREDIT_DATANEXUS_DB` for the isolated launcher and browser process. The harness checks that the projection database lives under `integration-runtime/` with a name in the form `browser-reconciliation-resolution-<32 lowercase hex characters>.sqlite3`. The two portal smoke checks expect the connected dashboard at port `8010`. Keep the launcher log local because it contains temporary demo credentials. [Connector test setup](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/docs/connected-projects.md#walk-through-the-connections)

### Test results

| Date (Dubai) | Evidence | Observed result |
| --- | --- | --- |
| 1 December 2026 | Local Windows backend rerun with Python 3.12.10 on revision `37700b1`, `python -m unittest discover -s backend -v` | **31 passed, 1 skipped, 0 failed** across 32 tests in 10.544 seconds. The image-only OCR fixture was skipped because Tesseract was unavailable. The bilingual text-layer fixture passed. |
| 1 December 2026 | Local Windows JavaScript syntax checks with Node.js 24.21.0 on revision `37700b1` | All four checked-in scripts listed above passed. The workflow's extra `prototype/datanexus-overview.js` command returned `MODULE_NOT_FOUND`. |
| 30 November 2026 · historical | Local Windows Edge run of `credit-controls.cjs --datanexus` while validating the changes published in [`37700b1`](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/commit/37700b1935e1eb1d22b7742ee21a65822ba1a7b0) | The scripted run completed successfully with isolated synthetic data and verified the reconciliation workload counts alongside the existing workflow assertions. No standalone browser report was available for citation. |

## Manual checks

| Historical evidence | What was checked | Observed result |
| --- | --- | --- |
| Local connector walkthrough, date not specified in the record | Submit a synthetic bilingual document, request and refresh a FinAgent referral, run the NEXUS policy check, then sync and replay the DataNexus feed. | The walkthrough records referral creation and refresh, a pending-review clearance block, bilingual citations, a NEXUS policy decision, and successful replay of a confirmed synthetic booking. [Original verification record](https://github.com/shah-hussain-bangash/uae-banking-ai-control-platform/blob/37700b1935e1eb1d22b7742ee21a65822ba1a7b0/docs/connected-projects.md#walk-through-the-connections) |
| 28 November 2026 · historical browser screenshot | Check that the Workbench renders the local DataNexus reporting overview. | The capture shows the overview rendered with eight domains and a **9/9** indicator for the embedded DataNexus reporting snapshot dated 27 November. That indicator describes the DataNexus snapshot. |

![Historical Workbench browser check showing the rendered DataNexus overview and its reporting-check indicator](evidence/datanexus-reporting-browser-check.png)

## Planned tests

These checks have no recorded result in this inventory.

| Test name | Type | Expected verification |
| --- | --- | --- |
| Windows image-only OCR rerun | OCR regression | With Tesseract and English language data available, run `test_english_image_only_scan` and compare the three extracted amounts to the fixture. |
| Connected staging replay and recovery | End-to-end acceptance | In a bank-approved test environment, verify connector recovery, review authorization, idempotent replay, and reconciliation to the staging ledger using synthetic cases. |
| Reconciliation accessibility walkthrough | Manual accessibility | Use keyboard navigation and a screen reader to check route transitions, queue filters, feedback, and downloads. |
