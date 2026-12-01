# SupplyPilot AI — testing inventory and historical evidence

Reviewed **1 December 2026 (Asia/Dubai)**. [Original project repository](https://github.com/shah-hussain-bangash/SupplyPilot-AI).

This document records tests, replay commands and existing evidence only. **No application tests, browser walkthroughs or database recovery exercises were rerun for this documentation update.** Documentation validation is not a new application test pass. The original project was not modified.

## Source revisions and result boundaries

- The primary inventory is pinned to [22060f2](https://github.com/shah-hussain-bangash/SupplyPilot-AI/tree/22060f2c9f2315c4b28f91bf1479e9423ae0be7a), the tested head of [PR #30](https://github.com/shah-hussain-bangash/SupplyPilot-AI/pull/30). Its historical CI result does **not** establish that the changes were merged or installed.
- The separately inspected default-branch snapshot was [3ffcfa2](https://github.com/shah-hussain-bangash/SupplyPilot-AI/tree/3ffcfa2bff4fd5920e7a3fe0b37035084e5e2732). It lacks several later OCR, review, search and download tests listed here. Use the pinned revision for these commands; do not apply its counts to `main`.
- The local inventory contains **19 pytest modules and 148 statically named test declarations** at the pinned revision. Parameterization and skips affect execution counts; declaration counts are not pass counts.
- Browser screenshots and their JSON report below come from the older local rehearsal at [48bb8bd](https://github.com/shah-hussain-bangash/SupplyPilot-AI/tree/48bb8bda4356fc341de01b34683517b71f2151d6), not from PR #30's hosted run. They are synthetic testing evidence, not production or compliance evidence.
- Runs overlap; do not add their totals together. SQLite browser checks do not prove PostgreSQL RLS. PostgreSQL OCR projection tests do not prove real OCR quality.

## Automated tests

### Replay commands

Run from a disposable checkout of the stated revision. CI uses Python 3.12, Node 22 and locked frontend dependencies. All purchasing acceptance uses the local ERP simulator; live ERP, email, payments and external model calls are outside these results.

| Test / type | Working directory | Command | Requirements and scope |
| --- | --- | --- | --- |
| Backend pytest suite | `backend/` | `python -m pytest -q` | Install `backend/requirements.txt`; fixtures use isolated synthetic data. |
| Focused backend test | `backend/` | `python -m pytest tests/test_evidence_reviews.py -q` | Substitute a suite below or append `::test_name` from the named-test index. |
| Required real OCR tests | `backend/` | `REQUIRE_LOCAL_OCR=true python -m pytest tests/test_local_ocr.py -q` | POSIX shell syntax; Tesseract English and Poppler required. Missing tools cause local skips unless required. |
| Real OCR fixture smoke | Project root | `python scripts/ocr_engine_smoke.py` | Actual engine against hash-checked synthetic PDFs and frozen labels in `backend/tests/fixtures/ocr/labels.json`; no database. |
| Evidence contract tests | `frontend/` | `npm ci` then `node tests/evidence-contract.cjs` | Unicode anchors, source binding, review requests and citation/download contracts; not a browser journey. |
| Frontend compilation | `frontend/` | `npm run build` | TypeScript and Vite; compilation alone is not UI acceptance. |
| Browser acceptance | Project root | `python scripts/test_browser.py --prepare --commit-delay-ms 250 --output ./test-results/browser` | Installs locked frontend packages, builds and prepares Chromium; starts fresh temporary SQLite with synthetic accounts and simulator. Produces screenshots and `ui-test-result.json`. |
| PostgreSQL acceptance, concurrency and restore | Project root | `python scripts/test_postgres.py --docker --concurrency --restore-check --report ./test-results/postgres-acceptance.json` | Docker and backend dependencies; runner-owned disposable PostgreSQL 17 container, random credentials, synthetic data and cleanup. Never point at an application database. |

PowerShell equivalent for the real-OCR environment flag: `$env:REQUIRE_LOCAL_OCR='true'` before the pytest command. See the pinned [CI definition](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/.github/workflows/ci.yml) for exact hosted setup. The runner files are [scripts/test_browser.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/test_browser.py), [scripts/test_postgres.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/test_postgres.py) and [scripts/ocr_engine_smoke.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/ocr_engine_smoke.py).

### Backend suites

Commands run from `backend/`; each row names an existing suite, not an independently reported pass.

| Test file | Type | What it verifies | Focused command |
| --- | --- | --- | --- |
| [backend/tests/test_customer_quote_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_customer_quote_relational_reads.py) | Financial snapshot regression | Exact decimal strings, negative margins, extensions, stale/missing projections and supplier scope. | `python -m pytest tests/test_customer_quote_relational_reads.py -q` |
| [backend/tests/test_dispatch_boundary.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_dispatch_boundary.py) | Dispatch safety / integration | Expiry and technical proof are checked at dispatch; duplicate commit and post-effect cancellation are blocked. | `python -m pytest tests/test_dispatch_boundary.py -q` |
| [backend/tests/test_document_job_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_document_job_relational_reads.py) | Projection regression | Complete results and human-review facts survive reads; malformed/stale results and supplier access fail closed. | `python -m pytest tests/test_document_job_relational_reads.py -q` |
| [backend/tests/test_document_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_document_relational_reads.py) | Document integrity / authorization | Metadata privacy, page order, duplicates, whitespace, Unicode and tenant/supplier scope. | `python -m pytest tests/test_document_relational_reads.py -q` |
| [backend/tests/test_document_search.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_document_search.py) | Retrieval / citation / authorization | Exact Unicode offsets, all-term bounded passages, deterministic ordering, explicit abstention and inaccessible-source exclusion. | `python -m pytest tests/test_document_search.py -q` |
| [backend/tests/test_evidence_reviews.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_evidence_reviews.py) | Review API / integrity | Source-bound decisions, technical-only writes, retry idempotency, immutable extraction facts, pagination and rollback. | `python -m pytest tests/test_evidence_reviews.py -q` |
| [backend/tests/test_exception_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_exception_relational_reads.py) | Projection / lifecycle regression | Complete resolution snapshots, absent versus null metadata, timestamps and stale projection rejection. | `python -m pytest tests/test_exception_relational_reads.py -q` |
| [backend/tests/test_fulfillment_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_fulfillment_relational_reads.py) | Ledger regression | Receipt dispositions, exact invoice prices, reassessment history and missing/stale ledger rejection. | `python -m pytest tests/test_fulfillment_relational_reads.py -q` |
| [backend/tests/test_integrity.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_integrity.py) | Security / transactional regression | Lost updates, payload tampering, opt-in model gateway, timeout reconciliation, duplicate dispatch and invoice limits. | `python -m pytest tests/test_integrity.py -q` |
| [backend/tests/test_inventory_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_inventory_relational_reads.py) | Inventory projection regression | Balances, ordered inbound rows, stale header rejection, missing rows and timestamp compatibility. | `python -m pytest tests/test_inventory_relational_reads.py -q` |
| [backend/tests/test_invoice_recheck.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_invoice_recheck.py) | Finance / authorization regression | Invoice identity and assessment history, cumulative matching, revisions, role scope and closed-order protection. | `python -m pytest tests/test_invoice_recheck.py -q` |
| [backend/tests/test_local_ocr.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_local_ocr.py) | OCR unit / subprocess / real-engine integration | Native-text bypass, resource limits, timeouts, cleanup, quarantine, opt-in behavior and frozen real-engine fixture labels. | `python -m pytest tests/test_local_ocr.py -q` |
| [backend/tests/test_order_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_order_relational_reads.py) | Order projection regression | Exact prices, counters, complete line snapshots and rejection of stale/missing projections. | `python -m pytest tests/test_order_relational_reads.py -q` |
| [backend/tests/test_original_source.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_original_source.py) | Download integrity / authorization | Exact bytes and SHA-256, revision binding, attachment headers, supplier/tenant boundaries and audit commit before success. | `python -m pytest tests/test_original_source.py -q` |
| [backend/tests/test_plan_relational_reads.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_plan_relational_reads.py) | Plan snapshot regression | Approval/execution metadata, historical snapshots, zero-purchase values and stale projection rejection. | `python -m pytest tests/test_plan_relational_reads.py -q` |
| [backend/tests/test_quote_revisions.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_quote_revisions.py) | Revision / invalidation regression | Required revision, quotation history, approval invalidation and duplicate active exceptions. | `python -m pytest tests/test_quote_revisions.py -q` |
| [backend/tests/test_solver.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_solver.py) | Optimization / numerical reference | Pack sizes, MOQ, fixed costs and infeasibility against an exact reference. | `python -m pytest tests/test_solver.py -q` |
| [backend/tests/test_transaction_response.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_transaction_response.py) | Transaction / fault injection | Commit precedes HTTP success; commit failure rolls back source and audit. | `python -m pytest tests/test_transaction_response.py -q` |
| [backend/tests/test_workflow.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/backend/tests/test_workflow.py) | API / authorization / end-to-end | Identity, tenant and supplier boundaries, uploads, technical review, approval, uncertain execution, receiving, invoices, closure and forecasting leakage. | `python -m pytest tests/test_workflow.py -q` |

### PostgreSQL acceptance groups

These modules are invoked by `scripts/test_postgres.py`; they are not standalone command-line programs. Use the PostgreSQL command above for every row.

| Test file | Type | What it verifies |
| --- | --- | --- |
| [scripts/postgres_acceptance_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_acceptance_cases.py) | API / projection integration | Role and tenant collection/detail parity, revisions, procurement lifecycle and permissioned reads. |
| [scripts/postgres_concurrency_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_concurrency_cases.py) | Concurrent integration | Overlapping execute/reconcile/receipt/invoice requests serialize without duplicate effects. |
| [scripts/postgres_customer_quote_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_customer_quote_cases.py) | Storage / constraint / rollback | Commercial snapshots, exact decimal constraints, tenant links, runtime write denial and rollback. |
| [scripts/postgres_customer_quote_read_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_customer_quote_read_cases.py) | API read integration | Customer-quote read parity and scope from projected snapshots. |
| [scripts/postgres_document_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_document_cases.py) | Document storage / isolation | Complete metadata and ordered page text, backfill, invalid edits, parent links and rollback. |
| [scripts/postgres_document_job_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_document_job_cases.py) | Job storage / isolation | Complete result snapshots, candidate sequence, source links, immutable completed identity and rollback. |
| [scripts/postgres_evidence_review_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_evidence_review_cases.py) | Review API integration | Source-bound decisions, permission checks, retries and unchanged extraction/business facts. |
| [scripts/postgres_exception_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_exception_cases.py) | Exception storage / isolation | Backfill and lifecycle snapshots, tenant links and rejected-write preservation. |
| [scripts/postgres_inventory_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_inventory_cases.py) | Inventory storage / isolation | Backfill, synchronization, invalid balances/inbound rows, forced RLS and rollback. |
| [scripts/postgres_ocr_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_ocr_cases.py) | Projection contract | OCR metadata and review scope through API/storage; actual OCR engine is tested separately. |
| [scripts/postgres_plan_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_plan_cases.py) | Plan storage / isolation | Payload, approval and execution snapshots, source links and transactional preservation. |
| [scripts/postgres_restore_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_restore_cases.py) | Recovery regression | Synthetic dump/restore parity for data, definitions, ownership, RLS and grants inside one disposable cluster; not full operational recovery. |
| [scripts/postgres_review_history_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_review_history_cases.py) | Migration / immutability / fault injection | Older source-revision backfill, runtime edit/delete denial, duplicate retry keys, cross-tenant links, rollback and failed-upgrade DDL rollback in separate clones. |
| [scripts/postgres_search_cases.py](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/scripts/postgres_search_cases.py) | Search / authorization integration | Exact projection-backed citations, inaccessible source exclusion and explicit no-evidence results. |

### Browser and frontend checks

- [frontend/tests/ci-smoke.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/ci-smoke.cjs): real Chromium end-to-end acceptance. Named checks include role-specific login, buyer approval denial, technical certificate review, AED 7,250 sourcing, manager approval, timeout uncertainty, reconciliation, partial receiving, invoice reassessment and order closure. It also checks 18 buyer screens, mobile layout, exact Unicode highlights, inert hostile source markup, accepted/corrected/rejected field history, role restrictions, explicit search abstention and rejection of altered download bytes. Invoked by the isolated browser runner above.
- [frontend/tests/evidence-contract.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/evidence-contract.cjs): Node assertion suite for evidence/source/field-review/search/download contracts; command `node tests/evidence-contract.cjs` from `frontend/`.
- Additional existing Playwright scripts: [frontend/tests/smoke.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/smoke.cjs) (seeded procurement journey), [frontend/tests/website.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/website.cjs) (public-route layout/navigation/download checks), [frontend/tests/professional-polish.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/professional-polish.cjs) (responsive visual checks), [frontend/tests/workflow-diagrams.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/workflow-diagrams.cjs) (diagram UI checks), and [frontend/tests/invoice-recheck.cjs](https://github.com/shah-hussain-bangash/SupplyPilot-AI/blob/22060f2c9f2315c4b28f91bf1479e9423ae0be7a/frontend/tests/invoice-recheck.cjs) (mocked finance reassessment UI). They are **not separate jobs in the cited CI run** and have no new results here. Their invocation is `node tests/<filename>.cjs` from `frontend/`; inspect each script's existing server, credential, browser and output prerequisites first. Some contain fixed local URLs or output paths. Use disposable test data; do not run them against an installed working portal.

### Historical automated results

| Date / tested revision | Recorded result | Evidence and limits |
| --- | --- | --- |
| **27 November 2026**, `22060f2` | All **4** hosted jobs succeeded; **1,853 PostgreSQL checks**, **55 browser checks**, **39 evidence contracts**, frontend build, backend suite and required real OCR smoke succeeded. | [Original CI run 45946206737](https://github.com/shah-hussain-bangash/SupplyPilot-AI/actions/runs/45946206737). Head SHA was rechecked during this inventory. See [historical local validation record](evidence/review-storage-validation-2026-11-27.json). The workflow does not upload screenshot artifacts. No new run was started. |
| Historical local rehearsal, `22060f2` | **271 backend tests passed; 3 real-OCR cases skipped** because host tools were absent. Disposable PostgreSQL **1,853 checks passed**, including concurrency and restore. | [Validation record](evidence/review-storage-validation-2026-11-27.json) and [complete PostgreSQL check report](evidence/postgres-acceptance-0014.json). Local skips are not passes; hosted real-engine evidence is separate. |
| Historical local browser rehearsal, `48bb8bd` | **55 checks passed**, 7 login roles, 18 buyer screens, no recorded browser errors; temporary SQLite. | [Complete browser check names and results](evidence/browser-acceptance-48bb8bd.json). The report itself has no execution timestamp; the included screenshot displays November 26 review events. Do not infer an exact run time from that alone. |

The earlier reported **957 checks** are not repeated as a current result: this inventory does not attach that number to a verified original run/revision pair. No results are inferred from screenshots alone.

### Existing testing screenshots

These are unchanged images from the local browser rehearsal at `48bb8bd`, generated by `frontend/tests/ci-smoke.cjs`. They contain synthetic test text only. They were visually checked before inclusion; neither is a design mockup or general product image.

1. **Search citation and hostile-markup rendering check:** shows one exact synthetic source passage and HTML-like text rendered inert. Assertions and pass status are in the browser report; the image alone does not establish authorization or mutation safety.

![Historical automated search citation check](evidence/document-search-desktop.png)

2. **Mobile field-review history check:** accepted SKU, corrected quantity retained separately, rejected grade, exact highlighted source span and earlier decisions. This tests extraction-review presentation, not material certification or purchase approval.

![Historical automated mobile field-review check](evidence/field-review-mobile.png)

## Manual checks and operator-observed evidence

These records are separate from the automated suite totals above.

| Check | Procedure / location | Historical observation | Limits |
| --- | --- | --- | --- |
| Original-file download walkthrough | In the separate synthetic preview, technical user opens the evidence workspace and selects **Download original source**. A subsequent read-only file/audit check compares SHA-256 and revision. | **27 November 2026**, `48bb8bd`: downloaded synthetic PDF hash matched revision 1; `document.downloaded` audit actor was `technical`; 3 prior reviews remained; plan/order/exception counts stayed 0. [Existing verification record](evidence/download-walkthrough-2026-11-27.json). | The read-only hash/audit portion was automated after browser interaction. Local PDF opening was blocked by browser policy, so visual inspection in a PDF viewer was **not completed**. No PostgreSQL-history claim. |
| Development backup initiated by operator | Existing local helper `Backup-SupplyPilot-Procurement.py --server-stopped` using the development Python environment; helper is outside the published project tree, so there is no fabricated repository link. | User-supplied console result **30 November 2026, 10:20:56 Asia/Dubai** reported backup and database restore check passed at `0013_proc_customer_quotes`: rows and database definitions/grants matched, closed synthetic AED 7,250 order preserved. | Operator-triggered automated backup, not a manual proof of recovery. Private `verification.json`, database dump, runtime files, account data and machine paths are intentionally not copied here. Source commit was not recorded in that console result. Full application/file recovery and functional replay were not established. |

Replay the manual walkthrough only in a disposable synthetic preview with an assigned technical test identity. Expected results: download succeeds for the current revision/hash, the saved bytes match that source, one download audit is recorded, and extraction/business records are unchanged. Record a fresh outcome rather than treating the historical observation as current.

## Planned tests — not completed by this inventory

| Planned test | Proposed type / expected evidence | Status |
| --- | --- | --- |
| Representative document corpus | Frozen, rights-cleared real-format documents; extraction accuracy, citation offsets, abstention, malicious-source and OCR failure metrics. | Planned; synthetic fixture passes do not establish representative accuracy. |
| Full independent recovery | Restore database, runtime/object files, roles and application into a separate environment; replay a functional workflow and measure recovery time/data loss. | Planned; current same-cluster database parity checks are narrower. |
| Real ERP sandbox acceptance | Approved non-production ERP references, timeout/retry/webhook/partial-posting and reconciliation failure cases. | Planned; simulator results are not live integration evidence. |
| Security, accessibility and capacity acceptance | Independent threat tests, identity lifecycle/revocation, malware scanning, screen-reader/contrast/keyboard review, sustained load and fault tests with approved operating targets. | Planned; responsive screenshots and automated smoke checks do not replace these assessments. |
| Review retention and administrative tamper controls | Reviewed retention/purge procedure and independently retained audit evidence; test trusted-administrator and compromised-runtime boundaries. | Planned; runtime append-only checks do not make an externally tamper-proof ledger. |

## Named backend test index

Static declarations from the pinned test files, without copying test implementations. Parameterized declarations may execute multiple cases. Use the focused command above plus `::test_name`.

<details>
<summary>test_customer_quote_relational_reads.py</summary>

- `test_exact_projected_financial_snapshot_and_extensions`
- `test_metadata_comes_from_projection_without_legacy_fallback`
- `test_collection_decimal_text_keeps_fractional_margin_exact`
- `test_missing_or_stale_quote_fails_closed`
- `test_incomplete_snapshot_fails_closed`
- `test_amount_disagreement_fails_closed`
- `test_supplier_scope_and_tenant_join_do_not_read_source_payload`
- `test_sqlite_retains_aggregate_fallback`

</details>

<details>
<summary>test_dispatch_boundary.py</summary>

- `test_expiry_checked_at_dispatch_and_pending_cancel_releases_reservations`
- `test_queued_requirements_and_duplicate_commit_are_locked`
- `test_revoked_technical_proof_blocks_queued_dispatch`
- `test_cancel_after_possible_external_effect_is_forbidden`

</details>

<details>
<summary>test_document_job_relational_reads.py</summary>

- `test_projected_result_preserves_review_facts_and_extensions_without_aliasing`
- `test_private_model_version_comes_from_projection`
- `test_empty_candidate_result_is_readable`
- `test_missing_or_stale_projection_fails_closed`
- `test_incomplete_projected_result_fails_closed`
- `test_supplier_scope_hides_all_jobs_and_query_avoids_source_result`
- `test_job_keeps_sqlite_fallback`

</details>

<details>
<summary>test_document_relational_reads.py</summary>

- `test_document_metadata_uses_projection_and_keeps_text_private`
- `test_evidence_preserves_page_order_duplicates_whitespace_and_unicode`
- `test_missing_or_stale_document_header_fails_closed`
- `test_missing_or_extra_page_rows_fail_closed`
- `test_evidence_fails_closed_when_returned_page_array_is_incomplete`
- `test_invalid_document_metadata_snapshot_fails_closed`
- `test_collection_metadata_does_not_require_loading_page_text`
- `test_quarantined_evidence_keeps_existing_read_contract`
- `test_optional_error_key_presence_is_preserved`
- `test_supplier_document_scope_checks_both_source_and_projection`
- `test_document_keeps_sqlite_fallback`

</details>

<details>
<summary>test_document_search.py</summary>

- `test_exact_unicode_passage_offsets_and_all_term_matching`
- `test_casefold_expansion_does_not_shift_original_offsets`
- `test_terms_must_share_a_bounded_passage_and_ties_are_deterministic`
- `test_nonsearchable_queries_are_explicit_errors`
- `test_scope_limits_do_not_silently_report_no_evidence`
- `test_internal_roles_receive_exact_citations_without_mutation`
- `test_existing_search_role_boundary_is_preserved`
- `test_foreign_quarantined_and_missing_evidence_are_not_results`
- `test_document_deletion_removes_search_result`

</details>

<details>
<summary>test_evidence_reviews.py</summary>

- `test_source_bound_review_event_preserves_extraction_and_business_records`
- `test_retry_is_idempotent_and_new_key_retains_prior_decision`
- `test_only_technical_role_can_record_review`
- `test_supplier_and_cross_tenant_scope`
- `test_invalid_or_stale_review_changes_nothing`
- `test_unreliable_source_cannot_be_reviewed`
- `test_commit_failure_rolls_back_review_and_both_audit_events`
- `test_job_history_pagination_and_scope`

</details>

<details>
<summary>test_exception_relational_reads.py</summary>

- `test_exception_consumes_projection_and_full_snapshot_without_aliasing`
- `test_exception_missing_or_stale_projection_fails_closed`
- `test_exception_invalid_snapshot_fails_closed`
- `test_manual_and_automatic_resolution_fields_are_retained_separately`
- `test_open_case_preserves_absent_resolution_fields`
- `test_explicit_null_optional_key_is_preserved`
- `test_exception_collection_and_detail_timestamp_formats_match`
- `test_exception_keeps_sqlite_fallback`

</details>

<details>
<summary>test_fulfillment_relational_reads.py</summary>

- `test_receipt_reads_all_dispositions_and_time_from_projection`
- `test_invoice_reads_exact_price_and_complete_recheck_assessment_without_aliasing`
- `test_missing_or_stale_ledger_projection_fails_closed`
- `test_legacy_invoice_preserves_absent_optional_fields`
- `test_invoice_preserves_explicit_null_recheck_fields`
- `test_ledger_adapter_keeps_sqlite_fallback`
- `test_postgresql_json_timestamp_matches_detail_timestamp`

</details>

<details>
<summary>test_integrity.py</summary>

- `test_cas_blocks_lost_updates`
- `test_model_quote_must_exist`
- `test_model_gateway_is_opt_in`
- `test_approved_payload_tampering_blocks_execution`
- `test_no_blind_retry_after_timeout`
- `test_repeat_confirmed_dispatch_does_not_duplicate`
- `test_repeated_invoice_cannot_exceed_accepted_quantity`
- `test_live_mutation_after_execution_requires_amendment`

</details>

<details>
<summary>test_inventory_relational_reads.py</summary>

- `test_inventory_uses_normalized_balances_and_ordered_inbound_without_aliasing`
- `test_empty_inventory_preserves_optional_inbound_key`
- `test_inventory_missing_or_stale_header_fails_closed`
- `test_missing_inbound_rows_fail_closed`
- `test_inventory_collection_and_detail_timestamp_formats_match`
- `test_old_inventory_timestamp_can_still_be_read`
- `test_inventory_keeps_sqlite_fallback`

</details>

<details>
<summary>test_invoice_recheck.py</summary>

- `test_same_invoice_history_and_generated_exception_resolution`
- `test_recheck_never_waives_required_checks`
- `test_cumulative_matching`
- `test_role_and_tenant_scope`
- `test_stale_revisions`
- `test_manual_exception_preserved`
- `test_closed_order_cannot_be_rechecked`

</details>

<details>
<summary>test_local_ocr.py</summary>

- `test_native_pages_do_not_require_tools`
- `test_missing_engine_fails_closed`
- `test_page_limit_precedes_tools`
- `test_only_empty_pages_are_ocrd_in_original_order`
- `test_unreadable_or_overlong_page_rejects_whole_attempt`
- `test_timeout_or_tool_failure_quarantines_and_cleans_files`
- `test_document_deadline_is_shared_between_tools`
- `test_ocr_remains_disabled_by_default`
- `test_enabled_scan_preserves_review_scope_source_and_authority`
- `test_failed_ocr_never_creates_completed_job`
- `test_pdf_guards_precede_ocr`
- `test_real_ocr_pipeline_against_frozen_labels`
- `test_real_blank_scan_is_quarantined`

</details>

<details>
<summary>test_order_relational_reads.py</summary>

- `test_order_reads_projected_prices_counters_and_snapshot_without_mutating_source`
- `test_missing_or_stale_order_header_fails_closed`
- `test_missing_order_lines_fail_closed`
- `test_open_order_does_not_add_absent_close_timestamp_or_line_defaults`
- `test_order_adapter_keeps_sqlite_fallback`
- `test_postgresql_json_timestamp_matches_order_detail`

</details>

<details>
<summary>test_original_source.py</summary>

- `test_original_bytes_hash_revision_attachment_and_audit`
- `test_stale_or_invalid_binding_sends_no_file_and_no_download_audit`
- `test_unreliable_original_cannot_be_downloaded`
- `test_supplier_and_tenant_boundaries_are_preserved`
- `test_download_audit_commit_failure_prevents_http_success`

</details>

<details>
<summary>test_plan_relational_reads.py</summary>

- `test_plan_reads_projected_snapshot_metadata_and_preserves_history`
- `test_plan_missing_or_stale_projection_fails_closed`
- `test_pending_plan_preserves_absent_approval_and_execution_keys`
- `test_plan_collection_and_detail_expiry_formats_match`
- `test_plan_keeps_sqlite_fallback`
- `test_zero_purchase_snapshot_retains_exact_values`

</details>

<details>
<summary>test_quote_revisions.py</summary>

- `test_quote_update_requires_revision`
- `test_quote_revision_preserves_history_and_invalidates_plan`
- `test_duplicate_active_exception_returns_existing`

</details>

<details>
<summary>test_solver.py</summary>

- `test_pack_moq_and_fixed_cost_against_exact_reference`
- `test_infeasible_pack_constraint`

</details>

<details>
<summary>test_transaction_response.py</summary>

- `test_commit_finishes_before_http_success_is_sent`
- `test_commit_failure_returns_error_and_rolls_back_source_and_audit`

</details>

<details>
<summary>test_workflow.py</summary>

- `test_login_and_identity`
- `test_anonymous_and_forged_identity`
- `test_resource_and_file_scope`
- `test_other_tenant_and_supplier_collections`
- `test_roles_cannot_award`
- `test_upload_evidence_graph_and_bad_files`
- `test_large_upload_rejected`
- `test_three_state_compliance`
- `test_permissioned_retrieval`
- `test_exact_revision_conflict`
- `test_correction_invalidates_approval`
- `test_plan_checked_cost_and_unknown_exclusion`
- `test_no_eligible_capacity_and_budget`
- `test_stale_stock_and_late_inbound`
- `test_authority_and_self_approval`
- `test_expired_approval_and_payload_tamper`
- `test_uncertain_reconcile_and_replay`
- `test_idempotency_conflict_other_plan`
- `test_unapproved_and_double_dispatch`
- `test_partial_receipt_quarantine_and_overreceipt`
- `test_invoice_mismatch_and_duplicate`
- `test_complete_procurement_case`
- `test_supplier_cannot_impersonate_competitor`
- `test_exception_owner_evidence_and_reopen`
- `test_forecast_no_lookahead`
- `test_commercial_margin_and_feedback`
- `test_checker_rejects_tampered_total`

</details>
