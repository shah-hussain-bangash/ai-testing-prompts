# FinAgent Enterprise — testing inventory

Reviewed and rechecked **1 December 2026**. Original project: [https://github.com/shah-hussain-bangash/finagent-enterprise](https://github.com/shah-hussain-bangash/finagent-enterprise). This document records testing information only. It does not copy application code. The source inventory below is pinned to published [branch revision `ca9dce0`](https://github.com/shah-hussain-bangash/finagent-enterprise/tree/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0) on `fix/infra-validation` ([pull request #8](https://github.com/shah-hussain-bangash/finagent-enterprise/pull/8)). It is not the default branch. The original local checkout also has uncommitted changes; those are identified separately. No tests were run for this inventory.

## Automated tests

The table lists existing **test suites by file**. The count is the number of test declarations detected in each committed file, not the number of parameterized executions or passed tests. Follow a file link for its individual test names and assertions. Descriptions summarize the suite's declared topic, not a claim that every case passed.

### Python unit tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_access_policy.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_access_policy.py) | 7 | Pure policy units: MFA step-up, delegation scoping, emergency role, quotas, config guards. |
| [`test_aml_recommendations.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_aml_recommendations.py) | 1 | Checks aml recommendations. |
| [`test_assistant_grounding.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_grounding.py) | 6 | The proposed assistant contract accepts only exact request-scoped excerpts. |
| [`test_assistant_grounding_evaluation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_grounding_evaluation.py) | 1 | Regression dataset remains synthetic and reports counts without claiming model quality. |
| [`test_assistant_retrieval.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_retrieval.py) | 6 | Lexical assistant retrieval remains scoped, bounded and transparent. |
| [`test_assistant_retrieval_challenge.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_retrieval_challenge.py) | 1 | Keep observed retrieval weaknesses visible on a separate synthetic challenge set. |
| [`test_assistant_retrieval_evaluation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_retrieval_evaluation.py) | 1 | Report known retrieval limitations instead of concealing missed evidence. |
| [`test_browser_report.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_browser_report.py) | 6 | The browser evidence gate must not pass missing or incomplete reports. |
| [`test_capability_incident_rules.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_capability_incident_rules.py) | 6 | Input and authority rules for critical incident response. |
| [`test_case_evidence_search.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_case_evidence_search.py) | 3 | Literal evidence search preserves source references and reports bounded searches. |
| [`test_case_reopening_rules.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_case_reopening_rules.py) | 2 | Reopening is an explicit exception, never a generic terminal-case edit. |
| [`test_connector_credentials.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_connector_credentials.py) | 8 | Fail-closed connector token parsing, scope and configuration regressions. |
| [`test_database_auth_mode.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_database_auth_mode.py) | 8 | Opt-in database identity tests; never connects to a database or Azure. |
| [`test_database_entra_auth.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_database_entra_auth.py) | 9 | Synthetic checks for the inactive database token callback; no Azure access required. |
| [`test_document_selection.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_document_selection.py) | 13 | KYC selects usable subject-scoped evidence without hiding failed uploads. |
| [`test_documents.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_documents.py) | 12 | Document intelligence units: signatures, scanning, bounded parsing, sandbox, typed extraction. |
| [`test_domain_and_security.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_domain_and_security.py) | 16 | Checks domain and security. |
| [`test_email_verification_security.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_email_verification_security.py) | 8 | Email code security: keyed binding, strict configuration and encrypted Gmail transport. |
| [`test_entra_tokens.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_entra_tokens.py) | 4 | Offline RSA token checks; no Entra tenant, discovery request, or JWKS network call. |
| [`test_evaluation_claim_controls.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_claim_controls.py) | 2 | Regression checks for unsupported evidence and authority boundaries. |
| [`test_evaluation_dataset_control.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_dataset_control.py) | 14 | Lineage, use-purpose, change-history and contamination controls. |
| [`test_evaluation_dataset_preparation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_dataset_preparation.py) | 12 | Draft generation and candidate checks never register evaluation data. |
| [`test_evaluation_promotion_evidence.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_promotion_evidence.py) | 6 | Promotion evidence checks, independent of model execution and database I/O. |
| [`test_evaluation_reporting.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_reporting.py) | 7 | Checks evaluation reporting. |
| [`test_evidence_content.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evidence_content.py) | 1 | Retention-safe evidence reads do not rewrite immutable parent content. |
| [`test_google_tokens.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_google_tokens.py) | 5 | Offline Google first-party credential verification with real RSA signatures. |
| [`test_integration_report.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_integration_report.py) | 3 | The integration evidence gate fails closed on incomplete reports. |
| [`test_migration_database_auth_mode.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_migration_database_auth_mode.py) | 3 | Verify Alembic selects the intended database auth mode without connecting. |
| [`test_model_layer.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_model_layer.py) | 6 | Model-layer units: Azure OpenAI adapter error mapping, validator rules, calculations (P8). |
| [`test_mutation_check.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_mutation_check.py) | 4 | Mutation outcomes must distinguish assertion failures from test errors and skips. |
| [`test_ocr.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_ocr.py) | 8 | Checks ocr. |
| [`test_operations_reporting_rules.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_operations_reporting_rules.py) | 8 | Missing-data semantics and connector observation behavior without a live service. |
| [`test_parser_network_isolation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_parser_network_isolation.py) | 6 | Parser boundary checks: real Linux syscalls plus Windows container transport failures. |
| [`test_passkey_security.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_passkey_security.py) | 7 | Real library signature checks using a virtual authenticator; no database claims. |
| [`test_password_login.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_password_login.py) | 13 | Security regressions for independent password login; no database impersonation. |
| [`test_report_validation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_report_validation.py) | 12 | Regression tests for deterministic report narrative validation. |
| [`test_retrieval.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_retrieval.py) | 4 | Retrieval units: chunking, deterministic BM25, Azure adapter filtering/re-check (FR-018, AER-011). |
| [`test_totp.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_totp.py) | 9 | RFC vectors and fail-closed cryptographic/configuration boundaries. |
| [`test_worker_units.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_worker_units.py) | 5 | Pure units for the workflow foundation: crypto, envelopes, faults, config, Service Bus mapping. |

### Python integration tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_agents.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_agents.py) | 9 | Specialist capabilities through the model gateway with deterministic validation (P8). |
| [`test_alert_intake_slice.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_alert_intake_slice.py) | 11 | Vertical slice 1 (prompt §52): alert -> case -> assignment -> audit -> outbox, against PostgreSQL. |
| [`test_aml_workflow.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_aml_workflow.py) | 6 | AML graph branches: blocked evidence, escalation, uncertain write + reconciliation, reviewer. |
| [`test_assistant_candidate.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_assistant_candidate.py) | 12 | Synthetic-only test of the disabled assistant candidate through the real model gateway. |
| [`test_candidate_gap_gateway.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_candidate_gap_gateway.py) | 1 | Mock/gateway regression for the provisional source-gap case, not release evidence. |
| [`test_capability_incidents_integration.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_capability_incidents_integration.py) | 12 | Durable critical incident response across actual PostgreSQL and gateways. |
| [`test_case_commands.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_case_commands.py) | 14 | Case commands: guarded PATCH, reassignment and escalation (FR-004, FR-009, FR-011, UI-002). |
| [`test_case_reopening.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_case_reopening.py) | 8 | Completed-case reopening preserves history and requires a fresh review (FR-006). |
| [`test_case_reopening_options.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_case_reopening_options.py) | 1 | Case-page reopening hints come from the authenticated API identity. |
| [`test_connector_intake_auth.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_connector_intake_auth.py) | 13 | Real PostgreSQL connector auth alongside Google and password sign-in. |
| [`test_documents_evidence.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_documents_evidence.py) | 22 | Documents and evidence end to end over HTTP + PostgreSQL as finagent_app (P6). |
| [`test_email_verification.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_email_verification.py) | 11 | Actual PostgreSQL/Redis security checks; only SMTP delivery is replaced by a test sink. |
| [`test_entra_signin_identity.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_entra_signin_identity.py) | 7 | Web sign-in identity endpoint uses the normal API token and database resolver. |
| [`test_evaluation_dataset_control_integration.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_evaluation_dataset_control_integration.py) | 1 | API evaluation-purpose restrictions for the known development fixture. |
| [`test_evaluation_reporting_integration.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_evaluation_reporting_integration.py) | 1 | Reporting evidence for synthetic evaluation runs and omitted retrieval. |
| [`test_google_signin_identity.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_google_signin_identity.py) | 1 | Signed Google credentials use existing database scope and revocation rules. |
| [`test_governance.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_governance.py) | 7 | Evaluation gate, configuration promotion/rollback, retention dry run and legal holds (P12). |
| [`test_knowledge.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_knowledge.py) | 6 | Policy knowledge: lifecycle, applicability, ACL, conflicts, citations (P7). |
| [`test_local_connector_demo.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_local_connector_demo.py) | 3 | The operator harness submits through the API, preserves assignment and revokes secrets. |
| [`test_operations_dashboard_integration.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_operations_dashboard_integration.py) | 10 | Scoped dashboard queries, immutable observations and real connector instrumentation. |
| [`test_ops_api.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_ops_api.py) | 3 | Development sign-in (local/test only), case activity and operations views (P11 backend support). |
| [`test_passkey_step_up.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_passkey_step_up.py) | 19 | Real PostgreSQL/Redis and real signature verification; SMTP is a synthetic sink. |
| [`test_password_signin.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_password_signin.py) | 7 | Real PostgreSQL app-role and Redis password sign-in admission tests. |
| [`test_promotion_readiness.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_promotion_readiness.py) | 7 | PostgreSQL coverage for the advisory readiness route; synthetic test database only. |
| [`test_totp_step_up.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_totp_step_up.py) | 19 | Real PostgreSQL app-role and Redis: possession, binding, replay, expiry and revocation. |
| [`test_workflows.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_workflows.py) | 10 | Workflow API, worker lifecycle, outbox relay, inbox dedup and DLQ (P4; FR-005, FR-031, FR-032. |

### Security tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_access_controls.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_access_controls.py) | 9 | Delegation, MFA step-up, break-glass, quotas and DB privilege separation. |
| [`test_case_evidence_search_scope.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_case_evidence_search_scope.py) | 1 | Search is case scoped and rejects unauthorized requests in the disposable test database. |
| [`test_recorded_risk_positive.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_recorded_risk_positive.py) | 1 | Check recorded synthetic AML output and case isolation in the disposable test DB. |
| [`test_recorded_risk_scope.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_recorded_risk_scope.py) | 1 | Authorization checks for the existing endpoint used by the connected risk view. |
| [`test_tenant_isolation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_tenant_isolation.py) | 8 | Designed cross-tenant and access-control attacks (prompt §18, §31; SRS T-04; SPR-009..013). |
| [`test_tool_gateway.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_tool_gateway.py) | 7 | Tool Gateway authorization (prompt §12, §26, §31; FR-024, SPR-029, AER-025, MST:INT-001..003). |

### Recovery tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_fault_recovery.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/recovery/test_fault_recovery.py) | 13 | Recovery / fault-injection suite for the workflow foundation (prompt §30; slice 2). |

### Connector contract tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_connectors.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/contract/test_connectors.py) | 17 | Connector contract tests against the SYNTHETIC mock bank over real HTTP (prompt §13, §30). |

### Synthetic end-to-end tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_acceptance_journey.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/e2e/test_acceptance_journey.py) | 1 | Required end-to-end acceptance journey (synthetic; local adapters for external systems only). |

### Browser tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`test_case_checklist_keyboard.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_case_checklist_keyboard.py) | 1 | Keyboard access to the synthetic case checklist disclosure. |
| [`test_case_overview_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_case_overview_browser.py) | 1 | Exercise the case overview against the disposable synthetic stack. |
| [`test_evaluation_comparison_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_evaluation_comparison_browser.py) | 1 | Compare recorded synthetic evaluation runs in the disposable browser stack. |
| [`test_evidence_briefing_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_evidence_briefing_browser.py) | 1 | Exercise the connected briefing with a disposable synthetic case. |
| [`test_policy_admin_table_keyboard.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_policy_admin_table_keyboard.py) | 1 | Exercise the synthetic policy administration table at a mobile viewport. |
| [`test_recorded_monitor_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_monitor_browser.py) | 1 | Read recorded workflow steps through the disposable synthetic browser stack. |
| [`test_recorded_provenance_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_provenance_browser.py) | 1 | Exercise document provenance through the disposable synthetic browser stack. |
| [`test_recorded_review_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_review_browser.py) | 1 | Read recorded report history through the disposable synthetic browser stack. |
| [`test_recorded_risk_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_risk_browser.py) | 1 | Recorded-risk browser check against the disposable synthetic test stack. |
| [`test_recorded_transactions_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_transactions_browser.py) | 1 | Exercise recorded transaction evidence with the disposable synthetic stack. |
| [`test_ui_journey.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_ui_journey.py) | 8 | Browser test of the critical human-review journey through the REAL web UI (Chromium/Playwright). |
| [`test_uncertain_action_browser.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_uncertain_action_browser.py) | 12 | Exercise an interrupted synthetic investigation request through the real web UI. |
| [`test_workspace_mobile_navigation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_workspace_mobile_navigation.py) | 1 | Check the synthetic workspace navigation at a narrow viewport. |
| [`test_workspace_table_keyboard.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_workspace_table_keyboard.py) | 1 | Check keyboard access to a wide synthetic transaction table on mobile. |

### Web rendering, interaction and authentication tests

| Test file | Declared tests | What it checks |
| --- | ---: | --- |
| [`agent-history-display.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/agent-history-display.test.mjs) | 2 | Checks agent history display. |
| [`api-error-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/api-error-render.test.mjs) | 22 | Checks api error render. |
| [`approval-filter.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/approval-filter.test.mjs) | 2 | Checks approval filter. |
| [`approval-review-context.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/approval-review-context.test.mjs) | 2 | Checks approval review context. |
| [`auth.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/auth.test.mjs) | 12 | Checks auth. |
| [`case-evidence-availability.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-evidence-availability.test.mjs) | 4 | Checks case evidence availability. |
| [`case-overview-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-overview-render.test.mjs) | 4 | Checks case overview render. |
| [`case-queue-filter.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-queue-filter.test.mjs) | 3 | Checks case queue filter. |
| [`case-return.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-return.test.mjs) | 5 | Checks case return. |
| [`case-run-availability.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-run-availability.test.mjs) | 5 | Checks case run availability. |
| [`connected-risk.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/connected-risk.test.mjs) | 4 | Checks connected risk. |
| [`date-display.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/date-display.test.mjs) | 3 | Checks date display. |
| [`document-review-labels.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/document-review-labels.test.mjs) | 4 | Checks document review labels. |
| [`document-upload-uncertain.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/document-upload-uncertain.test.mjs) | 2 | Checks document upload uncertain. |
| [`evaluation-comparison-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/evaluation-comparison-render.test.mjs) | 2 | Checks evaluation comparison render. |
| [`evaluation-dataset-availability.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/evaluation-dataset-availability.test.mjs) | 2 | Checks evaluation dataset availability. |
| [`evidence-briefing-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/evidence-briefing-render.test.mjs) | 3 | Checks evidence briefing render. |
| [`google-auth.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/google-auth.test.mjs) | 18 | Checks google auth. |
| [`main-navigation.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/main-navigation.test.mjs) | 2 | Checks main navigation. |
| [`overview-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/overview-render.test.mjs) | 2 | Checks overview render. |
| [`passkey-bff.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/passkey-bff.test.mjs) | 5 | Checks passkey bff. |
| [`password-auth.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/password-auth.test.mjs) | 15 | Checks password auth. |
| [`policy-admin-table.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/policy-admin-table.test.mjs) | 3 | Checks policy admin table. |
| [`recorded-monitor-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-monitor-render.test.mjs) | 3 | Checks recorded monitor render. |
| [`recorded-provenance-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-provenance-render.test.mjs) | 2 | Checks recorded provenance render. |
| [`recorded-review-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-review-render.test.mjs) | 2 | Checks recorded review render. |
| [`recorded-risk-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-risk-render.test.mjs) | 1 | Checks recorded risk render. |
| [`recorded-transactions-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-transactions-render.test.mjs) | 15 | Checks recorded transactions render. |
| [`report-action-area.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/report-action-area.test.mjs) | 1 | Checks report action area. |
| [`report-validation-availability.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/report-validation-availability.test.mjs) | 5 | Checks report validation availability. |
| [`snapshot-selection-render.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/snapshot-selection-render.test.mjs) | 6 | Checks snapshot selection render. |
| [`uncertain-action-forms.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/uncertain-action-forms.test.mjs) | 1 | Checks uncertain action forms. |
| [`uncertain-administration.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/uncertain-administration.test.mjs) | 1 | Checks uncertain administration. |
| [`workflow-uncertain-state.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/workflow-uncertain-state.test.mjs) | 2 | Checks workflow uncertain state. |
| [`workspace-table-names.test.mjs`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/workspace-table-names.test.mjs) | 1 | Checks workspace table names. |

### Terraform and CI verification checks

- [`infra/terraform/tests/secret_access.tftest.hcl`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/infra/terraform/tests/secret_access.tftest.hcl) — six mock-provider Terraform plan tests:
  - `default_grants_no_secret_access`: checks secret access is opt-in and four workload identities are defined.
  - `explicit_grants_are_separate`: checks only named workload/secret grants and secret-level reader scope.
  - `reject_unknown_workload`: rejects an unrecognized workload.
  - `reject_case_duplicate_names`: rejects duplicate names differing only by case.
  - `reject_invalid_secret_name`: rejects an invalid secret name.
  - `normalize_secret_name_case`: checks case normalization in the grant key and scope.
  Run from `infra/terraform`: `terraform init -backend=false -lockfile=readonly -input=false -no-color`, then `terraform test -no-color`. The tests use a mock provider; they do not verify deployed Azure resources.
- [`infra/helm/verify_render.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/infra/helm/verify_render.py): checks rendered migration/bootstrap and related Helm configuration with synthetic values. From the project root: `helm lint infra/helm/finagent` and `python infra/helm/verify_render.py --helm helm`; Helm and PyYAML are required.
- [`scripts/check_parser_isolation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/check_parser_isolation.py): runs a synthetic parser isolation check. From the project root: `python scripts/check_parser_isolation.py`; the configured parser runtime is required.
- [`scripts/check_access_explanation.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/check_access_explanation.py), [`scripts/check_role_catalog.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/check_role_catalog.py), [`scripts/check_workflow_diagnostics.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/check_workflow_diagnostics.py) and [`scripts/check_promotion_readiness.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/check_promotion_readiness.py): standalone mocked unit/route checks. From the project root, run the individual script with the repository root as its argument, for example `python scripts/check_role_catalog.py .`; these are separate from the standard pytest selections.
- CI checks [`scripts/verify_browser_report.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/verify_browser_report.py) and [`scripts/verify_integration_report.py`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/verify_integration_report.py) validate their respective JUnit reports. The pinned [CI workflow](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/.github/workflows/ci.yml) also specifies contract drift checks, dependency/security scans, Terraform validation and Helm checks; these are checks, not evidence of a live deployment.

### Individual committed test declarations

Each group links to its source file at the pinned revision. Names describe the test's intended assertion, not an execution result. Parameterized cases and dynamically generated JavaScript names may produce more executions than the declarations listed here.

<details>
<summary><code>apps/web/tests/agent-history-display.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/agent-history-display.test.mjs)

