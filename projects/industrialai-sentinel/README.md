# IndustrialAI Sentinel — testing inventory and historical evidence

Reviewed **1 December 2026 (Asia/Dubai)**. [Original project repository](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel).

Testing information only: existing test names/types, assertions, file locations, commands and recorded evidence. **No application tests, browser walkthroughs, recovery drills, model training or CI jobs were rerun for this review.** Inventory/link validation is documentation checking, not a new application test pass. The original project was not modified.

## Source and result boundaries

- Inventory baseline: published revision [a15ec8d](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/tree/a15ec8def646fd184b75aa414548fe1c2c148e46). There are **36 backend pytest modules (258 named function declarations)** and **7 Node test files (20 named tests)**. Parameterization produces more executed cases than function declarations; static counts are not pass counts.
- **Historical local Windows run, 30 November 2026:** 374 backend cases passed with 2 warnings; 20 Node tests passed; TypeScript/Vite build passed. The focused 30-case run overlaps the full suite and must not be added to 374.
- **Historical hosted Ubuntu CI, 30 November 2026, same published revision:** build and all 20 Node tests passed; backend pytest failed during test-configuration import: `ModuleNotFoundError: No module named 'qrcode'` (exit 4). This is **not** a hosted backend pass or a completed backend case count. [Hosted run](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/actions/runs/46366743727) · [Job summary](evidence/hosted-ci-2026-11-30.json).
- Local and hosted environments differ. Older-schema results below do not establish current-revision success. Synthetic fixtures, simulated outcomes and visual checks do not establish real equipment, real email delivery, physical maintenance, production capacity or complete disaster recovery.
- The 30 November browser verification was **unavailable before navigation**. No new screenshot or visual acceptance is claimed for the rehearsal-report download page. Earlier screenshots retain their own dates and scope.

## Automated tests

### Commands and environment

Run replay commands only in a disposable checkout of the stated revision, separate from the installed application and its configuration. These commands were not executed during this documentation review.

| Check | Working directory | Command / prerequisite | Scope |
| --- | --- | --- | --- |
| Backend fixture setup | Project root | `python -m pip install -r requirements.lock.txt`, then `python -m pip install cryptography==50.0.2 qrcode==8.2` | Python 3.12; the two MFA pins appear in [requirements.txt](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/requirements.txt). The historical local environment already had these dependencies. The hosted job installed only the lock file and failed on missing `qrcode`; no dependency file was repaired here. |
| Full backend suite | Project root | `python -m pytest -q` | [pyproject.toml](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/pyproject.toml) discovers `tests/`. [tests/conftest.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/conftest.py) creates synthetic temporary SQLite data by default. Ensure `SENTINEL_TEST_DATABASE_URL` is unset when intending SQLite. This is not a browser suite. |
| One backend module / case | Project root | `python -m pytest tests/test_rehearsal_exports.py -q`; append `::test_html_escapes_names_notes_checks_and_unicode` to the file path for one case | Substitute an indexed file/case. Parameterized functions can collect multiple cases. |
| Focused rehearsal/report checks | Project root | `python -m pytest tests/test_rehearsal_exports.py tests/test_notification_rehearsals.py -q` | Historical local result: 30 passed, included in the full suite. |
| Node test setup and run | Project root | `pnpm install --frozen-lockfile`, then `pnpm test:ui` | [package.json](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/package.json) runs `node --experimental-strip-types --test tests-ui/*.test.ts`; Node >=24 and pnpm 11.25.0. Unit/contract checks, not end-to-end browser automation. |
| Frontend type/build check | Project root | `pnpm build`; `pnpm run typecheck` for TypeScript only | TypeScript project build plus Vite production build. Compilation is separate from visual, accessibility and latency acceptance. |
| Historical PostgreSQL acceptance helper | Isolated test checkout | `python scripts/verify_postgres.py` | [scripts/verify_postgres.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/scripts/verify_postgres.py) requires an explicitly prepared empty loopback `postgresql+psycopg` database named `sentinel_test_*` and a non-superuser. **The helper is pinned to schema 0008**, while this inventory is schema 0022. It is not current-schema acceptance; no current PostgreSQL run is claimed. |
| SQLite recovery verification | Disposable checkout and synthetic data only | `python scripts/verify_recovery.py` | [scripts/verify_recovery.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/scripts/verify_recovery.py) generates an isolated backup/restore report. It reads configured data and writes evidence; the pytest recovery module supplies isolated fixtures. Do not run this inventory against operator data. |
| Synthetic evaluation | Disposable checkout | `python scripts/evaluate_model.py` | [scripts/evaluate_model.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/scripts/evaluate_model.py) writes a synthetic model/evaluation artifact. Recorded metrics below were not regenerated during this review and do not establish real-equipment accuracy. |

### Backend suite index

Each row gives the suite name/type, a short assertion summary and replay command. Exact named cases and pinned line locations appear in the expandable index.

