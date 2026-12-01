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