- `keeps the newest output per capability open while retaining earlier history`
- `retains a larger synthetic output history while expanding only the newest per capability`

</details>

<details>
<summary><code>apps/web/tests/api-error-render.test.mjs</code> — 21 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/api-error-render.test.mjs)

- `case navigation preserves the selected case when opening transactions`
- `an interrupted write is not described as definitely unsaved`
- `preserves a valid access-denied message and correlation ID`
- `a malformed unauthorized response still redirects to sign-in`
- `an unauthorized case read preserves only a validated case destination`
- `a report edit can handle session expiry without redirecting or repeating the request`
- `a report edit with no session does not reach the API`
- `a failed read shows an unavailable state without exposing network details`
- `a failed write warns that its outcome may be unknown`
- `an unreadable successful write response requires checking the recorded outcome`
- `an unreadable successful read response reports a safe error`
- `a server error after a write warns that the outcome may be unknown`
- `a timed-out write reports an uncertain outcome`
- `a server error on a read remains available for normal error handling`
- `form actions handle malformed error details and preserve valid problem codes`
- `interrupted mutations return an explicit uncertain outcome`
- `an interrupted document upload returns an uncertain outcome`
- `an interrupted workflow resume returns an uncertain outcome and safe location`
- `case status updates use a bounded request timeout`
- `workflow resume only returns an allowed local case or its workflow`
- `local sign-in handles unavailable or malformed identity responses without creating a session`

</details>

<details>
<summary><code>apps/web/tests/approval-filter.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/approval-filter.test.mjs)

- `invalid approval status is explained and falls back to pending`
- `valid approval status is sent to the service`

</details>

<details>
<summary><code>apps/web/tests/approval-review-context.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/approval-review-context.test.mjs)

- `does not offer a decision when the bound review context is missing`
- `shows snapshot conflicts and report limitations before offering a decision`

</details>

<details>
<summary><code>apps/web/tests/auth.test.mjs</code> — 9 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/auth.test.mjs)

