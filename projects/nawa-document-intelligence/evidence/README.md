# Historical evidence from the local portal

[Project inventory](../README.md)

The filenames below are relative to the full portal root. The excerpts summarize the recorded checks. Full local reports and recordings are unavailable in this public inventory unless a public artifact is linked.

## Service Desk and Knowledge Assistant evidence

- **30 November 2026 · Service Desk** — `docs/implementation/verification/service-desk/backlog-age-20261130.json` records the frontend build and 330 integration tests in that historical run. It also records English/Arabic backlog counts matching the linked queues, sign-in, 38 dashboard items and bilingual search. That folder also contains `priority-edit-20261130.json`, `priority-retry-20261130.json`, `complete-queue-20261130.json` and `resolution-timing-20261130.json` for scoped priority edits, concurrent editing, older records and recorded first resolution respectively.
- **26 and 30 November 2026 · Knowledge Assistant** — `docs/implementation/verification/knowledge-assistant/result-20261126.json` records English desktop and Arabic mobile retrieval with versioned source opening and missing-field abstention. `policy-effective-dates-20261130.json` covers applied policy dates. `feedback-postgres-20261130.json` records the disposable PostgreSQL answer report workflow, outcomes and tenant boundaries.

## Bilingual UI and accessibility evidence

- **26 November 2026** — The `docs/implementation/verification/dashboard-accessibility/` reports use filenames ending in `-20261126.json`. Historical axe runs recorded the dashboard at 1,440 and 320 CSS px in English and Arabic. Chromium, Firefox and Playwright WebKit are recorded. `routes-after-20261126.json` covers nine signed-in routes and 36 initial-render views. `contrast-after-20261126.json` records measured minima of 5.65:1 for the attention count and 5.71:1 for chart labels. `screen-reader-20261126.json` records ten matched NVDA speech-command steps per language with a silent synthesizer. The per-area reports record localization states and mocked writes as noted on each check page.
- The dated [public dashboard screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-portal-overview.webp) shows the synthetic workspace at a separate published portal revision. It is visual context for the interface.

## Procurement and pilot evidence

- **26 November 2026** — `docs/implementation/verification/quotation-comparison/currency-rule-fixed-20261126.json` records the follow-up after a mixed-currency budget warning was corrected. Same-currency VAT and budget checks were retained, and real mixed-currency quotes still could not proceed to approval.
- **26 November 2026** — `docs/implementation/verification/reviewer-decisions/revision-round-trip-20261126.json` records a change request, revised comparison and independent approval while preserving prior feedback. The [public review screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-independent-review.webp) illustrates simulated approval.
- **27 and 30 November 2026** — `docs/implementation/verification/bilingual-pilot/rehearsal-20261127.json` and `handover-pilot-20261130.json` document scripted synthetic English-desktop and Arabic-mobile rehearsal. The participant instructions and empty feedback template are in `docs/implementation/verification/bilingual-pilot/README.md`. No participant results are available.

## Evidence history and document recovery

- **26 November 2026** — `docs/implementation/verification/evidence-history/result-20261126.json` records opened historical originals and preserved version links. `docs/implementation/verification/document-recovery/result-20261126.json` records failed encrypted input, retry and a readable replacement whose history retained the initial failure.

## Portal OCR development benchmark

- **26 November 2026** — `evals/ocr-quotation-baseline-20261126.json` and `evals/README-ocr-benchmark.md` record the 18-scan baseline. The report counted 41/108 exact fields and four scans with all six fields correct. The local layout-aware replay recorded 55/108 exact fields. The fixtures are synthetic.
- **30 November 2026** — `evals/ocr-quotation-tables-20261130.json` and `evals/ocr-quotation-arabic-20261130.json` record the table and supplemental Arabic OCR follow-ups. [Public OCR source-view screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-arabic-scanned-ocr.webp) illustrates source verification and a warning, and does not show the benchmark scores.

## Quality and retrieval replay evidence

- **9 November 2026 · v0.6.4** — `docs/implementation/verification/v064/quality-lexical.json` records 100 drafted questions and two OCR fixtures. It recorded lexical Recall@4 of 0.50, unsupported candidate-empty rate of 0.45 and scan-field F1 of 1.00 in English and 0.80 in Arabic.
- **9 November 2026 · v0.6.5** — `docs/implementation/verification/v065/captured-replay.json` records 76/80 exact-title hits, including 36/40 cross-language hits, on captured embedding scores. The report distinguishes replayed vectors from a fresh model run. See the [published retrieval guide](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/25_V065_CROSS_LANGUAGE_RETRIEVAL.md).
- The [published v0.6.6 count guide](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/26_V066_SOURCE_BOUND_COUNTS.md) and local `docs/implementation/verification/v066/count-replay.json` record source-bound count regressions and limitations. They give no general model-quality or production acceptance result.

## Identity and staging evidence

- **26 November 2026** — `docs/implementation/verification/identity-staging/result-20261126.json` and `workflow-result-20261126.json` record loopback HTTPS Keycloak authentication, cookie protections, logout and a separately signed analyst/reviewer workflow with disposable SQLite and synthetic identities.
- **30 November 2026** — `docs/implementation/verification/identity-staging/handover-oidc-postgres-20261130.json` records the disposable PostgreSQL handover workflow. `frontend-preflight-20261130.json` records loopback HTTPS and approved build checks with synthetic issuer discovery. Company acceptance is pending.

## Monitoring and performance evidence

- **26 November 2026** — `docs/implementation/verification/health-monitor/result-20261126.json`, `components-20261126.json` and `routing-20261126.json` document local outage, component/heartbeat and retry/checkpoint checks with a controlled receiver.
- **26 and 27 November 2026** — `docs/implementation/verification/workload-performance/postgres-workload-20261126.json` records 39 synthetic workflows and 364 HTTP requests, with zero failures in that local run. `postgres-capacity-20261127.json` records 56 workflows and 480 requests with p95 of 258.45 ms at eight concurrent pairs. `handover-operations-20261130.json` records a further local gateway and loopback receiver drill. These figures describe synthetic loopback load.

## Recovery and rollback evidence

- **26 November 2026** — `docs/implementation/verification/sqlite-recovery/result-20261126.json` records a reviewed case and original versions reopened after local restore. `docs/implementation/verification/database-incident/worker-reconnect-20261126.json` records the same staged worker processing queued evidence after PostgreSQL returned.
- **26 and 30 November 2026** — `docs/implementation/verification/postgres-recovery/result-20261126.json` and `handover-restore-20261130.json` document disposable PostgreSQL and evidence restore. The handover report records two verified evidence downloads. `reconciliation-20261127.json` records access reconciliation.
- **26 and 30 November 2026** — `docs/implementation/verification/web-release-rollback/result-20261126.json` and `docs/implementation/verification/stack-release-rehearsal/handover-rollback-20261130.json` document restoring the previous web build or stack and checking sessions and case/evidence continuity. Target recovery objectives remain open.