| Test suite / file | Type | What it verifies | Command from project root |
| --- | --- | --- | --- |
| [tests/test_accounts.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_accounts.py) | Account security / API / transport unit | Single-use invitations, reset/session revocation, expiry/resend, mail permissions and TLS safeguards. | `python -m pytest tests/test_accounts.py -q` |
| [tests/test_admin_mfa.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py) | Cryptographic unit / authentication integration | RFC 6238 vectors, encrypted enrollment, replay/expiry, backup codes, administrator policy and device replacement. | `python -m pytest tests/test_admin_mfa.py -q` |
| [tests/test_condition_inbox.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_inbox.py) | Read-only API / authorization / pagination | Review-state filters, equal-time cursor traversal, canonical site access and cursor scope. | `python -m pytest tests/test_condition_inbox.py -q` |
| [tests/test_condition_rule_drafts.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rule_drafts.py) | API / concurrency-control regression | Immutable revisions, stale versions, idempotency and rejection of equipment moves or activation through draft writes. | `python -m pytest tests/test_condition_rule_drafts.py -q` |
| [tests/test_condition_rules.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py) | Temporal numerical unit / API negative | Persistence/hysteresis boundaries, quality/gap resets, duplicate/non-finite samples and bounded read-only previews. | `python -m pytest tests/test_condition_rules.py -q` |
| [tests/test_event_upgrade.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_event_upgrade.py) | SQLite migration / rollback | Existing rows survive upgrades; failed event upgrades restore the preceding schema. | `python -m pytest tests/test_event_upgrade.py -q` |
| [tests/test_foundation.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py) | API / relational integrity / migration | Organization and hierarchy versions, roles, stable identities, duplicate codes, cross-site constraints and upgrade preservation. | `python -m pytest tests/test_foundation.py -q` |
| [tests/test_gateways.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py) | Credential / ingestion / transaction | Equipment scope, rotation/revocation/expiry, event deduplication, atomic rollback, role/site/CSRF checks and transport validation. | `python -m pytest tests/test_gateways.py -q` |
| [tests/test_inbox_investigations.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_inbox_investigations.py) | Read-only API / filter / authorization | Current approval/expiry status, filtering before pagination and concealment of inconsistent or out-of-scope investigation links. | `python -m pytest tests/test_inbox_investigations.py -q` |
| [tests/test_live_rules.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py) | Evaluator / transaction integration | Explicit revision activation, new-sample persistence, hysteresis, pause, quality/gap resets, out-of-order input and rollback. | `python -m pytest tests/test_live_rules.py -q` |
| [tests/test_maintenance_windows.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py) | API / validation / migration | Immutable window drafts, interval validation, pagination/capacity, unchanged readings/work and schema-0016 preservation. | `python -m pytest tests/test_maintenance_windows.py -q` |
| [tests/test_match_investigations.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py) | Captured-evidence / API / concurrency | Exact trigger/revision binding, duplicate and concurrent-request protection, rollback, scope and independent approval. | `python -m pytest tests/test_match_investigations.py -q` |
| [tests/test_notification_plans.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py) | API / privacy / validation | Plan revisions, retries, history, current recipient eligibility and exact-match previews without address disclosure or dispatch. | `python -m pytest tests/test_notification_plans.py -q` |
| [tests/test_notification_rehearsals.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py) | State-machine / simulated retry / authorization | Deduplication, terminal outcomes, 30/60-second waits, exhaustion, changed-source blocking and no operational mail writes. | `python -m pytest tests/test_notification_rehearsals.py -q` |
| [tests/test_notification_reviews.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py) | Independent-review / authorization | Author separation, exact-version decisions, rule/recipient changes, history and no delivery authorization from planning review. | `python -m pytest tests/test_notification_reviews.py -q` |
| [tests/test_originals.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py) | File integrity / API / recovery / migration | Exact uploaded bytes, scoped attachment access, safe filenames, idempotency/rollback, changed-byte detection and explicit legacy gaps. | `python -m pytest tests/test_originals.py -q` |
| [tests/test_password_change.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py) | Authentication / session / negative | Current-password/CSRF validation, rejected-change preservation, rate limits, session revocation and removal of shared-demo access. | `python -m pytest tests/test_password_change.py -q` |
| [tests/test_projections.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py) | Data alignment / API / transaction / migration | Newest eligible frames, oldest-time alignment without interpolation, bad-event rejection, idempotent publication and provenance rollback. | `python -m pytest tests/test_projections.py -q` |
| [tests/test_quarantine.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py) | Data validation / API / database integrity | Retained rejection evidence, correction/replay/dismissal, deduplication, unsafe JSON/input bounds, scope and transaction rollback. | `python -m pytest tests/test_quarantine.py -q` |
| [tests/test_recovery.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py) | Filesystem / SQLite recovery / API security | Full-table comparison, committed WAL data, checksum/manifest/path safety, destination protection, corruption/FK failures and resource/role limits. | `python -m pytest tests/test_recovery.py -q` |
| [tests/test_rehearsal_exports.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py) | Export integrity / HTML safety / authorization | Complete history across outcomes, stale-version rejection, exact historical sources, separate current checks, escaping and incomplete-evidence rejection. | `python -m pytest tests/test_rehearsal_exports.py -q` |
| [tests/test_reliability.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py) | Statistics / data quality / API security | Triage/comparison calculations, bad/stale/constant inputs, bounded queries, read-only scenarios, idempotent saves and CSV formula escaping. | `python -m pytest tests/test_reliability.py -q` |
| [tests/test_review_queue.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py) | Cursor / search / read-only API | Equal-time traversal, filter/page/user/sensor-bound cursors, tampering/expiry, literal search and non-leaking scoped metrics. | `python -m pytest tests/test_review_queue.py -q` |
| [tests/test_rule_assignments.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_assignments.py) | Ownership / authorization / history | Assign/reassign/clear, stale edits, idempotency, lost membership, resolved-review restrictions and bounded history. | `python -m pytest tests/test_rule_assignments.py -q` |
| [tests/test_rule_evidence.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_evidence.py) | Captured-evidence / read-only API | Exact trigger and matched revision, role/site scope, cross-equipment rejection and non-finite legacy context. | `python -m pytest tests/test_rule_evidence.py -q` |
| [tests/test_rule_exports.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_exports.py) | JSON export / privacy / read-only API | Exact evidence/history, canonical scope, explicit truncation, inconsistent links and non-finite context. | `python -m pytest tests/test_rule_exports.py -q` |
| [tests/test_rule_reviews.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_reviews.py) | Review state-machine / authorization | Acknowledgement/resolution and retries, active-signal resolution rejection, roles/CSRF and no maintenance side effects. | `python -m pytest tests/test_rule_reviews.py -q` |
| [tests/test_sensor_events.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py) | Numerical unit / ingestion / transaction | Unit dimensions/conversions/bounds, traceability, duplicates/out-of-order events, atomic batches, permissions and database constraints. | `python -m pytest tests/test_sensor_events.py -q` |
| [tests/test_sensor_upgrade.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py) | SQLite migration / drift / rollback | Versioned/unversioned adoption, backfill, repeatability, schema drift, failed-upgrade restoration and occupied-server-port refusal. | `python -m pytest tests/test_sensor_upgrade.py -q` |
| [tests/test_sensors.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py) | Registry / data quality / API integrity | Stable IDs, atomic mapped-sensor creation, preserved configuration, scoped versioned edits, quality/freshness and database constraints. | `python -m pytest tests/test_sensors.py -q` |
| [tests/test_site_upgrade.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_site_upgrade.py) | SQLite migration / permission preservation | Stable-site migration preserves records/permissions; invalid legacy memberships restore the prior database. | `python -m pytest tests/test_site_upgrade.py -q` |
| [tests/test_sites.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py) | Canonical authorization / relational integrity | Stable IDs and aliases, display changes, role/CSRF checks, forged legacy membership rejection and mismatched-site constraints. | `python -m pytest tests/test_sites.py -q` |
| [tests/test_team.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_team.py) | Account lifecycle / access-control API | Team scope/validation, stale edits, disable/reactivate/session revocation, self-protection and partial-administrator restrictions. | `python -m pytest tests/test_team.py -q` |
| [tests/test_window_control.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py) | Temporal state-machine / suppression integration | Approved future-window activation, overlap/adjacency, expiry/cancel, exact suppression evidence, delayed readings and persistence resets. | `python -m pytest tests/test_window_control.py -q` |
| [tests/test_window_reviews.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py) | Independent-review / authorization / pagination | Exact-revision decisions, author separation, validation/CSRF/site scope, pagination and no suppression from planning decisions. | `python -m pytest tests/test_window_reviews.py -q` |
| [tests/test_workflows.py](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py) | Cross-cutting API / synthetic workflow | Authentication/session/CSRF/origin/site guards, telemetry retries, independent approval, stale edits, simulated reconciliation, uploads/citations, quality and served UI/API. | `python -m pytest tests/test_workflows.py -q` |

### Node test index

