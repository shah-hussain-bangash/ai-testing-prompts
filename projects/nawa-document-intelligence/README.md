# NAWA Document Intelligence testing inventory

[Public project portfolio](https://github.com/shah-hussain-bangash/nawa-document-intelligence-portfolio) · [Live demo](https://nawa-document-intelligence-demo.onrender.com/)

[Public preview acceptance and reproduction steps](public-preview-acceptance.md) · [38-item dashboard capability review](dashboard-capability-review.md)

The application source repository is private. Pinned source, CI, and report links that point to it require repository access. Historical revision references are preserved.


Reviewed on **30 November 2026**; public evidence rechecked on **1 December 2026**. The original inventory covers implemented tests and checks in two NAWA codebases. It inspected source, configuration and existing evidence. The dated supplement records the later reference rerun separately.

- **Python quotation demo** at [default-branch revision `bd59270`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/tree/bd59270b264e12eb2547a106fef5eb15af70269e). Run its commands in an authorized checkout.
- **Full NAWA portal** at local release **v0.6.6**, including follow-up changes through 30 November. The local source had no Git metadata. The published [portal snapshot `6ab697b`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/tree/6ab697bf155ee9ef61deae7cecf81382718c846e/portal) is older and lives under `portal/` at that revision. A linked portal source path identifies a file available in that snapshot. Plain paths describe files in the newer local source. Replaying the newer checks requires that local release source.

Each existing test suite or check has one folder. A suite keeps its original individual test cases together. [Historical evidence](evidence/README.md) summarizes local reports without publishing private paths, identities, configuration or raw diagnostics.

## Browse the tests

| Group | Existing suites and checks |
| --- | ---: |
| [Python demo](automated/python-demo/README.md) | 17 |
| [Portal CI and build checks](automated/portal-ci/README.md) | 3 |
| [Portal pytest suites](automated/portal-pytest/README.md) | 39 |
| [Portal browser journeys](automated/browser-journeys/README.md) | 12 |
| [Portal browser and accessibility audits](automated/browser-audits/README.md) | 20 |
| [Portal evaluation and operational rehearsals](automated/portal-rehearsals/README.md) | 17 |
| [Documented manual checks](manual/README.md) | 5 |

[Shared setup](setup.md) · [Historical evidence](evidence/README.md) · [Planned acceptance](planned/README.md)

The inventory contains **113** documented suites and checks. The planned acceptance page lists pending work separately.

## Later published test evidence

[Additional local synthetic browser, identity, quotation and recovery checks](evidence/README.md#additional-published-synthetic-checks--30-november1-december-2026) were published after the original inventory. They are recorded separately from the 113-suite count above. The linked timed review study remains planned.

## Portal v0.6.6 reference verification — 1 December 2026

This dated supplement covers the published portal at [`b461012`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/commit/b461012d556b52504f212a1a750b2e2e8929836e), derived from `6ab697b`. The 113-item inventory above retains its original scope. The [reproduction and fixture setup](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/PORTFOLIO-REFERENCE.md), [dated results and Chromium report screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/PORTFOLIO-VERIFICATION-20261201.md) and [hosted workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/46612991723) describe separate execution scopes.

| Implemented check | Method and observed result |
| --- | --- |
| Locked Python integration suites | `python -m pytest -q -rs --tb=short`. Windows recorded **234 passed and 4 skipped** with optional OCR tooling unavailable. The Linux OCR image recorded **237 passed and 1 skipped** for a Windows-only test. The mixed-PDF test now creates its own text and blank pages. |
| Public Compose HTTP journey | Run the [synthetic rehearsal](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/b461012d556b52504f212a1a750b2e2e8929836e/portal/scripts/rehearse_quotation.py) against a disposable local stack. Verified bilingual intake and page-backed extraction, reviewer independence, decimal comparison, stale source and decision rejection, new-session persistence and pinned originals. Negative results assert HTTP status by case. |
| Restore and network recovery | Follow the [recovery runbook](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/RECOVERY-REHEARSAL.md). Dated local results verified recovery after API/worker restart, after changing the API address, and after restoring PostgreSQL plus original evidence into another stack. The hosted job runs the restart scenario. |
| Build and schema | Frontend build, local image builds and a fresh SQLite migration succeeded. PostgreSQL was bootstrapped by Compose. Hosted CI completed successfully for the reference pull request. |

**Repeatable testing prompts**

1. **Source grounding.** For each labeled English or Arabic quotation fixture, return normalized fields, the page and the exact supporting phrase. Fail the check if a value lacks evidence or the original hash changes. Compare extracted and reviewed values before comparing totals.
2. **Authorization and staleness.** Repeat an analyst's valid action as an unauthorized tenant or reviewer where applicable. Confirm the observed HTTP result. Change a source or case revision and submit the stale revision. Verify that no invalid approval or replacement was accepted.
3. **Persistence.** After restart or restore, sign in through a fresh reviewer session and compare the report's recorded revision and the downloaded source hashes to the receipt. Use a fixture withdrawn before backup to verify it remains inaccessible.

These are evaluation instructions for tests already implemented in the stated scope. The report screenshot is supplemental browser evidence. The reference run uses synthetic text and demo identities. Historical IdP evidence and a future scanned-document browser workflow retain separate scope. [Desktop test results](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/102f1ab2a67eb818044829b33d439a71cf6f23f2/desktop/VALIDATION.md) are historical Windows WPF and dedicated-backend evidence.

## Scanned quotation and worker follow-up — 1 December 2026

The [dated synthetic evaluation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/492fd18f5e51d40290f2d65db38ebec2924b6bd5/portal/SCANNED-AND-OPERATIONS-20261201.md) separates portal `b461012`, the follow-up implementation [`157e1d4`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/commit/157e1d465299eab03db5e98e6cfafeb1b37d0e58), and the earlier historical identity runs. The same scan harness ran with demo sessions and three HTTPS Keycloak accounts. English matched **6/6** fields, Arabic **4/6**. Neither returned an incorrect value. The Arabic draft abstained on tax and validity date, both recorded as analyst corrections from the original. A mixed PDF containing a blank page prevented draft generation and malformed PDF bytes were rejected at intake. Both report hashes matched the originals after source replacement. Per-fixture times and reproduction commands are in the dated evaluation.

The worker-only Compose run exercised **4 passing targeted worker tests**, a queued upload while the worker was stopped, recovery with the same original bytes, and a compatible rollback with the schema unchanged. The [previous storage-restore report](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/7da11e21fc778430e557db4fb3fc0a0c5d5d0194/portal/PORTFOLIO-VERIFICATION-20261201.md) retains its own scope. The new identity run checked API actions and HTML report generation. Full browser UI coverage and company SSO remain separate.

## Repeated scan layouts and browser verification — 1 December 2026

The [layout benchmark and browser recipe](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/907c5731401e301b3efefb4c2b266216ae23ad5d/portal/SCAN-LAYOUT-BENCHMARK-20261201.md) adds 12 synthetic trials across four fixture types. Rotation and fading left all six English fields exact per trial. The faded Arabic scan left three fields blank per trial and the unlabelled table supplied no unsupported values. Chrome completed the synthetic UI workflow through independent approval and verified both printed hashes after source replacement. This browser run used demo identities. The earlier Keycloak API result retains its own scope.
