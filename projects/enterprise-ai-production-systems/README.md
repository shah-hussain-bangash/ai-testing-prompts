# ENTERPRISE-AI-PRODUCTION-SYSTEMS — testing inventory

Reviewed 1 December 2026 (Asia/Dubai). [Original project repository](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS). Published source inspected at [13ce3aa](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/tree/13ce3aafe405577c7a840260d72384129f1d3084). The newer local workspace and the separate SupplyPilot project are distinguished below; local-only files and results are not attributed to this published revision. No application tests were rerun for this inventory.

## Automated tests

Commands for the published files run from the original project root with its test dependencies installed. A test being listed means it exists, not that it passed on this revision.

| Test name and type | What it checks | File and command |
| --- | --- | --- |
| Connection and access tests — Node unit and loopback integration | Connection defaults; unsafe URLs and health paths; health response, authentication, redirect, timeout and host/gateway access boundaries. Includes a real local HTTP fixture. | [tests/integration-service.test.mjs](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/tests/integration-service.test.mjs); `npm test` |
| Portal authentication — Node unit | Password verification, configuration failure, signed session validity, allowed origins and login rate limiting. | [tests/portal-auth.test.mjs](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/tests/portal-auth.test.mjs); `node --test tests/portal-auth.test.mjs` |
| OIDC transaction — Node unit | Configuration, transaction integrity, state matching and challenge format using synthetic settings. | [tests/portal-oidc.test.mjs](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/tests/portal-oidc.test.mjs); `node --test tests/portal-oidc.test.mjs` |
| Platform simulator — Node unit | Sample access decisions, release threshold, uncertain dispatch/reconciliation, cancellation and routing budget. This is simulator behavior. | [tests/platform-studio.test.mjs](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/tests/platform-studio.test.mjs); `node --test tests/platform-studio.test.mjs` |
| Built application connection smoke — HTTP fixture integration | Homepage, health and connection responses, unauthorized and redirect states, credential non-forwarding, method and host restrictions. Starts controlled local fixtures, not business services. | [tests/production-smoke.mjs](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/tests/production-smoke.mjs); `npm run build`, then `npm run test:http` |
| Sign-in HTTP smoke — HTTP integration | Synthetic sign-in, private access, invalid credentials/origins, session expiration and logout. Its assertions contain fixed UI text and must be interpreted against that exact source. | [tests/sign-in-http.mjs](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/tests/sign-in-http.mjs); `npm run build`, then `node tests/sign-in-http.mjs` |
| Type and primary tests — static and Node | Type generation and TypeScript checking, followed by the package's configured test script. | [package.json](https://github.com/shah-hussain-bangash/ENTERPRISE-AI-PRODUCTION-SYSTEMS/blob/13ce3aafe405577c7a840260d72384129f1d3084/package.json); `npm run check` |

### Newer local-only checks

The following were observed in a separate, newer local workspace; they were not found in the published snapshot above. Local paths are relative to that workspace and are not links to files claimed to exist in the published repository.

| Test name and type | What it checks | Location and command |
| --- | --- | --- |
| Synthetic evidence reference — Node unit | Synthetic source reference validation, fixture hash and comparison with a simulated receipt. A receipt comparison is not itself a transfer. | `tests/synthetic-evidence-reference.test.mjs`; `node --test tests/synthetic-evidence-reference.test.mjs` |
| Nawa-to-SupplyPilot isolated handoff — integration | Reads a synthetic Nawa source and tests intake, authorization, duplicate handling and simulator recovery with a temporary SupplyPilot database. Requires the local Nawa demo and separately installed SupplyPilot dependencies; not a production integration test. | `scripts/test-isolated-handoff.py`; run with the configured SupplyPilot Python environment and local demo prerequisites. |
| Synthetic handoff demonstration — fixture check | Checks a synthetic source reference, hash and simulated receipt; does not contact applications or transfer a document. | `scripts/demo-synthetic-handoff.mjs`; `npm run handoff:demo` in the newer workspace |

## Manual checks

- **Historical, 26 November 2026:** the local synthetic handoff was run with `scripts/local_demo_handoff.py --upload`. Its reported result was `uploaded_review_required`; the supplied source and destination receipt hashes matched. A later browser inspection showed the imported file and a synthetic requirement draft. The draft was corrected to remove unrelated preset pipe specifications and remained in draft status. Its required date was a demo value, not extracted from the source. No live ERP or purchase action was established by this check.
- **Historical, 27 November 2026:** in the local SupplyPilot buyer workspace, submitting an empty quotation displayed a missing-details error; submitting the RFQ review form without a reason displayed an error. The synthetic requirement remained draft at the time of observation. These checks apply to that local frontend, not to the published Zenith revision.

## Historical results and reports

- **26 November 2026, newer local Zenith workspace:** `npm run check` was reported to have passed 18 tests. The local package at that time included both connection and synthetic-reference suites. This is not a result for published revision 13ce3aa.
- **26 November 2026, separate local SupplyPilot backend:** 65 tests passed in the local test environment before a subsequent additional evidence-per-line test was added. A later targeted run reported two draft-correction/evidence tests passed. These results concern SupplyPilot, not Zenith's published Node suite.
- The local testing record `docs/NAWA_SUPPLYPILOT_HANDOFF.md` describes the synthetic upload, isolated checks and limitations; it is in the newer local workspace and is not represented as a published source link.
- No relevant testing screenshot or standalone report in the reviewed published Zenith repository was identified for inclusion. No screenshot pass is inferred.

## Planned tests — not completed

- Verify the updated per-line evidence review behavior in the browser after sign-in.
- Test simultaneous duplicate submissions and atomic idempotency for the cross-application handoff.
- Test authenticated cross-application identity and tenant mapping, and durable provenance.
- Exercise recovery and reconciliation with an approved, isolated integration environment and independently recorded outcomes. A simulated ERP result does not establish a live ERP result.