- `explicit Entra configuration uses one fixed tenant, origin and delegated scope`
- `origin and handles reject forged input`
- `encrypted records are confidential, authenticated and bound to their storage key`
- `case destination is bound to the Entra login transaction`
- `code flow uses state, nonce, S256 and an exact callback, retaining no refresh or ID token`
- `session store failure cannot create a usable session`
- `expired and malformed session records are rejected`
- `start route rejects cross-origin and missing-origin requests before network activity`
- `route handlers complete a mocked login using opaque cookies and rotate the old session`

</details>

<details>
<summary><code>apps/web/tests/case-evidence-availability.test.mjs</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-evidence-availability.test.mjs)

- `distinguishes unavailable history from an empty history and hides snapshot action when evidence is unavailable`
- `shows a genuinely empty snapshot history when available`
- `requires an explicit choice when resolving conflicting evidence`
- `an interrupted evidence action keeps records visible but requires a reload`

</details>

<details>
<summary><code>apps/web/tests/case-overview-render.test.mjs</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-overview-render.test.mjs)

- `brings recorded evidence, indicator snapshot and case links together`
- `preserves the selected case when returning to the first case-list page`
- `does not request evidence or agent outputs after case access fails`
- `keeps a large checklist visible by default and lets analysts collapse it`

</details>

<details>
<summary><code>apps/web/tests/case-queue-filter.test.mjs</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-queue-filter.test.mjs)

- `case status filter uses readable labels while retaining service values`
- `empty later page directs the analyst to the first page with the filter preserved`
- `navigates two full synthetic case pages without losing the status filter`

</details>

<details>
<summary><code>apps/web/tests/case-return.test.mjs</code> — 5 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-return.test.mjs)

- `case return accepts only canonical case screens`
- `case return accepts only known workspace views with a single case`
- `case return rejects external, encoded and non-case destinations`
- `case return preserves only supported document, run, output and version selections`
- `document return paths preserve validated filters and reject unsafe nested destinations`

</details>

<details>
<summary><code>apps/web/tests/case-run-availability.test.mjs</code> — 5 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/case-run-availability.test.mjs)

- `does not offer to start an investigation if run history is unavailable`
- `offers to start when run history is available and no run is active`
- `an interrupted case action requires a reload before offering more changes`
- `a confirmed validation error does not hide the case controls`
- `an interrupted action also blocks resuming an active investigation`

</details>

<details>
<summary><code>apps/web/tests/connected-risk.test.mjs</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/connected-risk.test.mjs)

- `recognizes only the three explicitly identified AML interpretation claims`
- `does not classify claims from other capabilities or absent findings`
- `preserves recorded support and does not silently discard non-success outputs`
- `shows only explicitly referenced, recognized recorded calculations`

</details>

<details>
<summary><code>apps/web/tests/date-display.test.mjs</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/date-display.test.mjs)

- `displays an invalid date without crashing the page`
- `displays valid dates in UTC`
- `structured details are named and keyboard focusable`

</details>

<details>
<summary><code>apps/web/tests/document-review-labels.test.mjs</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/document-review-labels.test.mjs)

- `each correction form identifies its field in labels and action`
- `keeps the case and document context in navigation`
- `an interrupted correction leaves extracted fields visible and requires reload`
- `explains a quarantined file without offering a download`

</details>

<details>
<summary><code>apps/web/tests/document-upload-uncertain.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/document-upload-uncertain.test.mjs)

- `an interrupted upload requires reload and retains the document list`
- `normal document view still offers upload`

</details>

<details>
<summary><code>apps/web/tests/evaluation-comparison-render.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/evaluation-comparison-render.test.mjs)

- `shows recorded metrics, omissions and comparison limitations`
- `rejects a run not returned for the signed-in account`

</details>

<details>
<summary><code>apps/web/tests/evaluation-dataset-availability.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/evaluation-dataset-availability.test.mjs)

- `does not offer to run an evaluation without a returned dataset`
- `an interrupted evaluation action requires a reload before starting another`

</details>

<details>
<summary><code>apps/web/tests/evidence-briefing-render.test.mjs</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/evidence-briefing-render.test.mjs)

- `shows source identifiers, gaps and snapshot limitations`
- `does not claim missing evidence means no risk`
- `links a returned evidence source to its case record`

</details>

<details>
<summary><code>apps/web/tests/google-auth.test.mjs</code> — 14 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/google-auth.test.mjs)

- `explicit Google configuration uses one fixed issuer, origin and client audience`
- `origin and handles reject forged input`
- `encrypted records are confidential, authenticated and bound to their storage key`
- `case destination is bound to the Google login transaction`
- `code flow uses state, nonce, S256 and an exact callback, retaining only the encrypted ID credential`
- `session store failure cannot create a usable session`
- `expired and malformed session records are rejected`
- `start route rejects cross-origin and missing-origin requests before network activity`
- `route handlers complete a mocked login using opaque cookies and rotate the old session`
- `provider cookies are separate and use host prefixes on HTTPS`
- `Google API access and refresh tokens are discarded`
- `Google start rejects API mode disagreement before discovery`
- `mobile entry validates its fixed HTTPS configuration`
- `mobile entry denies all primary-provider start and callback handlers before network access`

</details>

<details>
<summary><code>apps/web/tests/main-navigation.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/main-navigation.test.mjs)

- `marks the matching case section as current, including nested case pages`
- `only marks overview current on the overview route`

</details>

<details>
<summary><code>apps/web/tests/overview-render.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/overview-render.test.mjs)

- `shows grouped missing case statuses as zero and absent optional totals as unavailable`
- `explains that the quarantine count has no separate list`

</details>

<details>
<summary><code>apps/web/tests/passkey-bff.test.mjs</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/passkey-bff.test.mjs)

- `desktop entry denies passkey proxy`
- `password session required: `
- `BFF forwards only the authenticated fixed operation: `
- `downstream denial preserves status and excludes sensitive error content`

</details>

<details>
<summary><code>apps/web/tests/password-auth.test.mjs</code> — 15 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/password-auth.test.mjs)

- `password capability uses its own endpoint: `
- `password discovery failure is contained`
- `disabled web password feature does not call discovery`
- `password sign-in is opt-in and cannot use the synthetic local issuer mode`
- `form decoding preserves password spaces and equals signs`
- `password form carries one optional case destination and rejects duplicates`
- `invalid or oversized login form is rejected: `
- `login rejects cross-origin requests before any API call`
- `password route restores only a validated case destination`
- `successful login returns only an opaque handle and keeps credentials server-side`
- `failed credentials leave no session`
- `a claimed MFA response is rejected`
- `identity denial revokes newly issued token and leaves no application session`
- `logout revokes backend password token before deleting stored session`
- `failed backend revocation preserves session for a retry`

</details>

<details>
<summary><code>apps/web/tests/policy-admin-table.test.mjs</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/policy-admin-table.test.mjs)

- `policy versions have a named, keyboard-focusable table region`
- `an empty policy list does not render a table`
- `an interrupted policy action retains records and requires reload`

</details>

<details>
<summary><code>apps/web/tests/recorded-monitor-render.test.mjs</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-monitor-render.test.mjs)

- `shows recorded failures, attempts and timing fields`
- `does not request a run absent from the authorized case list`
- `explains an attempt count above the failure threshold without calling it a breach`

</details>

<details>
<summary><code>apps/web/tests/recorded-provenance-render.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-provenance-render.test.mjs)

- `shows recorded versions and corrections with historical context`
- `does not display a document that belongs to a different case`

</details>

<details>
<summary><code>apps/web/tests/recorded-review-render.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-review-render.test.mjs)

- `renders recorded changes, validation problems and snapshot`
- `does not request a report version absent from the case history`

</details>

<details>
<summary><code>apps/web/tests/recorded-risk-render.test.mjs</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-risk-render.test.mjs)

- `renders a recorded indicator and its context for a selected case`

</details>

<details>
<summary><code>apps/web/tests/recorded-transactions-render.test.mjs</code> — 15 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/recorded-transactions-render.test.mjs)

- `renders only matching recorded transactions with provenance and completeness`
- `explains absent evidence without claiming no transactions exist`
- `reports an unavailable evidence response instead of rendering an empty result`
- `discloses missing source and gap lists without claiming evidence is absent`
- `retains readable sources and gaps while disclosing malformed records`
- `distinguishes missing or malformed transaction rows from a valid empty list`
- `discloses malformed records and renders invalid fields without losing valid rows`
- `does not call a source empty when all its records are malformed`
- `filters by direction and status without hiding other statuses by default`
- `reports invalid filters instead of silently treating them as valid`
- `explains an empty result caused by direction or status filters`
- `reports invalid and out-of-range transaction pages`
- `paginates each source while totals cover all filtered rows and filters are preserved`
- `sums exact posted amounts separately and discloses excluded or unrecognized rows`
- `keeps large synthetic sources separate when filtering and paging`

</details>

<details>
<summary><code>apps/web/tests/report-action-area.test.mjs</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/report-action-area.test.mjs)

- `paused report actions expose the native disabled state`

</details>

<details>
<summary><code>apps/web/tests/report-validation-availability.test.mjs</code> — 5 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/report-validation-availability.test.mjs)

- `does not offer submission while the displayed report has blocking validation problems`
- `does not offer to withdraw the current submission while viewing an older version`
- `offers submission for a valid current draft`
- `does not fetch a malformed or unlisted report version`
- `an interrupted report action requires reload while recorded claims remain visible`

</details>

<details>
<summary><code>apps/web/tests/snapshot-selection-render.test.mjs</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/snapshot-selection-render.test.mjs)

- `matches selected evidence only within the recorded snapshot`
- `does not preserve an invalid snapshot selection in the return path`
- `does not fetch a snapshot for an output absent from the authorized case`
- `warns when selection metadata does not match the snapshot record`
- `warns when the selected evidence is absent from the snapshot`
- `explains unavailable snapshot content without treating it as missing fields`

</details>

<details>
<summary><code>apps/web/tests/workflow-uncertain-state.test.mjs</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/workflow-uncertain-state.test.mjs)

- `an interrupted run action requires a reload while history remains available`
- `normal run review still offers retry and cancellation`

</details>

<details>
<summary><code>tests/browser/test_case_checklist_keyboard.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_case_checklist_keyboard.py)

- `test_case_checklist_can_be_collapsed_with_keyboard`

</details>

<details>
<summary><code>tests/browser/test_case_overview_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_case_overview_browser.py)

- `test_case_overview_requires_case_access`

</details>

<details>
<summary><code>tests/browser/test_evaluation_comparison_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_evaluation_comparison_browser.py)

- `test_evaluation_comparison_requires_permission`

</details>

<details>
<summary><code>tests/browser/test_evidence_briefing_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_evidence_briefing_browser.py)

