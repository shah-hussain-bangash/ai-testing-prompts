# DataNexus AI Enterprise testing inventory

Reviewed 1 December 2026 (Dubai). [Original DataNexus AI Enterprise repository](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise).

The published inventory covers 59 Python suite files at [revision `e0c51d2`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/tree/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde) from [Power BI draft pull request #29](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/pull/29). Local checks below identify their own evidence and environment. This inventory records existing runs.

## Automated tests

### Additional default-branch browser acceptance suite

The [`tests/browser/test_dashboard_acceptance.py`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/bccd9c029dacedb735d731a8cc52943c0c145981/tests/browser/test_dashboard_acceptance.py) suite is present at default-branch revision [`bccd9c0`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/tree/bccd9c029dacedb735d731a8cc52943c0c145981). It is a **separate baseline** from the Power BI PR revision above. The suite uses Playwright/Chromium and a running local portal; it skips if Playwright is unavailable. The following are existing test declarations, not evidence of a completed run:

| Test name | Browser check |
| --- | --- |
| `test_01_all_seven_domain_navigation` | Navigates the seven listed historical domain views. |
| `test_02_72_capability_studio_search_and_tabs` | Checks capability studio navigation and tabs. |
| `test_03_76_task_roadmap_search_filters_and_status` | Checks task search, workstream filtering and status wording. |
| `test_04_ux_enhancement_navigation_and_keyboard_command` | Checks notification navigation and keyboard command-palette behavior. |
| `test_05_studio_routes_are_not_presented_as_live` | Checks design-fixture warnings on studio routes. |
| `test_06_mobile_menu_and_reflow` | Checks a mobile viewport and navigation menu. |
| `test_07_original_aviation_and_property_routes` | Checks the root and Dubai property routes and main landmark. |
| `test_08_palette_focus_trap_and_restoration` | Checks command-palette focus wrapping and restoration. |
| `test_09_mobile_horizontal_reflow_of_roadmap_and_studios` | Checks horizontal reflow on mobile views. |
| `test_10_real_reporting_explorer_filters_with_mocked_authenticated_response` | Checks reporting explorer filters using a mocked authenticated response. |
| `test_11_historical_reporting_no_session_shows_unavailable` | Checks the unavailable state when no session is present. |

From the original repository root, install Playwright and Chromium (`python -m pip install playwright`, then `python -m playwright install chromium`), start the local portal, and run `python -m unittest discover -s tests/browser -p 'test_*.py' -v`. The suite defaults to `http://127.0.0.1:13000`; `DATANEXUS_BASE_URL` can select a local test origin. On failure it may create screenshots in `data/dev/browser-acceptance` (configurable via `DATANEXUS_BROWSER_ARTIFACTS`). No verified screenshot or passing run for this suite was identified during this review; those conditional artifacts are not presented as results.



Run these commands from the original repository root at the pinned revision. Substitute any listed filename in the focused command. The file links show the individual test names and assertions.

```bash
python -m unittest discover -s tests -v
python -m unittest discover -s tests -p 'test_powerbi_all_data_page.py' -v
python -m compileall -q datanexus
```

| Suite and type | What it verifies | Files under `tests/` |
| --- | --- | --- |
| Event and storage · unit and contract | Streaming envelopes, Spark and Iceberg contracts, storage and lakehouse catalog behavior, audit evidence, and source registration. | [test_streaming.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_streaming.py), [test_spark_stream_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_spark_stream_contract.py), [test_iceberg_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_iceberg_contract.py), [test_lakehouse.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_lakehouse.py), [test_phase2f_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_phase2f_contract.py), [test_phase2g_audit.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_phase2g_audit.py), [test_source_registry.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_source_registry.py) |
| NYC TLC taxi · data quality and reconciliation | Inventory, Bronze loading, validation, acceptance and quarantine, Silver/Gold transforms, and reporting totals. | [test_nyc_tlc_inventory.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nyc_tlc_inventory.py), [test_nyc_tlc_bronze.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nyc_tlc_bronze.py), [test_nyc_tlc_validation.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nyc_tlc_validation.py), [test_nyc_tlc_quality.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nyc_tlc_quality.py), [test_nyc_tlc_silver_gold.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nyc_tlc_silver_gold.py), [test_nyc_tlc_reporting.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nyc_tlc_reporting.py) |
| Historical domain ingestion · data validation | Bounded earthquake, weather, coastal, river, EIA and Dubai transaction fixtures and the derived preview. | [test_usgs_seismic.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_usgs_seismic.py), [test_noaa_weather.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_noaa_weather.py), [test_noaa_coastal.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_noaa_coastal.py), [test_usgs_river.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_usgs_river.py), [test_eia_energy.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_eia_energy.py), [test_eia930_bulk.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_eia930_bulk.py), [test_dld_transactions.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_dld_transactions.py), [test_multidomain_preview.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_multidomain_preview.py) |
| Recent provider snapshots · unit and fixture regression | Normalizes stored earthquake, NWS, coastal and river readings and validates a 24-hour PJM demand export. | [test_usgs_recent.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_usgs_recent.py), [test_nws_recent.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_nws_recent.py), [test_noaa_coastal_recent.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_noaa_coastal_recent.py), [test_usgs_river_recent.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_usgs_river_recent.py), [test_eia930_recent.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_eia930_recent.py) |
| MTA feeds · integration contracts and resilience | GTFS parsing, bounded ingestion, Kafka producer and consumer handling, observations, alerts, recovery evidence and local restart coverage. | [test_mta_gtfs.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_gtfs.py), [test_mta_bounded.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_bounded.py), [test_mta_kafka_producer.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_kafka_producer.py), [test_mta_kafka_consumer.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_kafka_consumer.py), [test_mta_observations.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_observations.py), [test_mta_monitor.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_monitor.py), [test_mta_alerts.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_alerts.py), [test_mta_alert_history.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_alert_history.py), [test_mta_resilience.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_resilience.py), [test_mta_recovery_evidence.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_recovery_evidence.py), [test_mta_restart_lab.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_restart_lab.py), [test_mta_incident_review.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_mta_incident_review.py) |
| Portal · API contract, authorization and UI regression | API responses, authentication, permissions, audit, login throttling, and refresh contracts. | [test_portal_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_portal_contract.py), [test_portal_auth_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_portal_auth_contract.py), [test_portal_authorization_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_portal_authorization_contract.py), [test_portal_audit_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_portal_audit_contract.py), [test_login_throttle.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_login_throttle.py), [test_portal_visual_refresh.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_portal_visual_refresh.py) |
| Portal views · UI contract regression | Rendering contracts for domain controls, evidence views and data presentation. | [test_advanced_enterprise_studios.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_advanced_enterprise_studios.py), [test_backend_evidence_ui.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_backend_evidence_ui.py), [test_capability_ui_studio.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_capability_ui_studio.py), [test_dubai_property_design_contract.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_dubai_property_design_contract.py), [test_enterprise_ui_experience.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_enterprise_ui_experience.py), [test_experience_extensions_ui.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_experience_extensions_ui.py), [test_historical_gold_explorer_ui.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_historical_gold_explorer_ui.py), [test_implementation_roadmap_ui.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_implementation_roadmap_ui.py), [test_interactive_domain_design.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_interactive_domain_design.py) |
| Production gate · negative tests | Rejects missing evidence, self-claimed approvals, invalid dates and incomplete controls. | [test_production_release_gate.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_production_release_gate.py) |

### Power BI tests

| Suite and type | What it verifies | Files under `tests/` |
| --- | --- | --- |
| All Data page · report contract | Checks date axes, measure bindings, the taxi source-month filter, and retention of historical charts with the recent panel. | [test_powerbi_all_data_page.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_powerbi_all_data_page.py) |
| Domain connection · integration contract | Checks local import bindings and that a rejected export preserves the previous snapshot. | [test_powerbi_domain_connections.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_powerbi_domain_connections.py) |
| Snapshot verification · data regression | Reconciles nine chart inputs and catches empty charts, mismatched taxi totals, and missing values. | [test_powerbi_snapshot_verification.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_powerbi_snapshot_verification.py) |
| Recent readings panel · unit | Preserves source UTC and units and makes missing snapshots visible. | [test_powerbi_recent_panel.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_powerbi_recent_panel.py) |
| Power BI GitHub sync guard · regression | Checks renamed project staging and rejects missing definitions and out-of-scope pending changes. | [test_powerbi_sync_guard.py](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/tests/test_powerbi_sync_guard.py) |

Named cases include `test_reconciles_nine_chart_inputs`, `test_keeps_out_of_month_trips_in_reconciliation_but_excludes_them_from_chart`, `test_rejected_guarded_export_preserves_previous_snapshot`, and `test_published_reading_preserves_utc_time_and_units`.

Run the Power BI suite group with `python -m unittest discover -s tests -p "test_powerbi_*.py" -v`. The [file-level snapshot verifier](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/scripts/verify_powerbi_snapshot.py) checks the reporting files directly.

```bash
python scripts/verify_powerbi_snapshot.py --overview "<overview.json>" --taxi-preview "<reporting_preview.json>"
```

### Local feed verification · 1 December 2026

Two focused runs in a local DataNexus checkout passed. The MTA recovery, restart-contract, resilience, and ledger-restore group passed **24 of 24** tests with `python -B -m unittest discover -s tests -p 'test_mta_re*.py' -v`. The five provider snapshot suites passed **16 of 16** tests with `python -B -m unittest discover -s tests -p 'test_*recent.py' -v`. These counts apply to the local checkout.

### Local phase verification · 1 December 2026

| Test and type | Recorded result |
| --- | --- |
| G2 source validation and replay · automated | **59 passed** across recent-source, MTA recovery, streaming, lakehouse and Spark contract suites. The host run passed 58 and skipped the PySpark runtime case. That case separately passed in the existing Spark 3.5.5 container using the synthetic fixture and no external network. |
| G3 governed AI and access · automated | **27 passed** across the metrics assistant, model router, MTA investigation, human review, portal authorization and audit suites. |
| G3 local model · synthetic acceptance | The warm `qwen3:8b` run under the normal five-second timeout met **2 of 6** expectations. Four supported questions returned no cited answer. Two unsupported questions abstained, including one rejected before model access. Evidence `work/datanexus-completion-rehearsal/local-ai-assistant-acceptance.json` in the local workspace. |
| G4 portal load · synthetic in-process benchmark | **3,000 requests, zero failures**, with 10,000 seeded events and 1, 4, 12 and 24 workers. The overview endpoint p95 was **6.42 ms** at one worker and **415.87 ms** at 24 workers. Run `python -B scripts/benchmark_portal_reads.py --workers 1 4 12 24 --requests-per-route 250`. Evidence `work/datanexus-completion-rehearsal/portal-read-load.json`. |
| G4/G5 monitoring and release checks · automated | **9 passed** across request metrics, alert rules, resource accounting and release-gate tests. The local gate still had **0 of 16 controls with approved evidence**. |
| G5 local deployment · smoke check | Docker Compose validation passed. The local sign-in, capabilities and implementation routes each responded with HTTP 200. |

### Historical GitHub Actions results · 30 November 2026

Four workflows succeeded on the pinned pull-request revision. The run links show the individual jobs and steps.

| Workflow and type | What it checks | Historical result |
| --- | --- | --- |
| [Phase 2 unit tests](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/.github/workflows/phase2-tests.yml) | Python discovery and compilation using the commands above. | [Succeeded](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/actions/runs/46405200466) |
| [Phase 2B lakehouse reference tests](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/.github/workflows/phase2b-tests.yml) | Python discovery and compilation, including the lakehouse reference suite. | [Succeeded](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/actions/runs/46405200414) |
| [Phase 2C Spark smoke](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/.github/workflows/phase2c-spark-smoke.yml) | Processes two synthetic events and checks Silver, Gold and quarantine success markers. | [Succeeded](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/actions/runs/46405200396) |
| [Documentation checks](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/.github/workflows/docs-check.yml) | Checks required files are nonempty and parses the event-envelope schema with `python -m json.tool contracts/schemas/event-envelope.schema.json`. | [Succeeded](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/actions/runs/46405200493) |

The Spark smoke test uses Java 17 and PySpark 3.5.5.

```bash
python -m pip install pyspark==3.5.5
spark-submit --master 'local[2]' pipelines/spark_medallion.py --input tests/fixtures/spark-silver.jsonl --output /tmp/datanexus-spark-smoke --expected-events 2
```

Two additional scoped workflows exist. This inventory has no recorded outcome for them on the pinned revision.

| Workflow | Command and verification |
| --- | --- |
| [Portal Contract Tests](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/.github/workflows/portal-contract.yml) | Install the portal test dependencies with `python -m pip install -r apps/api/requirements.txt "httpx>=0.27,<1"`, then run `python -m unittest discover -s tests -v`. |
| [Production Release Gate](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/.github/workflows/production-readiness.yml) | `python -m unittest discover -s tests -p "test_production_release_gate.py" -v` checks fail-closed behavior. `python scripts/release_gate.py --json` generates the separate readiness audit. |

### Hosted visitor smoke test · 1 December 2026

A one-off PowerShell HTTP check passed against the [Render demo](https://datanexus-demo.onrender.com/sign-in) at [deployment commit `abaefba`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/abaefba1ed27df564646616e7764ed0a22d00fee). The check used a separate visitor session and was run outside GitHub Actions.

| Check | Observed result |
| --- | --- |
| Sign-in page and visitor login | `GET /sign-in` and `POST /api/auth/login` returned HTTP 200. `GET /api/auth/me` reported the `demo_viewer` role. |
| Workspace overview | `GET /workspaces` returned HTTP 200 and contained eight domain cards and the capability catalog shortcut. |
| Visitor read access | The overview and catalog endpoints returned HTTP 200. |
| Public audit route | `GET /api/portal/audit` returned HTTP 404. |
| Sign-out | `POST /api/auth/logout` returned HTTP 200. A subsequent `GET /api/auth/me` with the same cookie jar returned HTTP 401. |

### Hosted release smoke retest · 1 December 2026

**Passed** on [release commit `477c43f`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/477c43f1a31f478a5cc32b3e86a5fd49dad296cf). The Python visitor smoke test below and the supplementary HTTP checks exited with code 0. The retest verified sign-in, eight domain cards, catalog access, audit route availability (HTTP 404), and session invalidation on sign-out. A fresh signed-out request to a filtered historical view preserved its full destination in the sign-in redirect. The sign-in background, project illustration, and logo each returned HTTP 200 with WebP content type.

#### Repeat the hosted smoke test

Save the following as `check-public-demo.py` and run `python check-public-demo.py` with Python 3. The script uses a fresh cookie jar and the published read-only visitor credentials. It requires no third-party Python packages.

```python
import http.cookiejar
import json
import time
from urllib.error import HTTPError
from urllib.request import Request, build_opener, HTTPCookieProcessor

base = "https://datanexus-demo.onrender.com"
client = build_opener(HTTPCookieProcessor(http.cookiejar.CookieJar()))

def request(path, expected, *, method="GET", payload=None):
    headers = {"Origin": base} if method == "POST" else {}
    data = None
    if payload is not None:
        headers["Content-Type"] = "application/json"
        data = json.dumps(payload).encode()
    try:
        response = client.open(Request(base + path, data, headers, method=method), timeout=60)
    except HTTPError as error:
        response = error
    with response:
        if response.status != expected:
            raise RuntimeError(f"{path}: expected {expected}, received {response.status}")
        return response.read()

for attempt in range(12):
    if b"Launch live demo" in request("/sign-in", 200):
        break
    if attempt == 11:
        raise RuntimeError("Render did not finish starting")
    time.sleep(5)

request("/api/auth/login", 200, method="POST",
        payload={"username": "demo", "password": "DataNexus-Preview-2026"})
assert json.loads(request("/api/auth/me", 200))["role"] == "demo_viewer"
workspace = request("/workspaces", 200)
assert workspace.count(b'class="nx-home-tile"') == 8
assert b"Browse 72 capability designs" in workspace
request("/api/portal/overview", 200)
request("/api/portal/catalog", 200)
request("/api/portal/audit", 404)
request("/api/auth/logout", 200, method="POST")
request("/api/auth/me", 401)
print("PASS: visitor login, eight domains, catalog, public audit route, and sign-out.")
```

**Recorded result · 1 December 2026.** The script completed with exit code 0 against the hosted demo.

## Manual checks and local rehearsals

These are historical observations. Local filenames identify the source records. The screenshots below are existing published evidence.

| Check and type | Recorded result and evidence |
| --- | --- |
| January 2024 NYC taxi reconciliation · Power BI integrity check | The published report captured on 27 November 2026 shows **9 of 9** local integrity checks passed. **2,964,624** source rows reconcile to **2,926,996** accepted and **37,628** quarantined. Excluding **17** accepted trips outside January gives **2,926,979** trips across 31 pickup dates. [Published report](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/360021d7ce2ddcfd4b49faad75b2bf09e066858c/README.md#power-bi-data-analysis-report) |
| Aviation restart and replay · local integration rehearsal | On 28 November 2026, a fixture exercise confirmed broker restart, checkpoint resume, deduplication and one malformed record in quarantine. Gold stayed at one reporting row. Power BI Desktop imported **2 events and 2 aircraft**. Evidence `outputs/G2_Aviation_Replay_Evidence.json`. |
| Power BI All Data · local model reconciliation | On 30 November 2026, the open Desktop model matched **9 of 9 charts across 8 domains** to stored sources and produced nonblank plotting values. Evidence `outputs/G5_PowerBI_8_Domains_Desktop_Verification.json` and `outputs/G5_PowerBI_8_Domains_Taxi_Verification.json`. |
| Power BI refresh timestamps · local diagnostic | On 30 November 2026 at 06:55 UTC, the comparison recorded **0 of 9 partitions** advanced and **refresh pending** at that point. Evidence `outputs/G5_PowerBI_Refresh_Verification.json`. |
| Snapshot export rejection · local fault injection | Deliberately empty weather data caused the guarded export to reject the candidate and preserve the previous snapshot. Evidence `outputs/G5_PowerBI_Guarded_Export.json`. |
| Interactive single-page report · Desktop visual check | On 30 November 2026, the report opened as **Page 1 of 1**, rendered the default taxi trend and observations, and displayed five recent readings. A later refresh displayed four newer provider readings and the retained PJM reading. Full dropdown switching was pending at that point. |
| Report selector · Desktop UI regression | On 1 December 2026, all **9 of 9** options across eight domains switched the trend, latest historical value with units, date range and observation rows on the same page. The five recent readings stayed visible. The run returned to NYC Yellow Taxi. |
| Production readiness · local automated gate | On 1 December 2026, **4 of 4** release-gate unit tests passed. A separate audit of the local evidence set reported **blocked, 0 of 16 controls with approved evidence**. Commands are in the Automated tests section. |
| MTA ledger backup and restore · synthetic local rehearsal | The restored ledger reconciled **3 requests and 2 decisions**. The record does not specify the run date. Evidence `outputs/G4_MTA_Review_Restore_Evidence.json`. |
| Portal read and rollback · synthetic local rehearsals | The in-process baseline recorded **540 requests and zero failures**. Separate Docker records marked the API image, configuration, web entry point and review-ledger rollbacks as verified. Evidence `outputs/G4_Portal_Read_Baseline.json` and `outputs/G5_Portal_*Rollback.json`. |

| MTA broker restart · synthetic local integration | On 1 December 2026, the dedicated single-node Redpanda container restarted. The stored record at offset 0 and the consumer group's committed next offset 1 survived. A new record was published and read at offset 1. The lab used `scripts/mta_restart_lab.py --phase prepare` and `--phase verify` around an explicit container restart. Evidence `work/datanexus-mta-restart-lab-d6ebc2e9/verification.json` in the local testing workspace. |

### Hosted sign-in and portal browser check · 1 December 2026

After Render woke from idle, the updated sign-in page loaded. The workspace overview displayed eight domain cards and four shortcuts. The hosted check covered the synthetic demo and is separate from the historical local browser suite above.

To repeat the browser check, open the [hosted sign-in page](https://datanexus-demo.onrender.com/sign-in), select **Launch live demo**, check the eight domain cards, and select **Sign out**. Reopen the workspace URL to check that it redirects to sign-in.

### Hosted domain navigation and capability catalog · 1 December 2026

These browser checks passed on the [hosted demo](https://datanexus-demo.onrender.com/sign-in) at [deployment commit `abaefba`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/abaefba1ed27df564646616e7764ed0a22d00fee).

| Check | Observed result |
| --- | --- |
| Open all eight domain cards | Aviation opened Command Overview. Urban Mobility, Weather & Climate, Seismic Activity, Coastal Water Levels, River & Watershed, Dubai Property, and Energy Grid each opened Historical Analytics with the matching domain in the URL. |
| Browse all capability workstreams | Eight workstreams rendered 72 unique capability IDs. In catalog order, their counts were 12, 8, 10, 10, 8, 7, 9, and 8. |
| Search with no matches | The selected workstream displayed its no-results message for an unmatched query. |

To repeat, launch the demo and open each card from **Overview**, returning to **Overview** between cards. Select **Browse 72 capability designs**, visit each workstream, and enter an unmatched value in **Search capabilities**.

### Hosted mobile studio navigation · 1 December 2026

At a 390 × 844 CSS pixel viewport, each overview shortcut opened its expected view with no horizontal page overflow. After each visit, **Open menu** → **Overview** returned to the domain cards and closed the mobile drawer.

| Shortcut | Verified view |
| --- | --- |
| Power BI Studio | Power BI Studio (`view=powerbi-studio`) |
| AI & Agents | AI & Agent Operations (`view=ai-studio`) |
| Capability catalog | All 72 enterprise capabilities (`view=capabilities`) |
| Security Center | Security & Governance (`view=security-studio`) |

### Hosted keyboard navigation · 1 December 2026

Browser keyboard check on the [hosted demo](https://datanexus-demo.onrender.com/sign-in) at [deployment commit `abaefba`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/abaefba1ed27df564646616e7764ed0a22d00fee). The portal drawer was checked at a 390 × 844 CSS pixel viewport.

| Check | Observed result |
| --- | --- |
| Sign-in Tab order | **Passed.** Focus moved through Launch live demo, Username, Password, Show password, and Sign in. |
| Password visibility with Enter | **Passed.** Enter activated both Show password and Hide password. |
| First Tab with the portal drawer closed | **Failed.** Focus moved to the off-screen Close navigation menu button. |
| Close the open drawer with Escape | **Failed.** Escape left the drawer open. The visible close button still worked with Enter. |

To reproduce the drawer checks, open a fresh portal page in a mobile viewport and press Tab once. Then activate **Open menu** and press Escape. The expected behavior is for Tab to skip hidden drawer controls and for Escape to close the drawer.

### Hosted mobile keyboard retest · 1 December 2026

**Passed** on [deployment commit `5cccb88`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/5cccb8883b5be71dabb43036db52670fb66941de). At 390 × 844, the first Tab focused **Open menu** while the drawer was hidden. Enter opened it and focused **Close navigation menu**. Escape closed it and returned focus to **Open menu**, whose expanded state returned to false. Selecting **Energy Grid** also closed the drawer and opened Historical Analytics. At 1280px wide, the desktop sidebar remained visible.

### Hosted mobile drawer focus wrap · 1 December 2026

At 390 × 844, the prior deployment allowed focus to leave the open drawer at both ends. On [deployment commit `ff065e0`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/ff065e0f7d64d1fa96f2e261c9127a45d73482c2), **Shift+Tab** from **Close navigation menu** moved focus to the last drawer link, **Dubai Property UI**. **Tab** from that link returned to the close button. **Escape** closed the drawer and returned focus to **Open menu**. All three checks passed in the hosted browser retest.

### Hosted browser history and filter restoration · 1 December 2026

**Passed** on [deployment commit `bd3eaa0`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/bd3eaa095e35aa8ea80723e7b37bba876a5b104e). Starting from Overview, the test opened Urban Mobility Historical Analytics, selected **US** in the Region filter, and opened **All Capabilities**. Back returned to Historical Analytics with **US** still selected, then to Overview. Forward restored Historical Analytics with **US**, then the capability catalog. Reloading the catalog URL also restored the catalog. Before the fix, Back left the portal after the same view transitions.

### Signed-out shared workspace links · 1 December 2026

**Passed** on [revision `9e6c466`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/9e6c466bf44c7f06964a788c0ce849d5804ca702). A fresh hosted HTTP request to Weather & Climate Historical Analytics with Region set to **US** redirected to sign-in and preserved the full workspace URL. In an isolated local browser running the same build, **Launch live demo** returned to that view and restored **US**. A separate local browser check confirmed that an external return value opened the workspace overview instead.

### Hosted Copy link control · 1 December 2026

**Passed** on [deployment commit `477c43f`](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/commit/477c43f1a31f478a5cc32b3e86a5fd49dad296cf). On Weather & Climate Historical Analytics with Region set to **US**, selecting **Copy link** displayed the success message. The clipboard text exactly matched the current URL, including the domain, view, and region. At 390 × 844, the control fit inside the mobile header with no horizontal page overflow.

### Historical testing screenshots · 27 November 2026

| Screenshot | Evidence shown |
| --- | --- |
| [Pipeline assurance](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/360021d7ce2ddcfd4b49faad75b2bf09e066858c/docs/assets/powerbi/03-pipeline-assurance.png) | Nine local integrity checks and the separate production control register. |
| [Taxi quality and reconciliation](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/360021d7ce2ddcfd4b49faad75b2bf09e066858c/docs/assets/powerbi/06-taxi-quality.png) | Accepted and quarantined rows and the source-month reporting scope. |

## Planned tests

These checks have no verified outcome in this inventory.

| Test and type | Expected verification |
| --- | --- |
| Power BI Service refresh · integration and recovery | In an approved workspace, verify on-demand and scheduled refresh, reconcile values and timestamps to the source files, and rehearse gateway outage and recovery. |
| Continuous feeds · integration and resilience | Verify provider freshness, restart recovery, deduplication and stale-data reporting in a bounded deployment test. |
| Security and AI quality · evaluation and end-to-end | Record tenant isolation, unauthorized-action rejection, audit evidence, grounding, citations, Arabic handling and safe abstention under the [test strategy](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/e0c51d2848c5b15f78ef0e312b1e18a0025f6dde/docs/11-testing-evaluation/test-strategy.md). |