| Test file | Type | What it verifies | Direct command from project root |
| --- | --- | --- | --- |
| [tests-ui/api-validation.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/api-validation.test.ts) | Node unit / error contract | Actionable password-validation messages, readable errors and no request-value disclosure. | `node --experimental-strip-types --test tests-ui/api-validation.test.ts` |
| [tests-ui/conditionMatchRoute.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionMatchRoute.test.ts) | Node unit / routing | Exact bookmarked condition identity, uppercase normalization and malformed/unrelated path rejection. | `node --experimental-strip-types --test tests-ui/conditionMatchRoute.test.ts` |
| [tests-ui/conditionReviewReport.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionReviewReport.test.ts) | Node unit / printable-report integrity | Identity/units/GST and zero/null preservation, inert escaped text, explicit omissions and inconsistent-metadata rejection. | `node --experimental-strip-types --test tests-ui/conditionReviewReport.test.ts` |
| [tests-ui/investigationRoute.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/investigationRoute.test.ts) | Node unit / routing | Explicit investigation identity and rejection of malformed, unrelated or extra path/query content. | `node --experimental-strip-types --test tests-ui/investigationRoute.test.ts` |
| [tests-ui/investigationStatus.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/investigationStatus.test.ts) | Node unit / status presentation | Approval expiry/invalidation, planning versus dispatch and revision versus resolution labels. | `node --experimental-strip-types --test tests-ui/investigationStatus.test.ts` |
| [tests-ui/maintenanceWindowTime.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/maintenanceWindowTime.test.ts) | Node unit / time validation | Explicit GST conversion independent of browser timezone; invalid calendar/interval rejection. | `node --experimental-strip-types --test tests-ui/maintenanceWindowTime.test.ts` |
| [tests-ui/workflows.test.ts](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/workflows.test.ts) | Node unit / publication and gateway validation | Earliest freshness deadline, invalid publication guards, source labels and scoped gateway sample/clock/unit checks. | `node --experimental-strip-types --test tests-ui/workflows.test.ts` |

### Exact named test declarations

This static index contains **258 backend function declarations** and **20 Node declarations**, not executed-case counts. Only test identifiers are copied; test implementations, fixtures, credentials and application code are excluded.

<details>
<summary>tests/test_accounts.py — 5 named declarations</summary>