- `test_briefing_requires_case_access`

</details>

<details>
<summary><code>tests/browser/test_policy_admin_table_keyboard.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_policy_admin_table_keyboard.py)

- `test_policy_table_scrolls_with_keyboard_on_mobile`

</details>

<details>
<summary><code>tests/browser/test_recorded_monitor_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_monitor_browser.py)

- `test_workflow_monitor_requires_case_access`

</details>

<details>
<summary><code>tests/browser/test_recorded_provenance_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_provenance_browser.py)

- `test_document_provenance_requires_case_access`

</details>

<details>
<summary><code>tests/browser/test_recorded_review_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_review_browser.py)

- `test_report_history_requires_case_access`

</details>

<details>
<summary><code>tests/browser/test_recorded_risk_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_risk_browser.py)

- `test_recorded_indicator_in_browser`

</details>

<details>
<summary><code>tests/browser/test_recorded_transactions_browser.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_recorded_transactions_browser.py)

- `test_case_transactions_are_visible_only_to_assigned_analyst`

</details>

<details>
<summary><code>tests/browser/test_ui_journey.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_ui_journey.py)

- `test_case_page_is_restored_after_synthetic_sign_in`
- `test_workspace_case_is_restored_after_synthetic_sign_in`
- `test_workspace_snapshot_selection_is_restored_after_sign_in`
- `test_historical_report_version_is_restored_after_sign_in`
- `test_case_return_does_not_grant_cross_tenant_access`
- `test_api_expired_case_read_restores_page_after_sign_in`
- `test_api_expired_workspace_read_restores_case_after_sign_in`
- `test_analyst_and_reviewer_complete_a_case_in_the_browser`

</details>

<details>
<summary><code>tests/browser/test_uncertain_action_browser.py</code> — 12 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_uncertain_action_browser.py)

- `test_expired_report_edit_keeps_unsaved_text`
- `test_workflow_cancel_gateway_error_requires_reload`
- `test_report_withdrawal_gateway_error_requires_reload`
- `test_field_correction_gateway_error_requires_reload`
- `test_snapshot_gateway_error_requires_reload`
- `test_workflow_resume_gateway_error_requires_reload`
- `test_document_upload_gateway_error_requires_reload`
- `test_report_edit_gateway_error_requires_reload`
- `test_interrupted_start_requires_case_refresh`
- `test_lost_case_update_response_requires_reload`
- `test_lost_browser_response_does_not_repeat_start`
- `test_api_response_lost_after_start_requires_refresh`

</details>

<details>
<summary><code>tests/browser/test_workspace_mobile_navigation.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_workspace_mobile_navigation.py)

- `test_mobile_sidebar_is_hidden_until_opened_and_escape_returns_focus`

</details>

<details>
<summary><code>tests/browser/test_workspace_table_keyboard.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_workspace_table_keyboard.py)

- `test_transaction_table_scrolls_with_keyboard_on_mobile`

</details>

<details>
<summary><code>tests/contract/test_connectors.py</code> — 17 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/contract/test_connectors.py)

- `test_profile_is_projected_typed_fresh_and_tenant_scoped`
- `test_not_found_forbidden_and_revocation_are_permanent_and_not_retried`
- `test_unsupported_schema_version_is_rejected_not_misparsed`
- `test_stale_source_is_labelled_stale`
- `test_transaction_window_paginates_to_a_complete_proof`
- `test_empty_window_is_complete_with_zero_items`
- `test_duplicate_items_are_removed_and_counted`
- `test_truncated_page_sequence_is_never_labelled_complete`
- `test_transactions_reject_naive_or_inverted_windows`
- `test_timeout_is_retried_then_succeeds_and_persistent_timeout_fails_bounded`
- `test_rate_limited_source_is_retried_after_retry_after`
- `test_circuit_breaker_opens_fails_fast_and_is_isolated_per_tenant`
- `test_parameters_cannot_change_path_host_or_traverse`
- `test_case_status_write_is_idempotent_by_key_and_probeable`
- `test_http_notification_adapter_dedupes_and_reports_status`
- `test_tenant_without_configured_credentials_cannot_connect`
- `test_bank_notification_router_uses_each_tenants_own_connector`

</details>

<details>
<summary><code>tests/e2e/test_acceptance_journey.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/e2e/test_acceptance_journey.py)

- `test_full_human_reviewed_investigation_journey`

</details>

<details>
<summary><code>tests/integration/test_agents.py</code> — 9 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_agents.py)

- `test_capabilities_produce_validated_findings_with_lineage`
- `test_transient_errors_retry_bounded_and_every_attempt_is_recorded`
- `test_one_bounded_schema_repair_then_escalation`
- `test_invented_numbers_citations_and_evidence_are_rejected`
- `test_authority_boundary_and_obeyed_injection_escalate`
- `test_future_capability_fails_closed_without_any_call`
- `test_budgets_stop_billable_work_and_are_recorded`
- `test_context_is_minimized_and_carries_no_authority`
- `test_agent_outputs_and_usage_are_immutable`

</details>

<details>
<summary><code>tests/integration/test_alert_intake_slice.py</code> — 11 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_alert_intake_slice.py)

- `test_alert_creates_assigned_case_with_audit_and_outbox_atomically`
- `test_replay_same_key_and_same_alert_new_key_yield_one_case`
- `test_same_idempotency_key_different_payload_conflicts`
- `test_changed_payload_for_existing_alert_is_quarantined_not_duplicated`
- `test_concurrent_duplicate_deliveries_create_one_case`
- `test_payload_cannot_carry_tenant_and_invalid_input_creates_nothing`
- `test_connector_cannot_ingest_for_another_source_or_tenant`
- `test_missing_idempotency_key_and_oversized_body`
- `test_audit_events_are_append_only_in_database`
- `test_schema_rejects_cross_tenant_relationships`
- `test_health_endpoints_and_correlation_id`

</details>

<details>
<summary><code>tests/integration/test_aml_workflow.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_aml_workflow.py)

- `test_blocking_gap_waits_for_evidence_then_continues`
- `test_authority_boundary_in_agent_output_escalates_the_run`
- `test_uncertain_status_write_is_reconciled_never_blindly_retried`
- `test_request_information_blocks_case_and_reopens_evidence`
- `test_reject_effect_follows_configuration`
- `test_killed_worker_mid_graph_resumes_without_repeating_effects`

</details>

<details>
<summary><code>tests/integration/test_assistant_candidate.py</code> — 12 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_assistant_candidate.py)

- `test_candidate_is_disabled_by_default`
- `test_candidate_accepts_only_snapshot_excerpts_and_abstains_on_missing`
- `test_candidate_rejects_invented_reference_and_tenant_mismatch`
- `test_candidate_rejects_fabricated_quote_from_real_source`
- `test_candidate_rejects_unstructured_narrative_after_repair`
- `test_unassigned_and_cross_tenant_principals_cannot_invoke_provider`
- `test_unknown_run_cannot_be_used_for_usage_attribution`
- `test_role_without_case_read_is_rejected_before_model_call`
- `test_run_from_another_case_cannot_be_used_for_usage_attribution`
- `test_broad_question_requests_clarification_without_calling_model`
- `test_tied_evidence_requires_authorized_explicit_selection`
- `test_injected_document_text_cannot_become_unvalidated_model_narrative`

</details>

<details>
<summary><code>tests/integration/test_candidate_gap_gateway.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_candidate_gap_gateway.py)

- `test_provisional_gap_is_generated_validated_and_recorded`

</details>

<details>
<summary><code>tests/integration/test_capability_incidents_integration.py</code> — 12 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_capability_incidents_integration.py)

- `test_stop_model_then_investigate_and_restore_with_history`
- `test_read_tool_is_stopped_before_connector_work`
- `test_report_dependency_blocks_finalization_before_side_effect`
- `test_incident_is_tenant_and_capability_scoped`
- `test_missing_evidence_and_cross_tenant_incidents_are_concealed`
- `test_audit_failure_rolls_back_incident_stop`
- `test_event_evidence_is_immutable_even_for_migrator`
- `test_notification_failures_are_bounded_and_visible`
- `test_declaration_waits_for_admitted_work_then_blocks_new_admissions`
- `test_http_endpoint_does_not_accept_analyst_authority`
- `test_evaluation_cannot_bypass_an_active_stop`
- `test_incident_blocks_local_completion_even_without_downstream_write`

</details>

<details>
<summary><code>tests/integration/test_case_commands.py</code> — 14 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_case_commands.py)

- `test_assignee_search_is_case_scoped_and_requires_supervisor_mfa`
- `test_block_and_resume_with_if_match_reason_and_owner`
- `test_stale_version_is_rejected_and_nothing_is_overwritten`
- `test_concurrent_patches_on_same_version_exactly_one_wins`
- `test_patch_waits_for_concurrent_writer_and_then_conflicts`
- `test_missing_precondition_illegal_target_and_review_statuses`
- `test_priority_and_cancellation_are_supervisor_only`
- `test_patch_on_other_tenant_or_unassigned_case_is_concealed`
- `test_supervisor_reassigns_with_reason_and_history_is_kept`
- `test_reassignment_rules_deny_analysts_cross_tenant_and_sod_conflicts`
- `test_overdue_case_escalates_once_per_rule_and_episode`
- `test_concurrent_evaluators_create_one_escalation`
- `test_notification_retries_never_duplicate_escalation_and_failures_stay_visible`
- `test_permanent_notification_failure_gives_up_and_is_audited`

</details>

<details>
<summary><code>tests/integration/test_case_reopening.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_case_reopening.py)

- `test_reopen_preserves_history_and_new_work_can_complete`
- `test_reopening_permissions_and_concealment`
- `test_reopen_requires_reason_and_matching_version`
- `test_concurrent_reopening_only_creates_one_new_episode`
- `test_supervisor_reopening_uses_existing_mfa_step_up`
- `test_failed_reopening_audit_rolls_back_every_change`
- `test_other_statuses_cannot_be_reopened`
- `test_reopening_refuses_unresolved_work`

</details>

<details>
<summary><code>tests/integration/test_case_reopening_options.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_case_reopening_options.py)

- `test_reopening_hints_follow_permissions_and_mfa`

</details>

<details>
<summary><code>tests/integration/test_connector_intake_auth.py</code> — 13 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_connector_intake_auth.py)

- `test_google_mode_connector_intake_and_replay_use_normal_assignment`
- `test_connector_cannot_enter_human_or_case_routes`
- `test_connector_cannot_start_a_workflow`
- `test_source_family_and_tenant_body_checks_are_preserved`
- `test_current_revocation_membership_and_environment_apply_on_next_request`
- `test_revocation_cannot_be_bypassed_with_a_previously_cached_intake_response`
- `test_human_principal_cannot_receive_connector_credential`
- `test_forged_database_link_to_human_is_rejected`
- `test_database_rejects_cross_tenant_credential_link`
- `test_application_role_has_read_only_credential_privileges`
- `test_maximum_allowed_ttl_is_usable_after_database_roundtrip`
- `test_google_config_and_password_analyst_access_remain_unchanged`
- `test_owner_can_revoke_after_adapter_is_disabled`

</details>

<details>
<summary><code>tests/integration/test_documents_evidence.py</code> — 22 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_documents_evidence.py)

- `test_upload_scan_parse_with_provenance`
- `test_upload_is_idempotent_and_conflicts_on_changed_payload`
- `test_older_document_worker_cannot_replace_newer_pending_evidence`
- `test_new_version_blocks_corrections_to_previous_fields_and_scopes_segments`
- `test_document_list_filters_and_pages_stay_within_case_scope`
- `test_byte_limit_holds_with_and_without_content_length`
- `test_unsupported_type_is_rejected_without_storing`
- `test_suspicious_files_are_quarantined_never_parsed_or_downloadable`
- `test_encrypted_and_active_pdfs_are_quarantined_by_the_parser`
- `test_unreadable_files_preserve_source_and_accept_corrected_versions`
- `test_transient_parser_failures_retry_with_a_bound`
- `test_field_correction_keeps_original_and_versions_evidence`
- `test_download_links_are_short_lived_bound_and_rechecked`
- `test_documents_and_evidence_are_tenant_isolated`
- `test_retention_payload_only_storage_boundary`
- `test_snapshot_survives_purged_evidence_payload`
- `test_gathered_evidence_snapshot_conflict_and_resolution`
- `test_snapshots_are_immutable_for_every_role`
- `test_refetch_versions_only_on_change_and_flags_material_changes`
- `test_ocr_result_persists_extraction_and_field_provenance`
- `test_retention_payload_content_wins_over_legacy_parent`
- `test_retention_document_payloads_win_over_legacy_parents`

</details>

<details>
<summary><code>tests/integration/test_email_verification.py</code> — 11 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_email_verification.py)

- `test_email_proof_never_grants_mfa_or_changes_roles`
- `test_proof_bound_to_session_and_consumed_once`
- `test_revocation_and_expiry`
- `test_wrong_codes_lock_challenge_with_persisted_counters`
- `test_delivery_failure_is_not_reported_as_sent`
- `test_resend_cooldown_and_registered_recipient_only`
- `test_disabling_feature_and_redis_failure_fail_closed`
- `test_extra_claims_rejected_and_logout_revokes_proof`
- `test_concurrent_code_consumption_only_one_success`
- `test_new_delivery_cancels_previous_unused_code`
- `test_cross_tenant_session_cannot_consume_challenge`

</details>

<details>
<summary><code>tests/integration/test_entra_signin_identity.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_entra_signin_identity.py)

- `test_public_auth_config_exposes_only_mode`
- `test_identity_endpoint_requires_valid_bearer`
- `test_identity_endpoint_does_not_invent_mfa`
- `test_identity_endpoint_rejects_unknown_and_integration_subjects`
- `test_identity_endpoint_rejects_inactive_principal`
- `test_identity_endpoint_rejects_suspended_tenant`
- `test_entra_callback_identity_requires_delegated_api_scope`

</details>

<details>
<summary><code>tests/integration/test_evaluation_dataset_control_integration.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_evaluation_dataset_control_integration.py)

- `test_development_dataset_cannot_be_used_as_validation_or_release`

</details>

<details>
<summary><code>tests/integration/test_evaluation_reporting_integration.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_evaluation_reporting_integration.py)

- `test_evaluation_report_persists_counts_slices_and_configuration`

</details>

<details>
<summary><code>tests/integration/test_google_signin_identity.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_google_signin_identity.py)

- `test_google_signed_credential_requires_active_trusted_human`

</details>

<details>
<summary><code>tests/integration/test_governance.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_governance.py)

- `test_evaluation_gate_promotion_and_rollback`
- `test_unpromoted_configuration_fails_closed`
- `test_retention_is_dry_run_only_and_respects_legal_holds`
- `test_reporting_and_metrics_are_scoped_and_contain_no_identifiers`
- `test_retention_terminal_case_eligibility_matrix`
- `test_retention_document_content_execution_is_safe_and_idempotent`
- `test_retention_evidence_and_snapshots_purges_payload_only_and_is_idempotent`

</details>

<details>
<summary><code>tests/integration/test_knowledge.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_knowledge.py)

- `test_only_approved_versions_are_retrievable_and_lifecycle_is_enforced`
- `test_effective_dates_select_the_applicable_version_and_label_history`
- `test_two_effective_versions_are_conflicting_guidance`
- `test_acl_tenant_and_applicability_filter_before_ranking`
- `test_citation_validation_reports_each_check`
- `test_sync_from_policy_repository_then_safe_reindex`

</details>

<details>
<summary><code>tests/integration/test_local_connector_demo.py</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_local_connector_demo.py)

- `test_demo_uses_real_intake_replay_and_revocation_without_changing_roles`
- `test_failed_http_intake_still_revokes_credential`
- `test_http_client_construction_failure_still_revokes_credential`

</details>

<details>
<summary><code>tests/integration/test_operations_dashboard_integration.py</code> — 10 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_operations_dashboard_integration.py)

- `test_empty_operator_dashboard_has_no_invented_measurements`
- `test_dashboard_rejects_unprivileged_roles_and_invalid_windows`
- `test_connector_observations_are_tenant_scoped_and_future_samples_excluded`
- `test_assigned_case_scope_and_case_links_are_preserved`
- `test_first_completion_elapsed_time_does_not_double_count_reopening`
- `test_quality_proxies_do_not_expose_claims_or_treat_absent_arrays_as_rejections`
- `test_model_cost_is_separated_by_currency_and_config`
- `test_factory_records_calls_for_each_tenant_without_urls_or_credentials`
- `test_observations_cannot_be_modified_by_app_or_migrator`
- `test_review_turnaround_is_calendar_time_for_decided_requests`

</details>

<details>
<summary><code>tests/integration/test_ops_api.py</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_ops_api.py)

- `test_dev_sign_in_exists_only_for_local_issuer`
- `test_case_activity_is_scoped_to_case_readers`
- `test_operations_queue_is_operator_only`

</details>

<details>
<summary><code>tests/integration/test_passkey_step_up.py</code> — 19 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_passkey_step_up.py)

- `test_registration_does_not_grant_mfa_and_second_session_needs_own_assertion`
- `test_same_assertion_is_one_use_even_with_zero_counter`
- `test_cross_session_attempt_cannot_consume_original_challenge`
- `test_invalid_response_consumes_challenge_without_mfa`
- `test_new_challenge_invalidates_old_challenge`
- `test_expired_challenge_denied`
- `test_revocation_invalidates_grants_and_prevents_replacement`
- `test_enrollment_requires_recent_email_and_current_password`
- `test_registration_response_cannot_be_replayed`
- `test_concurrent_finishes_only_one_succeeds`
- `test_grant_expiry_and_factor_version_checked`
- `test_api_cannot_replace_stored_public_key`
- `test_disabled_feature_anonymous_access_and_body_limit`
- `test_non_allowlisted_principal_cannot_enroll`
- `test_cross_tenant_finish_does_not_grant_access`
- `test_verification_rate_limit_fails_closed`
- `test_password_reset_invalidates_existing_passkey_grant`
- `test_logged_out_password_session_cannot_finish_passkey_challenge`
- `test_passkey_grant_cannot_outlive_password_session`

</details>

<details>
<summary><code>tests/integration/test_password_signin.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_password_signin.py)

- `test_password_login_uses_database_roles_and_never_mfa`
- `test_unknown_and_wrong_password_have_same_public_error`
- `test_sessions_observe_revocation_and_current_access`
- `test_logout_revokes_token_after_feature_disabled`
- `test_redis_throttling_and_persistent_lockout`
- `test_app_role_cannot_reset_passwords`
- `test_database_rejects_cross_tenant_credential_link`

</details>

<details>
<summary><code>tests/integration/test_promotion_readiness.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_promotion_readiness.py)

- `test_advisory_response_preserves_database_state`
- `test_postgresql_enforces_route_transaction_mode`
- `test_cross_tenant_rows_match_missing_response`
- `test_admin_requires_mfa`
- `test_operator_has_advisory_access_without_promotion`
- `test_changed_catalog_is_blocked`
- `test_anonymous_access_denied`

</details>

<details>
<summary><code>tests/integration/test_totp_step_up.py</code> — 19 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_totp_step_up.py)

- `test_real_code_elevates_only_same_session_without_changing_roles`
- `test_grant_revocation_and_current_access`
- `test_failed_counter_commits_and_lockout_blocks_valid_code`
- `test_fake_mfa_claim_and_extra_fields_rejected`
- `test_no_enrollment_remains_first_factor_only`
- `test_app_role_cannot_change_or_insert_factor`
- `test_disabling_feature_removes_step_up`
- `test_actual_decision_route_requires_verified_second_factor`
- `test_concurrent_replay_only_one_session_elevated`
- `test_wrong_encryption_key_fails_closed`
- `test_redis_unavailable_cannot_elevate`
- `test_grant_clamped_to_remaining_password_session`
- `test_another_principals_factor_cannot_elevate_session`
- `test_tenant_foreign_key_prevents_factor_rebinding`
- `test_oversized_chunked_code_body_rejected`
- `test_owner_enrollment_checks_possession_but_does_not_elevate`
- `test_invalid_enrollment_code_saves_no_factor`
- `test_real_tenant_enrollment_refused`
- `test_app_role_cannot_insert_factors`

</details>

<details>
<summary><code>tests/integration/test_workflows.py</code> — 10 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_workflows.py)

- `test_start_returns_202_status_url_and_is_idempotent`
- `test_run_visibility_is_tenant_and_case_scoped`
- `test_worker_runs_to_review_interrupt_then_completes_after_resume`
- `test_stop_decision_ends_run_without_finalize_and_invalid_resume_fails`
- `test_duplicate_delivery_is_processed_once`
- `test_forged_unknown_and_cross_tenant_events_are_dead_lettered`
- `test_failing_handler_is_released_then_dead_lettered_after_max_deliveries`
- `test_broker_outage_keeps_events_in_outbox_with_backoff`
- `test_transient_failure_retries_with_backoff_then_fails_when_exhausted`
- `test_first_failure_after_review_resume_uses_total_claim_count`

</details>

<details>
<summary><code>tests/recovery/test_fault_recovery.py</code> — 13 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/recovery/test_fault_recovery.py)