- [`test_invitation_activation_single_use_no_secret_storage`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_accounts.py#L30)
- [`test_reset_generic_response_revokes_sessions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_accounts.py#L52)
- [`test_resend_expiry_disable_and_failed_mail`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_accounts.py#L68)
- [`test_mail_permissions_and_public_configuration`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_accounts.py#L90)
- [`test_gmail_transport_requires_tls_and_never_embeds_password`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_accounts.py#L103)

</details>

<details>
<summary>tests/test_admin_mfa.py — 7 named declarations</summary>

- [`test_rfc6238_sha1_vectors`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L35)
- [`test_enrollment_encryption_signin_backup_and_replay`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L39)
- [`test_challenge_expiry_attempts_csrf_and_account_changes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L58)
- [`test_policy_requires_all_admins_and_blocks_unverified_sessions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L72)
- [`test_backup_rotation_removal_and_new_admin_gate`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L90)
- [`test_nonadmin_shared_password_and_missing_key`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L103)
- [`test_device_replacement_keeps_policy_and_requires_new_enrollment`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_admin_mfa.py#L110)

</details>

<details>
<summary>tests/test_condition_inbox.py — 3 named declarations</summary>

- [`test_inbox_filters_current_review_state_and_is_read_only`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_inbox.py#L9)
- [`test_inbox_pagination_handles_equal_timestamps_without_missing_or_repeating`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_inbox.py#L26)
- [`test_inbox_enforces_canonical_site_access_role_and_cursor_scope`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_inbox.py#L44)

</details>

<details>
<summary>tests/test_condition_rule_drafts.py — 4 named declarations</summary>

- [`test_save_revise_history_stale_version_and_idempotent_retry`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rule_drafts.py#L18)
- [`test_draft_site_scope_and_roles`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rule_drafts.py#L52)
- [`test_rule_cannot_move_equipment_and_rejects_activation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rule_drafts.py#L65)
- [`test_drafts_enforce_site_access_even_for_engineer`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rule_drafts.py#L77)

</details>

<details>
<summary>tests/test_condition_rules.py — 8 named declarations</summary>

- [`test_persistence_hysteresis_and_exact_boundaries`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L14)
- [`test_quality_breaks_pending_and_active_runs`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L24)
- [`test_gaps_do_not_count_as_persistence_or_current_alarm`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L32)
- [`test_duplicate_times_and_nonfinite_values_break_continuity`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L41)
- [`test_preview_is_bounded_and_does_not_change_equipment_or_episodes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L53)
- [`test_preview_role_and_csrf_boundaries`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L82)
- [`test_scoped_engineer_cannot_preview_other_site`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L91)
- [`test_invalid_rule_rejected`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_condition_rules.py#L111)

</details>

<details>
<summary>tests/test_event_upgrade.py — 2 named declarations</summary>

- [`test_step2_upgrade_preserves_all_existing_rows`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_event_upgrade.py#L5)
- [`test_failed_event_upgrade_restores_step2`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_event_upgrade.py#L20)

</details>

<details>
<summary>tests/test_foundation.py — 8 named declarations</summary>

- [`test_organization_auth_permissions_version_and_retry`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L22)
- [`test_partial_admin_cannot_change_company_profile`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L38)
- [`test_area_system_and_equipment_lifecycle_preserves_identity`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L50)
- [`test_hierarchy_boundaries_roles_and_csrf`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L72)
- [`test_labels_reject_invalid_values`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L92)
- [`test_duplicate_codes_and_database_cross_site_integrity`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L97)
- [`test_upgrade_0008_preserves_rows_repeats_and_matches_metadata`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L110)
- [`test_site_creation_is_versioned_and_grants_creator_only`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_foundation.py#L126)

</details>

<details>
<summary>tests/test_gateways.py — 9 named declarations</summary>

- [`test_asset_scoped_credential_sends_without_browser_session_and_stores_no_secret`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L41)
- [`test_rotation_and_revocation_invalidate_old_credentials_and_keep_event_dedup`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L65)
- [`test_scope_and_batch_atomicity_fail_without_metrics_or_event_writes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L80)
- [`test_expiry_role_and_issuer_site_loss_block_gateway`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L95)
- [`test_management_requires_admin_csrf_and_site_scope`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L112)
- [`test_invalid_credentials_and_revoked_receipt_replays_fail`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L126)
- [`test_gateway_ingest_rollback_includes_metrics_and_audit`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L135)
- [`test_sender_validates_transport_without_transmitting_credential`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L148)
- [`test_revision7_to8_preserves_existing_rows_and_creates_no_credentials`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_gateways.py#L157)

</details>

<details>
<summary>tests/test_inbox_investigations.py — 4 named declarations</summary>

- [`test_inbox_tracks_live_investigation_review_approval_expiry_and_planning`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_inbox_investigations.py#L21)
- [`test_inbox_investigation_filters_are_applied_before_cursor_pagination`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_inbox_investigations.py#L67)
- [`test_inbox_inconsistent_link_does_not_expose_other_equipment_investigation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_inbox_investigations.py#L87)
- [`test_inbox_investigation_scope_combined_filters_and_read_only_behavior`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_inbox_investigations.py#L100)

</details>

<details>
<summary>tests/test_live_rules.py — 6 named declarations</summary>

- [`test_activation_new_samples_persistence_hysteresis_duplicates_and_pause`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py#L64)
- [`test_exact_revision_is_pinned_and_new_revision_needs_activation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py#L90)
- [`test_quality_and_gaps_interrupt_match_and_restart_persistence`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py#L111)
- [`test_control_requires_admin_confirmation_csrf_and_current_site`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py#L121)
- [`test_out_of_order_history_is_not_replayed_and_transaction_rollback_discards_match`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py#L134)
- [`test_first_simulated_snapshot_is_evaluated_and_pause_closes_match`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_live_rules.py#L146)

</details>

<details>
<summary>tests/test_maintenance_windows.py — 7 named declarations</summary>

- [`test_window_create_revision_idempotency_and_audit`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L32)
- [`test_window_drafts_do_not_suppress_snapshots_or_change_existing_work`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L52)
- [`test_window_validation_rejects_invalid_content`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L70)
- [`test_window_roles_site_isolation_csrf_and_immutable_equipment`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L76)
- [`test_window_history_pagination_preserves_all_revisions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L100)
- [`test_window_create_bound_prevents_unlimited_drafts`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L114)
- [`test_window_upgrade_from_0016_preserves_existing_rows_and_repeats`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_maintenance_windows.py#L127)

</details>

<details>
<summary>tests/test_match_investigations.py — 6 named declarations</summary>

- [`test_match_investigation_pins_evidence_duplicate_protection_and_preserves_review_state`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py#L17)
- [`test_match_investigation_rejects_unusable_current_snapshot_without_partial_writes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py#L57)
- [`test_match_investigation_keeps_independent_approval_and_captured_origin_on_edits`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py#L73)
- [`test_match_investigation_permissions_csrf_canonical_scope_and_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py#L95)
- [`test_match_investigation_rejects_inconsistent_link_without_exposing_other_equipment`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py#L121)
- [`test_concurrent_match_investigation_requests_create_one_record`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_match_investigations.py#L133)

</details>

<details>
<summary>tests/test_notification_plans.py — 8 named declarations</summary>

- [`test_plan_save_revisions_idempotency_and_audit`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L30)
- [`test_plan_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L46)
- [`test_preview_is_readonly_historical_and_never_exposes_addresses`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L52)
- [`test_recipient_revocation_is_rechecked_and_history_retained`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L67)
- [`test_site_role_csrf_and_missing_match_guards`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L82)
- [`test_old_rule_binding_and_different_match_cannot_be_mixed`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L104)
- [`test_plan_history_pagination_and_literal_recipient_search`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L118)
- [`test_real_address_indicator_never_returns_address`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_plans.py#L130)

</details>

<details>
<summary>tests/test_notification_rehearsals.py — 9 named declarations</summary>

- [`test_enqueue_deduplication_and_success_receipt`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L33)
- [`test_retry_delays_early_retry_and_exhaustion`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L49)
- [`test_terminal_outcomes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L62)
- [`test_changed_source_blocks_instead_of_attempting`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L69)
- [`test_cancellation_during_retry_wait_is_allowed_without_waiting`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L90)
- [`test_enqueue_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L97)
- [`test_requires_current_approval_and_own_exact_match`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L103)
- [`test_access_scope_csrf_and_no_mail_or_operational_changes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L113)
- [`test_stable_pagination_with_tied_creation_times_and_foreign_cursor`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_rehearsals.py#L135)

</details>

<details>
<summary>tests/test_notification_reviews.py — 8 named declarations</summary>

- [`test_independent_decision_idempotency_history_and_new_plan_revision`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L22)
- [`test_admin_cannot_review_own_revision`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L45)
- [`test_review_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L53)
- [`test_current_eligibility_separate_from_historical_planning_decision`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L59)
- [`test_rule_head_change_blocks_approval_but_allows_rejection_of_exact_plan`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L74)
- [`test_review_access_csrf_site_and_no_plan`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L85)
- [`test_planning_review_does_not_enable_delivery_or_change_operations`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L103)
- [`test_review_history_pagination`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_notification_reviews.py#L113)

</details>

<details>
<summary>tests/test_originals.py — 10 named declarations</summary>

- [`test_new_upload_retains_exact_bytes_and_returns_scoped_attachment`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L35)
- [`test_original_access_requires_session_and_canonical_site_membership`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L57)
- [`test_idempotency_covers_filename_and_prevents_duplicate_originals`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L66)
- [`test_legacy_document_does_not_fabricate_an_original`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L74)
- [`test_filename_paths_and_non_ascii_are_attachment_safe`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L84)
- [`test_failed_upload_does_not_commit_metadata_or_original`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L94)
- [`test_download_and_recovery_reject_changed_original_bytes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L108)
- [`test_recovery_verifies_originals_and_old_format_one_manifests`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L121)
- [`test_original_database_constraints`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L139)
- [`test_revision6_to7_preserves_documents_and_marks_legacy_missing`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_originals.py#L150)

</details>

<details>
<summary>tests/test_password_change.py — 6 named declarations</summary>

- [`test_change_requires_authentication`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py#L36)
- [`test_change_requires_csrf`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py#L40)
- [`test_rejected_changes_preserve_password_and_session`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py#L54)
- [`test_change_revokes_sessions_removes_demo_access_and_keeps_other_accounts`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py#L63)
- [`test_password_attempts_are_limited`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py#L93)
- [`test_cannot_restore_shared_demo_password_or_reuse_current`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_password_change.py#L100)

</details>

<details>
<summary>tests/test_projections.py — 10 named declarations</summary>

- [`test_projection_reaches_analytics_and_retains_source_events`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L42)
- [`test_ineligible_frames_never_write_snapshots`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L60)
- [`test_uses_oldest_time_without_interpolation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L75)
- [`test_latest_bad_event_is_not_silently_replaced_by_older_good`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L83)
- [`test_preview_changes_when_new_event_configuration_or_snapshot_arrives`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L90)
- [`test_idempotent_commit_only_creates_one_snapshot`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L103)
- [`test_permissions_site_scope_and_csrf`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L112)
- [`test_failure_rolls_back_snapshot_provenance_and_asset_version`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L128)
- [`test_invalid_stored_conversion_blocks_publication`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L144)
- [`test_revision4_to5_preserves_all_existing_records`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_projections.py#L153)

</details>

<details>
<summary>tests/test_quarantine.py — 10 named declarations</summary>

- [`test_rejected_payload_is_preserved_deduplicated_and_replayed`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L37)
- [`test_valid_intake_uses_normal_event_deduplication`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L62)
- [`test_rejection_reasons_are_retained_without_sensor_events`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L77)
- [`test_dismiss_keeps_evidence_and_is_idempotent`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L84)
- [`test_invalid_correction_preserves_pending_state`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L94)
- [`test_intake_limits_binding_and_unsafe_json`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L103)
- [`test_roles_csrf_site_scope_and_replay_scope`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L114)
- [`test_resolution_rollback_includes_event_status_and_audit`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L134)
- [`test_database_constraints_protect_resolution`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L146)
- [`test_revision5_to6_preserves_existing_tables`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_quarantine.py#L155)

</details>

<details>
<summary>tests/test_recovery.py — 11 named declarations</summary>

- [`test_full_recovery_preserves_source_and_checks_every_table`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L30)
- [`test_checksum_detects_changed_backup_before_restoration`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L48)
- [`test_untrusted_or_inconsistent_manifest_cannot_direct_restoration`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L57)
- [`test_existing_destination_and_invalid_run_ids_never_overwrite_live_data`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L71)
- [`test_failure_is_reported_without_replacing_source`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L82)
- [`test_broken_foreign_keys_fail_verification`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L90)
- [`test_copy_time_budget_and_corruption_fail_closed`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L97)
- [`test_reads_committed_wal_data`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L106)
- [`test_admin_route_idempotency_evidence_and_supported_engine`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L124)
- [`test_recovery_requires_admin_all_sites_and_csrf`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L142)
- [`test_recovery_rejects_caller_paths_and_concurrent_checks`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_recovery.py#L157)

</details>

<details>
<summary>tests/test_rehearsal_exports.py — 6 named declarations</summary>

- [`test_reports_preserve_whole_history_without_mutation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py#L18)
- [`test_stale_record_download_is_rejected_and_validation_is_read_only`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py#L51)
- [`test_both_formats_enforce_role_site_and_rule_ownership`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py#L62)
- [`test_historical_sources_remain_saved_while_current_checks_change`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py#L79)
- [`test_html_escapes_names_notes_checks_and_unicode`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py#L93)
- [`test_incomplete_history_is_not_claimed_complete`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rehearsal_exports.py#L105)

</details>

<details>
<summary>tests/test_reliability.py — 12 named declarations</summary>

- [`test_lab_authentication_and_query_bounds`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L33)
- [`test_triage_components_and_quality_window`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L43)
- [`test_unknown_condition_is_data_review_not_healthy`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L73)
- [`test_shared_site_isolation_for_all_lab_routes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L87)
- [`test_comparison_statistics_and_constant_sensor_detection`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L98)
- [`test_scenario_does_not_modify_equipment_or_telemetry`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L113)
- [`test_scenario_saving_is_idempotent_and_audited`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L131)
- [`test_scenario_permissions_csrf_and_input_limits`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L149)
- [`test_csv_escapes_formula_like_asset_names`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L161)
- [`test_comparison_is_bounded_and_excludes_bad_values_from_statistics`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L173)
- [`test_scenario_rejects_bad_baseline_and_still_marks_stale_good_baseline`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L186)
- [`test_baseline_signature_rejects_same_timestamp_value_changes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_reliability.py#L204)

</details>

<details>
<summary>tests/test_review_queue.py — 9 named declarations</summary>

- [`test_browses_beyond_50_without_duplicate_or_missing_equal_time_rows`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L27)
- [`test_first_page_token_supports_previous_and_fixed_new_submission_boundary`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L38)
- [`test_cursors_are_bound_to_filters_and_page_size`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L53)
- [`test_invalid_tampered_expired_and_restarted_cursors_fail_cleanly`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L59)
- [`test_cursor_requires_same_user_and_sensor_and_current_site_access`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L73)
- [`test_search_matches_original_corrected_reason_and_ids_with_status_counts`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L88)
- [`test_search_wildcards_are_literal_and_limits_apply`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L105)
- [`test_status_changes_are_live_without_repeating_page_keys`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L114)
- [`test_queue_metrics_and_search_do_not_leak_other_sensor_rows`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_review_queue.py#L122)

</details>

<details>
<summary>tests/test_rule_assignments.py — 5 named declarations</summary>

- [`test_assignment_reassignment_clear_idempotency_stale_version_and_inbox`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_assignments.py#L20)
- [`test_assignment_eligibility_uses_canonical_memberships_and_flags_lost_access`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_assignments.py#L55)
- [`test_assignment_permissions_validation_csrf_and_search`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_assignments.py#L91)
- [`test_resolved_review_retains_owner_and_rejects_assignment_change`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_assignments.py#L113)
- [`test_assignment_history_is_bounded_and_paginates`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_assignments.py#L125)

</details>

<details>
<summary>tests/test_rule_evidence.py — 4 named declarations</summary>

- [`test_evidence_uses_exact_trigger_reading_and_matched_revision_without_writes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_evidence.py#L10)
- [`test_evidence_role_site_missing_match_and_authentication`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_evidence.py#L40)
- [`test_evidence_rejects_cross_equipment_link_without_disclosing_snapshot`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_evidence.py#L65)
- [`test_evidence_handles_nonfinite_legacy_context_value`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_evidence.py#L81)

</details>

<details>
<summary>tests/test_rule_exports.py — 5 named declarations</summary>

- [`test_export_preserves_exact_trigger_revision_history_and_database`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_exports.py#L16)
- [`test_export_role_site_and_session_checks`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_exports.py#L48)
- [`test_export_bounds_history_and_explicitly_marks_omissions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_exports.py#L71)
- [`test_export_rejects_cross_equipment_evidence`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_exports.py#L87)
- [`test_export_conceals_inconsistent_link_and_handles_nonfinite_context`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_exports.py#L101)

</details>

<details>
<summary>tests/test_rule_reviews.py — 3 named declarations</summary>

- [`test_review_acknowledge_resolve_idempotency_history_and_no_maintenance_change`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_reviews.py#L23)
- [`test_active_match_can_be_acknowledged_but_not_resolved`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_reviews.py#L50)
- [`test_review_role_validation_and_csrf_checks`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_rule_reviews.py#L61)

</details>

<details>
<summary>tests/test_sensor_events.py — 7 named declarations</summary>

- [`test_unit_conversions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L20)
- [`test_conversion_rejects_wrong_dimensions_and_bounds`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L25)
- [`test_traceability_idempotency_and_snapshot_compatibility`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L38)
- [`test_batch_atomicity_duplicates_and_out_of_order`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L58)
- [`test_event_validation_roles_csrf_and_limits`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L73)
- [`test_event_site_boundaries_include_replays`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L90)
- [`test_event_database_constraints`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_events.py#L106)

</details>

<details>
<summary>tests/test_sensor_upgrade.py — 6 named declarations</summary>

- [`test_versioned_legacy_upgrade_preserves_data_backfills_and_repeats`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py#L34)
- [`test_unversioned_existing_installation_is_compared_before_adoption`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py#L50)
- [`test_fresh_database_and_already_created_registry_are_supported`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py#L61)
- [`test_schema_drift_is_rejected_without_migration`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py#L71)
- [`test_failed_upgrade_restores_the_original_database`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py#L83)
- [`test_upgrade_refuses_to_run_while_server_port_is_occupied`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensor_upgrade.py#L96)

</details>

<details>
<summary>tests/test_sensors.py — 6 named declarations</summary>

- [`test_registry_auth_and_site_boundaries`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py#L12)
- [`test_identities_are_stable_and_backfill_preserves_configuration`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py#L38)
- [`test_new_asset_creates_four_mapped_sensors_atomically`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py#L57)
- [`test_configuration_permissions_version_validation_and_audit`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py#L71)
- [`test_quality_and_freshness_are_independent`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py#L94)
- [`test_registry_database_constraints`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sensors.py#L109)

</details>

<details>
<summary>tests/test_site_upgrade.py — 2 named declarations</summary>

- [`test_step1_to_site_ids_preserves_records_and_permissions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_site_upgrade.py#L8)
- [`test_invalid_legacy_membership_restores_original_step1_database`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_site_upgrade.py#L32)

</details>

<details>
<summary>tests/test_sites.py — 6 named declarations</summary>

- [`test_site_directory_authorization_and_stable_ids`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py#L11)
- [`test_admin_display_update_preserves_identity_and_alias`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py#L26)
- [`test_site_mutations_require_role_csrf_and_valid_display`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py#L41)
- [`test_canonical_memberships_override_forged_legacy_json`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py#L53)
- [`test_database_rejects_mismatched_site_identity`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py#L73)
- [`test_admin_cannot_edit_an_unassigned_site`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_sites.py#L81)

</details>

<details>
<summary>tests/test_team.py — 3 named declarations</summary>

- [`test_team_auth_scoping_and_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_team.py#L17)
- [`test_team_lifecycle_revocation_stale_and_disable`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_team.py#L31)
- [`test_self_protection_and_partial_admin`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_team.py#L56)

</details>

<details>
<summary>tests/test_window_control.py — 13 named declarations</summary>

- [`test_activation_cancel_versions_freeze_and_idempotency`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L32)
- [`test_activation_requires_current_approval_and_future_interval`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L48)
- [`test_overlap_and_adjacent_windows_and_equipment_isolation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L59)
- [`test_control_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L72)
- [`test_control_access_csrf_and_site_status`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L78)
- [`test_new_triggers_suppressed_readings_retained_and_expiry_resumes`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L97)
- [`test_preexisting_match_not_hidden_or_resolved_and_normal_clearance`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L116)
- [`test_no_reading_inside_window_resets_persistence`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L128)
- [`test_cancel_ends_suppression_and_no_retrospective_suppression`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L137)
- [`test_delayed_reading_after_expiry_is_not_retrospectively_suppressed`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L145)
- [`test_cancel_before_start_does_not_reset_candidate`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L153)
- [`test_quality_and_other_equipment_remain_independent`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L161)
- [`test_cancellation_restarts_persistence_and_evidence_has_exact_references`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_control.py#L173)

</details>

<details>
<summary>tests/test_window_reviews.py — 6 named declarations</summary>

- [`test_independent_review_idempotency_and_revision_invalidates_decision`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py#L23)
- [`test_author_cannot_review_own_saved_revision`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py#L49)
- [`test_review_validation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py#L58)
- [`test_review_site_role_anonymous_and_csrf`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py#L64)
- [`test_review_pagination`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py#L83)
- [`test_approved_plan_does_not_suppress_rule_evaluation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_window_reviews.py#L97)

</details>

<details>
<summary>tests/test_workflows.py — 24 named declarations</summary>

- [`test_anonymous_data_is_not_exposed`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L54)
- [`test_login_and_logout_revoke_session`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L59)
- [`test_bad_password_rejected`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L66)
- [`test_csrf_token_required_for_mutation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L75)
- [`test_foreign_origin_rejected`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L84)
- [`test_site_isolation_applies_to_assets_and_documents`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L96)
- [`test_asset_create_unknown_health_and_unique_tag`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L109)
- [`test_wrong_role_cannot_register_asset`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L129)
- [`test_telemetry_identity_and_retry_body_are_enforced`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L146)
- [`test_invalid_and_future_readings_are_rejected`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L169)
- [`test_approval_requires_independent_person`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L193)
- [`test_engineer_cannot_approve`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L205)
- [`test_edit_invalidates_approval_and_stale_versions`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L219)
- [`test_unapproved_work_order_is_blocked`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L239)
- [`test_unknown_cmms_result_reconciles_without_duplicate`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L252)
- [`test_completion_requires_actual_findings_and_state`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L289)
- [`test_document_upload_and_authorized_retrieval`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L330)
- [`test_unsupported_upload_and_no_evidence_abstention`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L352)
- [`test_preferences_are_per_account`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L365)
- [`test_health_model_and_csv_are_real_responses`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L378)
- [`test_revision_preserves_history_and_updates_creator`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L387)
- [`test_bad_quality_reading_does_not_appear_healthy`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L418)
- [`test_built_interface_and_api_docs_are_served`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L445)
- [`test_demo_step_initializes_a_new_asset`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests/test_workflows.py#L459)

</details>

<details>
<summary>tests-ui/api-validation.test.ts — 3 named declarations</summary>

- [`password validation errors retain actionable field guidance`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/api-validation.test.ts#L5)
- [`API exceptions expose password validation without request values`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/api-validation.test.ts#L11)
- [`existing string errors and unexpected response shapes remain readable`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/api-validation.test.ts#L23)

</details>

<details>
<summary>tests-ui/conditionMatchRoute.test.ts — 2 named declarations</summary>

- [`condition links retain one exact match across bookmarking and uppercase input`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionMatchRoute.test.ts#L6)
- [`malformed condition links and unrelated routes never select a match`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionMatchRoute.test.ts#L11)

</details>

<details>
<summary>tests-ui/conditionReviewReport.test.ts — 4 named declarations</summary>

- [`printable report preserves identity, units, zero/null distinctions and GST without mutating the source`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionReviewReport.test.ts#L18)
- [`printable report treats notes, names, titles and exclusions as text and contains no active or remote content`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionReviewReport.test.ts#L24)
- [`omitted history and expired approvals remain explicit; unavailable investigation identity stays hidden`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionReviewReport.test.ts#L35)
- [`mismatched records and incomplete or misleading history metadata cannot produce a report`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/conditionReviewReport.test.ts#L47)

</details>

<details>
<summary>tests-ui/investigationRoute.test.ts — 2 named declarations</summary>

- [`investigation links preserve an explicit record identity`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/investigationRoute.test.ts#L5)
- [`unrelated routes, malformed identifiers and extra path or query content do not open a record`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/investigationRoute.test.ts#L10)

</details>

<details>
<summary>tests-ui/investigationStatus.test.ts — 2 named declarations</summary>

- [`approval summaries distinguish current approval from expiry or invalidation`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/investigationStatus.test.ts#L5)
- [`workflow summaries distinguish planning from dispatch and return-for-revision from resolution`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/investigationStatus.test.ts#L11)

</details>

<details>
<summary>tests-ui/maintenanceWindowTime.test.ts — 2 named declarations</summary>

- [`maintenance times use explicit GST independently of the browser timezone`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/maintenanceWindowTime.test.ts#L4)
- [`invalid calendar dates, missing values and out-of-range intervals cannot be submitted`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/maintenanceWindowTime.test.ts#L8)

</details>

<details>
<summary>tests-ui/workflows.test.ts — 5 named declarations</summary>

- [`freshness window closes at the earliest configured channel limit`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/workflows.test.ts#L18)
- [`missing readings, missing configuration and server rejection cannot be published`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/workflows.test.ts#L32)
- [`timer and source labels remain clear without hiding original IDs`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/workflows.test.ts#L54)
- [`gateway sample uses scoped identities, unique messages and one observed time`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/workflows.test.ts#L66)
- [`sample builder rejects changed units, duplicate channels and bad clocks`](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/workflows.test.ts#L82)

</details>

### Historical automated reports and results

Copied `.txt` and `.json` files contain testing evidence only. Local paths and unnecessary account/record identifiers were removed or replaced. JSON marked “selected fields” is an excerpt, not a byte-for-byte original. No databases, keys, configuration, installer code or application source were copied.

| Historical record | Observed result | Evidence and limits |
| --- | --- | --- |
| 30 November 2026 local full suite; recorded publication revision `a15ec8d` | **374 passed, 2 warnings**, 303.89 seconds; exit 0 | [Backend output](evidence/backend-tests-2026-11-30.txt) · [Verification excerpt](evidence/local-results-2026-11-30.json). Warnings: Starlette/httpx deprecation and pytest cache write permission. A test-fixture cleanup issue was corrected before this passing full rerun; the first attempt is not represented as successful. |
| 30 November 2026 local focused suite | **30 passed** | [Verification excerpt](evidence/local-results-2026-11-30.json). Rehearsal/report checks overlap the 374 cases. |
| 30 November 2026 local Node tests and build | **20 passed**, zero failed/skipped; TypeScript/Vite build passed | [Node output](evidence/frontend-tests-2026-11-30.txt) · [Verification excerpt](evidence/local-results-2026-11-30.json). |
| 30 November 2026 hosted CI; revision `a15ec8d` | **Overall failure**; build and 20 Node tests succeeded; backend import failed on missing `qrcode` | [Run](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/actions/runs/46366743727) · [Job summary](evidence/hosted-ci-2026-11-30.json). Backend exit 4; no completed backend suite. Inspected, not rerun or repaired. |
| 30 November 2026 local installer/runtime checks | Repeat install, synthetic MFA-key/record preservation, old-client asset retention and local-edit protection passed. All **46 database tables** compared unchanged; integrity/FKs passed; 20 served JavaScript assets and 30 payload files matched | [Installer output](evidence/installer-checks-2026-11-30.txt) · [Runtime excerpt](evidence/local-results-2026-11-30.json). No real rehearsal, planning decision or maintenance activation was created. This is not off-machine recovery or production RPO/RTO evidence. |
| 27 November 2026 rehearsal increment; revision `9bef9a0` | **362 backend / 20 Node** passed; 52 focused notification cases passed; build passed | [Historical local excerpts](evidence/historical-local-checks-2026-11-26-27.json). Focused cases overlap; not the later 374-case result. |
| 27 November 2026 planning-review increment; revision `9831591` | **344 backend / 20 Node** passed; 34 focused cases passed; build passed | [Historical local excerpts](evidence/historical-local-checks-2026-11-26-27.json). No real planning decision/window activation created. |
| 26 November 2026 captured-evidence increment; revision `b127b7e` | **238 backend / 8 Node** passed; build passed | [Historical local excerpts](evidence/historical-local-checks-2026-11-26-27.json). Older scope/revision. |
| 30 October 2026 original verification | **24 backend** passed; build, clean Python install, dependency check, migration and SQLite backup integrity recorded as pass | [Original verification report](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/verification.json). Its unverified list is historical, not a rejection of later evidence. |
| Undated schema 0003 record | **69 SQLite / 69 PostgreSQL** tests; migration, non-superuser and dump/restore checks recorded as passed | [Step 2 report](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step2-verification.json). No execution date in the JSON; not schema-0022 acceptance. |
| Undated schema 0004 record | **91 SQLite / 91 PostgreSQL** tests; migration/dump/restore recorded as passed | [Step 3 report](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step3-verification.json). No execution date in the JSON. |
| 2 November 2026 schemas 0005 / 0006 | **107 / 125 / 136** cases respectively on both SQLite and isolated PostgreSQL | [Step 4](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step4-verification.json) · [Step 5](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step5-verification.json) · [Step 6](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step6-verification.json). Separate suites, never summed. Browser verification explicitly not performed. |
| 3 November 2026 schemas 0006 / 0007 | **151 / 163** application-suite cases respectively on SQLite and isolated PostgreSQL; SQLite recovery/file-integrity checks recorded | [Step 7](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step7-verification.json) · [Step 8](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step8-verification.json). Recovery action was SQLite-only, not PostgreSQL disaster recovery. |
| Undated schema 0008 record | **172 SQLite / 172 PostgreSQL** tests; logical restore, populated installer and isolated loopback HTTP sender recorded as passed | [Step 9 report](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/phase3-step9-verification.json). Browser acceptance pending; no physical-device/plant validation. No execution date in this JSON. |
| Historical synthetic held-out evaluation; metric JSON has no execution date | Precision **0.885**, recall **1.0**, F1 **0.939**; 400 evaluation samples, 13 false positives and 1,500 training samples | [Recorded evaluation](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/synthetic-model-evaluation.json). Synthetic demonstration only; real-equipment validation explicitly not performed. Not current operational accuracy. |
| 21 November 2026 arithmetic review, source `8c52a8a` | Recomputed metrics and illustrative boundary/unit examples consistent with the recorded inputs | [Arithmetic report](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/case-study/evidence/industrialai-reference-2026-11-21.json). Explicitly not application execution, model retraining or real-equipment validation. |

## Manual checks

Historical browser/operator observations and manually driven harness checks are separate from pytest/Node results. They were not repeated on 1 December. A screenshot supports its visible state, not every assertion in a run.

| Check / historical date | What was checked | Recorded observation / evidence | Replay location or test aid |
| --- | --- | --- | --- |
| Initial desktop/mobile walkthrough — 30 October 2026 | Overview, registry, simulation step, cited knowledge/source viewer, work-order board, audit/settings and 390px layout | [docs/evidence/verification.json](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/verification.json); no full accessibility acceptance claimed | Browser with synthetic disposable data; the record is an observation list, not an executable browser suite |
| Registry/publication walkthrough — 20 November 2026 | Four isolated gateway events, explicit review before publication, duplicate publication disabled and 390×844 layout | [docs/evidence/ui-experience-verification.json](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/evidence/ui-experience-verification.json) records the local walkthrough and its limited scope | Browser with a synthetic isolated fixture |
| Captured match review — 26 November 2026 | Exact matched revision 2; threshold 4.5/clear 4.3 mm/s; 60-second persistence/300-second gap; recorded 7.17 mm/s trigger; paused/resolved history | [Historical excerpts](evidence/historical-local-checks-2026-11-26-27.json). Read-only inspection; no record mutation | Open a permitted exact condition match in a synthetic fixture; screenshot below supports only its visible fields |
| Workspace-attention harness — 26 November 2026 | Empty/error/loading states, six-versus-four count, stale-site response rejection, restricted-role suppression and inbox navigation | [Historical excerpts](evidence/historical-local-checks-2026-11-26-27.json). Installed Engineer observation: zero unreviewed matches and three separate demo episodes; no mutations/messages | [Harness](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/attention-harness.tsx); `pnpm exec vite build --config tests-ui/attention.config.ts` in a disposable checkout. Building alone is not a browser pass |
| Lazy-loading/recovery harness — 26 November 2026 | Pending/failed imports, visible recovery control, healthy-route recovery and reload recovery | [Historical excerpts](evidence/historical-local-checks-2026-11-26-27.json). Isolated harness used no application API/account/database; later installed navigation was read-only | [Harness](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/tool-loading-harness.tsx); `pnpm exec vite build --config tests-ui/tool-loading.config.ts`, followed by manual browser inspection |
| Exact-link browser harness — existing aid; no standalone run result claimed | Bookmark/case/path behavior for exact condition identities | Node routing results are listed above; harness existence does not establish another browser pass | [Harness](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/tests-ui/condition-links-harness.tsx); `pnpm exec vite build --config tests-ui/condition-links.config.ts` |
| Notification planning-review screen — 27 November 2026 | Exact plan/author/rule, pending independent decision, separate eligibility checks, discarded unsaved edits and checkbox alignment | [Historical excerpts](evidence/historical-local-checks-2026-11-26-27.json). Engineer could not submit a decision; no real review created | Read-only synthetic portal inspection |
| Rehearsal screen — 27 November 2026 | Independent-approval gate, empty rehearsal list and unsaved-plan guard | [Historical excerpts](evidence/historical-local-checks-2026-11-26-27.json). Name restored without saving; no rehearsal queued | Read-only inspection; no mailbox-delivery claim |
| Rehearsal-report browser acceptance — 30 November 2026 | Intended visual/download check | **Unavailable**: connection failed before navigation. Automated export checks passed separately; visual/download acceptance remains open | No report-page screenshot captured; unrelated images are not substituted |

### Relevant historical testing screenshots

These two screenshots already exist in the original repository. They are linked at the reviewed revision rather than copying a product gallery. Both show synthetic demonstration data captured **26 November 2026**; neither is evidence of the 30 November report-download page.

**Exact matched-revision evidence.** The visible revision, limits and timing support the recorded identity check. The image alone does not establish the entire persistence sequence, current equipment health or full trigger-reading details.

![Historical condition-match evidence inspection: revision 2, threshold and timing](https://raw.githubusercontent.com/shah-hussain-bangash/IndustrialAI-Sentinel/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/screenshots/condition-match-2026-11.jpg)

[Original screenshot](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/screenshots/condition-match-2026-11.jpg) · [Recorded manual check](evidence/historical-local-checks-2026-11-26-27.json).

**Read-only attention empty state.** The panel visibly distinguishes zero unreviewed saved-rule matches from three separate demonstration episodes. Error/loading and stale-response cases are separate recorded harness observations; they are not proved by this image.

![Historical attention check: zero unreviewed rule matches and three demo episodes](https://raw.githubusercontent.com/shah-hussain-bangash/IndustrialAI-Sentinel/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/screenshots/workspace-attention-2026-11.jpg)

[Original screenshot](https://github.com/shah-hussain-bangash/IndustrialAI-Sentinel/blob/a15ec8def646fd184b75aa414548fe1c2c148e46/docs/screenshots/workspace-attention-2026-11.jpg) · [Recorded manual/harness checks](evidence/historical-local-checks-2026-11-26-27.json).

## Planned tests and open acceptance

**Not run or not established for this revision. These are future test objectives, not passed results or implemented suites.** Older checks do not close these acceptance items.

| Planned / open check | What a future run must verify | Current evidence boundary |
| --- | --- | --- |
| Clean hosted backend dependency reproduction | A fresh supported runner installs all prerequisites and completes test collection/execution | Hosted run failed on missing `qrcode`; no repair or rerun performed here |
| Rehearsal-report browser download/print acceptance | Authenticated downloads, stale/access-error presentation, readable HTML/print layout and private-file handling | 30 November visual check unavailable; backend HTML/export tests are separate |
| Current-schema PostgreSQL and restore acceptance | Schema-0022 migrations, application cases and restored records under a disposable non-superuser database | Recorded PostgreSQL results stop at older schema 0008; acceptance helper remains pinned there |
| Representative real-source/outage acceptance | Approved source identity mapping, loss/buffering/reconnection, sampling/timestamp quality and end-to-end traceability | Synthetic/loopback checks do not establish plant/historian/MQTT/PLC acceptance |
| Real alert routing/delivery/retry/escalation | Authorized destinations, durable processing, provider failures, duplicates and delivered/failed evidence | Rehearsal outcomes are manual simulations; no real mail-delivery acceptance |
| Real operating condition/suppression acceptance | Engineer-agreed thresholds, false/missed conditions, suppression boundaries and independent-review outcomes | Temporal integration/synthetic window tests exist; representative operating acceptance remains open |
| Off-machine recovery, capacity and security acceptance | Separate backup/key handling, restored application startup, declared recovery targets, representative load, retention and security review | Local database checks are not full off-machine recovery, RPO/RTO or production-load guarantees |
| Complete mobile/accessibility/browser coverage | Keyboard/focus/screen-reader behavior, narrow layouts, error/disconnected journeys and supported browser combinations | Historical 390px and isolated harness checks are partial; no full accessibility audit established |
| Real equipment model and maintenance-outcome validation | Agreed labeled operating cases, held-out performance, reconciled failure/downtime measures and independently accepted physical outcomes | Synthetic metrics/arithmetic and local simulator tests do not establish real-equipment predictive or maintenance accuracy |

## Evidence handling

Only this testing document and testing evidence files are added to the collection. The main README links existing **item 9** without reordering projects. Source/test links are pinned for reproducibility. No application code, general project documentation, architecture, database contents, credentials, unrelated images or configuration are copied. Existing testing screenshots remain linked to their original public files.