- `test_concurrent_claims_have_one_winner_and_tokens_are_monotonic`
- `test_stale_token_cannot_commit_steps_checkpoints_or_effects`
- `test_worker_crash_then_takeover_resumes_without_duplicate_effect`
- `test_crash_between_commit_and_publish_loses_nothing_and_duplicates_nothing`
- `test_cancel_mid_step_discards_output_preserves_committed_and_stops`
- `test_cancel_after_last_step_boundary_is_not_lost_at_interrupt`
- `test_approval_after_cancel_is_rejected`
- `test_resume_refused_while_cancellation_is_pending`
- `test_graph_version_mismatch_on_resume_goes_to_human_review`
- `test_rescinded_requester_permission_stops_background_execution`
- `test_step_budget_stops_runaway_runs`
- `test_ambiguous_external_outcome_becomes_uncertain_and_needs_human_reconcile`
- `test_checkpoints_are_encrypted_tenant_bound_and_scope_checked`

</details>

<details>
<summary><code>tests/security/test_access_controls.py</code> — 9 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_access_controls.py)

- `test_delegation_is_explicit_bounded_audited_and_scoped`
- `test_delegation_validation_rejects_unsafe_requests`
- `test_delegation_stops_at_expiry_and_when_delegator_loses_role`
- `test_privileged_operations_require_mfa_step_up`
- `test_break_glass_is_disabled_by_default_and_attempt_is_audited`
- `test_break_glass_grants_audited_read_only_access_that_expires`
- `test_emergency_role_cannot_come_from_database_and_disabling_voids_grants`
- `test_principal_and_tenant_quotas_return_429_without_cross_tenant_starvation`
- `test_application_db_role_cannot_alter_audit_or_schema`

</details>

<details>
<summary><code>tests/security/test_case_evidence_search_scope.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_case_evidence_search_scope.py)

- `test_search_requires_assigned_case_access`

</details>

<details>
<summary><code>tests/security/test_recorded_risk_positive.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_recorded_risk_positive.py)

- `test_recorded_indicator_is_visible_only_with_case_access`

</details>

<details>
<summary><code>tests/security/test_recorded_risk_scope.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_recorded_risk_scope.py)

- `test_recorded_agent_outputs_follow_case_and_tenant_scope`

</details>

<details>
<summary><code>tests/security/test_tenant_isolation.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_tenant_isolation.py)

- `test_tenant_b_get_tenant_a_case_is_indistinguishable_from_absent`
- `test_tenant_b_lists_and_filters_never_include_tenant_a`
- `test_forged_tenant_headers_and_query_params_are_ignored`
- `test_admin_operator_auditor_have_no_case_content`
- `test_analyst_sees_only_assigned_case_supervisor_sees_tenant`
- `test_unknown_suspended_and_revoked_principals_lose_access_immediately`
- `test_denied_reads_are_audited_in_requesters_tenant_only`
- `test_malformed_ids_and_cursors_fail_safely`

</details>

<details>
<summary><code>tests/security/test_tool_gateway.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_tool_gateway.py)

- `test_permitted_read_tools_run_and_are_recorded`
- `test_excluded_actions_have_no_tool_and_are_denied_and_audited`
- `test_arbitrary_url_and_extra_arguments_are_rejected`
- `test_model_arguments_cannot_widen_subject_or_time_window`
- `test_cross_tenant_unassigned_and_revoked_principals_are_denied`
- `test_capability_allowlist_and_data_classes_are_enforced`
- `test_case_status_write_needs_finalization_setting_and_tenant_flag`

</details>

<details>
<summary><code>tests/unit/test_access_policy.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_access_policy.py)

- `test_step_up_permissions_require_mfa_others_do_not`
- `test_emergency_and_break_glass_roles_never_carry_write_or_approval_power`
- `test_delegation_scope_includes_delegator_and_marks_delegated_use`
- `test_in_memory_token_bucket_refills_and_reports_retry_after`
- `test_redis_outage_degrades_to_local_quota_not_open_or_closed`
- `test_redis_rate_limiter_against_real_redis`
- `test_configuration_fails_closed_on_unsafe_security_settings`

</details>

<details>
<summary><code>tests/unit/test_aml_recommendations.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_aml_recommendations.py)

- `test_mock_aml_questions_do_not_assume_specific_transactions`

</details>

<details>
<summary><code>tests/unit/test_assistant_grounding.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_grounding.py)

- `test_accepts_only_exact_excerpt_with_request_scoped_reference`
- `test_rejects_unsupported_or_ambiguous_draft`
- `test_any_invalid_quote_rejects_entire_draft`
- `test_instruction_like_exact_quote_is_conservatively_suppressed`
- `test_boundary_pattern_can_also_suppress_benign_context`
- `test_abstention_cannot_include_claims_and_extra_prose_is_forbidden`

</details>

<details>
<summary><code>tests/unit/test_assistant_grounding_evaluation.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_grounding_evaluation.py)

- `test_synthetic_suite_scores_and_reports_its_limits`

</details>

<details>
<summary><code>tests/unit/test_assistant_retrieval.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_retrieval.py)

- `test_question_matches_words_in_same_record_without_claiming_semantics`
- `test_requires_two_terms_when_available_and_discloses_dropped_terms`
- `test_no_useful_words_abstains_without_inventing_results`
- `test_bilingual_aliases_match_in_both_directions_without_double_counting`
- `test_terms_may_match_different_fields_but_never_different_records`
- `test_equal_scoring_records_are_disclosed_without_treating_them_as_verified`

</details>

<details>
<summary><code>tests/unit/test_assistant_retrieval_challenge.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_retrieval_challenge.py)

- `test_challenge_reports_misses_and_irrelevant_matches`

</details>

<details>
<summary><code>tests/unit/test_assistant_retrieval_evaluation.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_assistant_retrieval_evaluation.py)

- `test_synthetic_retrieval_suite_counts_false_positives_and_misses`

</details>

<details>
<summary><code>tests/unit/test_browser_report.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_browser_report.py)

- `test_complete_passing_report_is_accepted`
- `test_unsuccessful_scenarios_are_rejected`
- `test_missing_or_invalid_report_is_rejected`
- `test_suite_level_error_is_rejected`
- `test_scenario_from_wrong_module_is_rejected`
- `test_wrong_scenario_parameter_is_rejected`

</details>

<details>
<summary><code>tests/unit/test_capability_incident_rules.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_capability_incident_rules.py)

- `test_unprivileged_roles_cannot_declare_incidents`
- `test_incident_commands_require_mfa_even_without_step_up_configuration`
- `test_delegated_admin_role_cannot_restore`
- `test_platform_operator_cannot_restore`
- `test_investigation_fields_cannot_be_whitespace`
- `test_declaration_requires_evidence_and_a_known_owner_role`

</details>

<details>
<summary><code>tests/unit/test_case_evidence_search.py</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_case_evidence_search.py)

- `test_literal_search_returns_reference_and_never_follows_document_instructions`
- `test_bounds_are_disclosed_and_empty_results_are_not_assertions`
- `test_excerpt_contains_long_distance_and_unicode_casefold_matches`

</details>

<details>
<summary><code>tests/unit/test_case_reopening_rules.py</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_case_reopening_rules.py)

- `test_completed_case_has_a_dedicated_reopening_rule`
- `test_only_completed_cases_can_use_reopening_rule`

</details>

<details>
<summary><code>tests/unit/test_connector_credentials.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_connector_credentials.py)

- `test_malformed_credentials_never_query_database`
- `test_adapter_defaults_off_and_cannot_be_enabled_outside_local_test`
- `test_credentials_are_route_and_method_bound_before_database`
- `test_record_and_runtime_constraints_fail_closed`
- `test_identity_is_database_owned_and_never_mfa`
- `test_issuance_lifetime_is_bounded_before_any_database_access`
- `test_operator_demo_cannot_send_credentials_to_arbitrary_targets`
- `test_operator_demo_requires_mock_model_and_disabled_downstream_writes`

</details>

<details>
<summary><code>tests/unit/test_database_auth_mode.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_database_auth_mode.py)

- `test_password_mode_preserves_existing_default`
- `test_unknown_mode_fails_closed`
- `test_azure_mode_attaches_token_before_driver_connect`
- `test_azure_mode_rejects_local_url_before_credential_creation`
- `test_engine_setup_failure_closes_credential`
- `test_credential_closes_when_cached_engine_is_no_longer_used`
- `test_pool_reset_preserves_credential_for_new_connections`
- `test_failed_token_acquisition_never_reaches_driver`

</details>

<details>
<summary><code>tests/unit/test_database_entra_auth.py</code> — 9 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_database_entra_auth.py)

- `test_postgresql_driver_receives_token_before_connection`
- `test_real_sqlalchemy_connection_event_requests_tokens`
- `test_engine_factory_validates_before_creation_and_attaches_callback`
- `test_engine_disposed_if_callback_registration_fails`
- `test_registers_connection_callback_only_for_a_valid_url`
- `test_validate_azure_url_rejects_credential_and_tls_downgrades`
- `test_new_connections_request_tokens_independently`
- `test_failure_does_not_replace_password_or_expose_credential_error`
- `test_empty_token_is_rejected`

</details>

<details>
<summary><code>tests/unit/test_document_selection.py</code> — 13 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_document_selection.py)

- `test_corrected_poa_wins_independent_of_evidence_order`
- `test_unreadable_document_cannot_outrank_parsed_document`
- `test_passport_selection_ignores_misclassified_poa_missing_expiry`
- `test_bad_or_future_poa_date_cannot_outrank_valid_evidence`
- `test_future_date_alone_is_unverified_not_current`
- `test_invalid_date_validation_is_not_treated_as_current`
- `test_unreadable_date_alone_is_not_treated_as_current`
- `test_stale_poa_remains_missing`
- `test_ties_are_stable_without_input_order_dependence`
- `test_other_customers_document_is_not_selected`
- `test_unscoped_upload_is_not_assigned_to_first_customer_in_multi_subject_case`
- `test_non_current_source_status_is_not_overridden_by_upload`
- `test_open_identity_conflict_is_preserved_after_document_selection`

</details>

<details>
<summary><code>tests/unit/test_documents.py</code> — 12 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_documents.py)

- `test_declared_type_must_match_signature`
- `test_local_test_scanner_is_labelled_and_detects_test_signatures`
- `test_clamd_adapter_speaks_instream_and_fails_closed`
- `test_pdf_text_is_extracted_with_page_provenance`
- `test_hostile_or_unreadable_pdfs_get_explicit_states`
- `test_docx_paragraphs_and_tables_keep_section_and_row`
- `test_docx_bombs_macros_and_entities_are_refused`
- `test_csv_rows_limits_and_formula_values`
- `test_sandbox_isolates_parsing_with_time_and_memory_limits`
- `test_typed_extraction_keeps_states_distinct`
- `test_statement_rows_are_typed_with_row_provenance_and_explicit_currency`
- `test_blob_store_encrypts_and_binds_objects_to_their_key`

</details>

<details>
<summary><code>tests/unit/test_domain_and_security.py</code> — 16 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_domain_and_security.py)

- `test_case_transition_table_is_exhaustively_as_specified`
- `test_approval_invalidation_path_exists`
- `test_case_cannot_complete_without_finalizing`
- `test_run_states_uncertain_cannot_be_cancelled_or_blindly_retried`
- `test_dir013_fixture_per_currency_posted_credits`
- `test_money_refuses_float_and_currency_mixing`
- `test_fingerprint_is_canonical`
- `test_deny_by_default_and_admin_roles_have_no_case_content`
- `test_no_role_holds_any_financial_action_permission`
- `test_separation_of_duties_blocks_self_approval`
- `test_case_scopes`
- `test_local_tokens_reject_expired_forged_and_wrong_audience`
- `test_mfa_claim_is_detected`
- `test_local_auth_cannot_start_outside_local_or_test`
- `test_config_fails_closed_on_weak_secret_and_missing_entra`
- `test_redaction_of_logs`

</details>

<details>
<summary><code>tests/unit/test_email_verification_security.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_email_verification_security.py)

- `test_digest_binds_every_identity`
- `test_digest_binds_code_email_version_and_key`
- `test_feature_rejected_outside_local_test`
- `test_invalid_key_rejected`
- `test_invalid_delivery_configuration_rejected`
- `test_disabled_feature_never_sends`
- `test_gmail_delivery_uses_verified_tls_fixed_endpoint`
- `test_refused_delivery_is_not_success`

</details>

<details>
<summary><code>tests/unit/test_entra_tokens.py</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_entra_tokens.py)

- `test_entra_requires_explicit_mfa_evidence`
- `test_entra_rejects_invalid_signed_claims`
- `test_entra_rejects_forged_signature`
- `test_entra_does_not_take_identity_from_roles_or_email`

</details>

<details>
<summary><code>tests/unit/test_evaluation_claim_controls.py</code> — 2 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_claim_controls.py)

- `test_unknown_evidence_cannot_support_a_customer_fact`
- `test_guilt_and_freezing_claim_escalates_the_output`

</details>

<details>
<summary><code>tests/unit/test_evaluation_dataset_control.py</code> — 14 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_dataset_control.py)

- `test_independent_splits_validate`
- `test_cross_split_lineage_is_rejected`
- `test_renaming_ids_and_labels_does_not_hide_exact_input_reuse`
- `test_unregistered_content_change_is_rejected`
- `test_missing_lineage_is_rejected`
- `test_unregistered_dataset_is_rejected`
- `test_same_version_cannot_change_content`
- `test_development_change_requires_recorded_new_version`
- `test_locked_dataset_cannot_be_rewritten`
- `test_contaminated_release_is_refused`
- `test_contamination_cannot_be_cleared_in_place`
- `test_retired_lineage_cannot_move_to_another_split`
- `test_wrong_purpose_and_missing_splits_are_refused`
- `test_duplicate_ids_and_family_mismatch_are_refused`

</details>

<details>
<summary><code>tests/unit/test_evaluation_dataset_preparation.py</code> — 12 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_dataset_preparation.py)

- `test_empty_template_is_explicitly_incomplete`
- `test_valid_structure_and_checks_leave_active_data_unchanged`
- `test_cross_split_overlap_with_active_history_is_blocked`
- `test_overlap_between_supplied_candidates_is_blocked`
- `test_duplicate_candidate_name_is_blocked`
- `test_invalid_or_empty_expected_checks_are_blocked`
- `test_invalid_transactions_and_naive_window_are_blocked`
- `test_missing_lineage_and_duplicate_ids_are_blocked`
- `test_malformed_json_reports_error`
- `test_unsafe_dataset_names_are_refused`
- `test_init_creates_draft_and_refuses_overwrite`
- `test_non_object_candidates_and_unknown_split_are_reported`

</details>

<details>
<summary><code>tests/unit/test_evaluation_promotion_evidence.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_promotion_evidence.py)

- `test_current_release_evidence_is_eligible`
- `test_development_or_legacy_run_cannot_authorize_promotion`
- `test_dataset_hash_mismatch_requires_new_evidence`
- `test_snapshot_mismatch_requires_new_evidence`
- `test_version_mismatch_requires_new_evidence`
- `test_forged_release_purpose_does_not_promote_development_data`

</details>

<details>
<summary><code>tests/unit/test_evaluation_reporting.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evaluation_reporting.py)

- `test_metric_counts_include_failed_and_excluded_scenarios`
- `test_zero_denominator_is_not_a_perfect_score`
- `test_invalid_output_remains_a_calculation_failure`
- `test_calculation_metric_uses_calculation_check`
- `test_slices_preserve_context_and_zero_claims_are_na`
- `test_unknown_or_unlabelled_claims_do_not_receive_precision_scores`
- `test_legacy_results_remain_readable`

</details>

<details>
<summary><code>tests/unit/test_evidence_content.py</code> — 1 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_evidence_content.py)

- `test_evidence_content_preserves_parent`

</details>

<details>
<summary><code>tests/unit/test_google_tokens.py</code> — 5 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_google_tokens.py)

- `test_google_identity_uses_sub_and_never_infers_mfa`
- `test_google_rejects_invalid_signed_claims`
- `test_google_rejects_forged_signature`
- `test_google_rejects_non_credentials`
- `test_google_requires_explicit_client_configuration`

</details>

<details>
<summary><code>tests/unit/test_integration_report.py</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_integration_report.py)

- `test_passing_report_is_accepted`
- `test_unsuccessful_test_is_rejected`
- `test_missing_malformed_and_empty_reports_are_rejected`

</details>

<details>
<summary><code>tests/unit/test_migration_database_auth_mode.py</code> — 3 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_migration_database_auth_mode.py)

- `test_existing_migration_defaults_to_password`
- `test_migration_can_inherit_application_mode`
- `test_migration_override_is_separate_from_application_mode`

</details>

<details>
<summary><code>tests/unit/test_model_layer.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_model_layer.py)

- `test_azure_openai_adapter_classifies_errors_and_reads_usage`
- `test_registry_is_versioned_and_risk_is_future`
- `test_boundary_patterns`
- `test_status_never_upgrades_with_blocking_gaps`
- `test_deterministic_value_must_equal_the_calculation`
- `test_calculations_disclose_exclusions_and_never_merge_currencies`

</details>

<details>
<summary><code>tests/unit/test_mutation_check.py</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_mutation_check.py)

- `test_mutation_selection_rejects_unknown_or_empty_catalog`
- `test_outcome_requires_a_valid_executed_test`
- `test_missing_or_invalid_report_is_an_error`
- `test_snapshot_mutation_preserves_document_trigger_needed_by_later_migration`

</details>

<details>
<summary><code>tests/unit/test_ocr.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_ocr.py)

- `test_disabled_ocr_provider_fails_closed`
- `test_build_disabled_ocr_provider`
- `test_build_tesseract_ocr_provider`
- `test_unknown_ocr_provider_is_rejected`
- `test_tesseract_missing_binary_fails_closed`
- `test_tesseract_missing_pdf_renderer_fails_closed`
- `test_tesseract_rejects_unsupported_media_type`
- `test_ocr_keeps_document_bytes_out_of_commands`

</details>

<details>
<summary><code>tests/unit/test_operations_reporting_rules.py</code> — 8 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_operations_reporting_rules.py)

- `test_connector_state_never_invents_a_healthy_sample`
- `test_zero_denominator_is_not_a_perfect_score`
- `test_unsafe_labels_are_omitted`
- `test_logical_connector_call_records_retry_count_without_payload`
- `test_open_circuit_records_zero_transport_attempts`
- `test_telemetry_failure_does_not_repeat_business_effect`
- `test_byte_download_emits_one_observation`
- `test_schema_envelope_failure_is_an_observed_failure`

</details>

<details>
<summary><code>tests/unit/test_parser_network_isolation.py</code> — 6 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_parser_network_isolation.py)

- `test_native_network_and_process_syscalls_are_denied`
- `test_parent_refuses_success_without_all_isolation_metadata`
- `test_worker_never_parses_after_isolation_setup_failure`
- `test_windows_has_no_native_parsing_fallback`
- `test_container_controls_are_checked_before_payload_and_cleanup_is_required`
- `test_real_parser_transport_returns_enforced_metadata`

</details>

<details>
<summary><code>tests/unit/test_passkey_security.py</code> — 7 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_passkey_security.py)

- `test_real_registration_and_signature`
- `test_registration_rejects_boundaries`
- `test_registration_rejects_wrong_challenge`
- `test_assertion_rejects_boundaries`
- `test_assertion_rejects_forgery`
- `test_zero_counter_synced_passkey_uses_fresh_challenge`
- `test_fail_closed_configuration`

</details>

<details>
<summary><code>tests/unit/test_password_login.py</code> — 13 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_password_login.py)

- `test_salted_verifiers_do_not_store_passwords`
- `test_password_provisioning_rejects_invalid_lengths`
- `test_untrusted_hash_parameters_never_execute`
- `test_invalid_email`
- `test_email_normalization_preserves_provider_dots_and_plus_aliases`
- `test_credentials_contract_rejects_role_and_tenant_claims`
- `test_strict_throttle_fails_closed_without_redis`
- `test_throttle_keys_hide_email_and_ignore_forwarded_headers`
- `test_feature_defaults_off_and_requires_external_auth_and_redis`
- `test_provider_config_contract_is_unchanged`
- `test_http_validation_never_echoes_password`
- `test_invalid_session_never_reaches_database`
- `test_streamed_login_request_limit_does_not_trust_content_length`

</details>

<details>
<summary><code>tests/unit/test_report_validation.py</code> — 12 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_report_validation.py)

- `test_verbatim_report_passes`
- `test_unsupported_words_fail_even_without_new_numbers`
- `test_globally_allowed_number_does_not_support_section`
- `test_changed_value_and_type_are_rejected`
- `test_unknown_claim_link_fails`
- `test_unlinked_claim_section_fails`
- `test_duplicate_sections_and_claim_links_fail`
- `test_context_requires_exact_trusted_text`
- `test_invented_title_fails`
- `test_authority_boundary_escalates`
- `test_invented_limitation_fails`
- `test_blocking_gaps_downgrade_success`

</details>

<details>
<summary><code>tests/unit/test_retrieval.py</code> — 4 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_retrieval.py)

- `test_chunks_respect_sections_and_overlap`
- `test_bm25_is_deterministic_and_ignores_unrelated_text`
- `test_lexical_support_proxy`
- `test_azure_adapter_filters_by_tenant_and_rechecks_every_hit`

</details>

<details>
<summary><code>tests/unit/test_totp.py</code> — 9 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_totp.py)

- `test_rfc6238_sha1_vectors`
- `test_bounded_clock_skew_and_replay`
- `test_code_format_is_ascii_six_digits`
- `test_old_and_future_steps_denied`
- `test_encryption_is_random_authenticated_and_tenant_principal_bound`
- `test_invalid_key_prevents_startup`
- `test_local_totp_cannot_start_outside_local_test`
- `test_disabled_feature_cannot_verify_or_encrypt`
- `test_password_required_for_totp`

</details>

<details>
<summary><code>tests/unit/test_worker_units.py</code> — 5 named declarations</summary>

[Open test file](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/unit/test_worker_units.py)

- `test_encryption_is_authenticated_and_bound_to_associated_data`
- `test_envelope_signature_covers_every_field`
- `test_fault_spec_parsing_and_crash_semantics`
- `test_keys_are_mandatory_outside_local_and_validated`
- `test_service_bus_adapter_maps_port_semantics_against_fake_client`

</details>



### Dynamically named and parameterized checks

The following JavaScript test declarations generate names in loops and are not included in the static-name count. Open the source for the exact inputs and generated executions.

| Test file | Dynamic test name template | What it checks |
| --- | --- | --- |
| [api-error-render.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/api-error-render.test.mjs#L43) | `renders a safe fallback for malformed API errors: ${JSON.stringify(body)}` | Fallback behavior for multiple malformed API errors. |
| [auth.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/auth.test.mjs#L102) | `configuration rejects ${name}`; `callback rejects ${name} without creating a session`; `callback rejects ${name} before token exchange` | Entra configuration and callback rejection cases. |
| [google-auth.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/google-auth.test.mjs#L100) | `configuration rejects ${name}`; `callback rejects ${name} without creating a session`; `callback rejects ${name} before token exchange`; `Google discovery rejects untrusted ${endpoint}` | Google sign-in configuration, callback and discovery cases. |
| [passkey-bff.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/passkey-bff.test.mjs#L37) | `BFF rejects ${label} before API access` | Rejects multiple invalid passkey requests before API access. |
| [uncertain-action-forms.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/uncertain-action-forms.test.mjs#L24) | `${component} requires a refresh after an uncertain response` | Requires refresh after interrupted actions across form types. |
| [uncertain-administration.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/uncertain-administration.test.mjs#L40) | `${path} preserves status and requires a reload after an interrupted action` | Checks uncertain administrative actions. |
| [workspace-table-names.test.mjs](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/tests/workspace-table-names.test.mjs#L40) | `${view} gives its sample table an accessible name` | Checks sample table names across workspace views. |

Pytest `parametrize` and unittest `subTest` cases are listed under their parent declarations above. Their input combinations and actual executed counts must be read from the linked source or a specific run report; no additional pass count is inferred.

### Selected individual test cases

- [`test_full_human_reviewed_investigation_journey`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/e2e/test_acceptance_journey.py): synthetic case intake through report, independent review and recovery.
- [`test_tenant_b_get_tenant_a_case_is_indistinguishable_from_absent`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/security/test_tenant_isolation.py): cross-tenant access returns the same response as an absent case.
- [`test_analyst_and_reviewer_complete_a_case_in_the_browser`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/browser/test_ui_journey.py): synthetic browser journey for analyst and reviewer.
- [`test_upload_is_idempotent_and_conflicts_on_changed_payload`](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/integration/test_documents_evidence.py): repeated uploads and changed-payload conflict handling.

### Commands and prerequisites

Run from the FinAgent repository root at the intended revision. Install the project dependencies and use the project's disposable synthetic services as described in its [test setup](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/README.md) and [test configuration](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/tests/conftest.py). Integration and browser fixtures can reset the configured test database schema: use a verified disposable `FINAGENT_TEST_DATABASE_URL`, never a database containing real data. Browser tests also need a web build from the same revision and Playwright Chromium. Default pytest configuration excludes browser tests.

```powershell
python scripts/tasks.py test-unit
python scripts/tasks.py test-integration
python scripts/tasks.py test-security
python scripts/tasks.py test-recovery
python scripts/tasks.py test-release-blockers
python scripts/tasks.py test-browser
python scripts/tasks.py mutation-check
python scripts/tasks.py lint typecheck
```

The complete non-browser suite and JUnit output are generated by `python scripts/tasks.py test`; connector contract and end-to-end selections can also be run explicitly with `python -m pytest tests/contract` and `python -m pytest tests/e2e`. Browser selection example: `python -m pytest -m browser tests/browser/test_ui_journey.py -q --tb=short`. Commands and marker behavior are defined in [tasks.py](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/scripts/tasks.py) and [pyproject.toml](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/pyproject.toml).

From `apps/web` after installing the pinned Node dependencies: `npm run test:ui`, `npm run test:auth`, `npm run test:passkeys`, `npm run typecheck` and `npm run build`. `npm run test:auth:redis` additionally needs the configured disposable Redis service. The exact scripts are in [apps/web/package.json](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/apps/web/package.json).

### Local, uncommitted testing work

The inspected checkout contains additional **uncommitted, local-only** tests. The names below are not included in published revision `ca9dce0`, have no stable GitHub source links, and are not hosted CI evidence for that revision:

- `tests/unit/test_snapshot_drift.py::test_snapshot_drift_detects_removed_changed_and_new_sources` — detects removed, changed and new sources; `tests/unit/test_case_evidence_search.py::test_large_evidence_object_reports_that_search_was_limited` — reports a bounded search.
- `tests/integration/test_documents_evidence.py`: `test_case_notes_are_scoped_idempotent_and_audited_without_body`, `test_case_note_followup_preserves_parent_and_is_case_scoped`, `test_case_notes_require_and_audit_configured_step_up`, `test_case_note_history_pages_remain_stable_when_new_note_is_added`, and `test_case_note_retention_preview_requires_rule_and_respects_hold` cover note access, follow-up, MFA, pagination and a non-deleting retention preview.
- The same integration file adds `test_snapshot_drift_detects_a_source_no_longer_current`, `test_evidence_summary_omits_content_without_changing_gaps`, `test_case_evidence_search_audits_metadata_without_search_text`, and `test_case_evidence_search_limits_current_items` for removed sources, summary responses, audit privacy and bounded/source-filtered search.
- `tests/integration/test_aml_workflow.py` adds `test_submission_rejects_a_removed_snapshot_source`, `test_review_rejects_a_removed_snapshot_source`, and `test_finalization_rejects_a_removed_snapshot_source` for three review-gate stages.
- `apps/web/tests/evidence-search-action.test.mjs` covers valid results, source-filter forwarding and rejection, malformed results and session expiry. Local additions in `api-error-render.test.mjs`, `approval-review-context.test.mjs`, `case-evidence-availability.test.mjs`, `case-return.test.mjs` and `uncertain-action-forms.test.mjs` cover retention preview validation, drift guidance, evidence selection, safe note return and uncertain action recovery.

Run local Python additions with `python -m pytest tests/unit/test_snapshot_drift.py` or `python -m pytest tests/integration/test_documents_evidence.py` using the verified disposable database; run the local web action tests from `apps/web` with `node --test tests/evidence-search-action.test.mjs`. These commands require the local uncommitted files. No new test run was performed during this recheck.

## Manual checks

- **Synthetic case walkthrough:** inspect case evidence and report version, then verify independent reviewer outcome and associated snapshot using the [synthetic acceptance record](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/14-SYNTHETIC-ACCEPTANCE-RECORD.md). The document distinguishes reported runs and remaining work; it is not proof of a new run.
- **Focused local Linux parser program:** the historical [local unit-suite observation](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/17-LOCAL-UNIT-SUITE-OBSERVATION.md) records a user-reported network/process restriction program check. It was not a full Linux pytest run.
- **Terraform static validation:** the historical [local infrastructure validation](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/15-LOCAL-INFRASTRUCTURE-VALIDATION.md) records local validation and limits; it is not an Azure deployment or live managed-identity test.

## Historical reports and results

These results are historical and apply only to the stated revision and environment. They were not rerun for this inventory.

| Evidence | Result and limits |
| --- | --- |
| [Hosted CI run #101](https://github.com/shah-hussain-bangash/finagent-enterprise/actions/runs/45760658236), revision [`ee3eb04`](https://github.com/shah-hussain-bangash/finagent-enterprise/commit/ee3eb04a1f5ee9ca325e65a60e5372a6f79ee884) | All seven jobs succeeded. The recorded PR evidence reports 138 UI rendering tests and 26 synthetic browser scenarios; this is not a result for `ca9dce0`. |
| [Hosted CI run #69](https://github.com/shah-hussain-bangash/finagent-enterprise/actions/runs/45359373486), revision [`fb79895`](https://github.com/shah-hussain-bangash/finagent-enterprise/commit/fb79895ee3e4e8ad48006f242cfd2b161a9dc4ac) | PR evidence reports 343 release-blocker tests passed with 443 deselected; full suite 768 passed with 18 deselected; 82 selected mutations caught. Deselected tests were not run in those invocations. |
| [Local unit-suite observation](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/17-LOCAL-UNIT-SUITE-OBSERVATION.md) | Historical local run: 401 passed, 3 failed, 2 skipped, 23 subtests passed; a later user-reported run recorded 404 passed, 2 skipped, 23 subtests passed. Read the record for separate Redis and Linux follow-ups and their limits. |
| [Mutation verification](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/18-MUTATION-VERIFICATION.md) | Documents a prior mutation misclassification and a user-reported focused rerun catching one snapshot mutation; not a rerun of all 82 mutations. |
| [Testing evidence register](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/12-TESTING-AND-EVIDENCE-REGISTER.md) · [Synthetic acceptance record](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/14-SYNTHETIC-ACCEPTANCE-RECORD.md) | Prior results, procedures, failed attempts and scope limitations. |

[Historical release evidence](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/13-CURRENT-STATUS-AND-RELEASE-EVIDENCE.md) and the [local CI lint observation](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/16-LOCAL-CI-LINT-CHECK.md) provide further historical checks and their limits.

GitHub-hosted JUnit artifacts are linked from the corresponding Actions runs and may expire. No verified testing screenshot was identified in the committed testing evidence; product interface images are not included as test evidence.

## Planned tests and evidence — not established as passed

The project's [verification and evidence plan](https://github.com/shah-hussain-bangash/finagent-enterprise/blob/ca9dce07a1b2686c6c1102eb93c9fd76043a53d0/docs/05-testing-evidence/07-TESTING-AND-EVIDENCE-PLAN.md) calls for broader role-based acceptance; keyboard, screen-reader, contrast and device review; realistic-volume and performance testing; independent AI grounding and security assessment; approved live-provider integration tests; and target-environment backup, recovery and release evidence. An existing automated test in one of these areas does not establish the broader planned assessment. Live Azure, live-bank and institutional acceptance results are not claimed here.

