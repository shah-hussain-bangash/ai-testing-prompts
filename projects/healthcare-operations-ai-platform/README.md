# Healthcare Operations AI Platform — testing inventory

Reviewed **1 December 2026**. Original project: [Healthcare Operations AI Platform](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform). The source repository is private; its source and Actions links below require authorized access. The inventory is pinned to [`1049851`](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/tree/10498513741599b7e6f7c7f448e35e2dc985fe31) on `main`. No tests were rerun for this inventory.

## Automated tests

The committed [`test/`](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/tree/10498513741599b7e6f7c7f448e35e2dc985fe31/test) directory contains two Node.js test files with 11 statically named top-level tests. This is a declaration count, not a count of assertions, subcases or passing results.

### Identity and integration

[`test/identity.test.js`](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/test/identity.test.js)

| Test name | Type | What it verifies |
| --- | --- | --- |
| `production OIDC, provisioning, revocation, and consent-gated FHIR exchange` | Integration/security | Exercises identity, provisioning, revocation and consent-gated exchange using synthetic local HTTPS services and a temporary database. It is not a live-provider verification. |

### Workflow and boundary checks

[`test/workflows.test.js`](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/test/workflows.test.js)

| Test name | Type | What it verifies |
| --- | --- | --- |
| `referral lifecycle, tenancy, role restrictions, export and audit` | API/integration/security | Checks the synthetic referral workflow, tenant and role boundaries, export and audit. |
| `approved referrals can book, reschedule, cancel and fill recovered slots through the waitlist` | API/integration | Checks scheduling and waitlist transitions for approved referrals. |
| `referral threads persist messages and restrict access to the patient and facility care team` | API/access control | Checks persistence and access restrictions on referral messages. |
| `facility service settings scope discovery and prevent only new submissions when paused` | API/integration | Checks service discovery and paused intake behavior. |
| `patient inbox scopes events and follows reminder preferences and appointment changes` | API/integration | Checks patient-scoped events and reminder/appointment changes. |
| `legacy audit rows remain readable after the service directory migration` | Database regression | Checks older audit rows after the directory migration. |
| `demo database cannot be opened in production mode` | Configuration/security | Checks separation between demo data and production-mode startup. |
| `capability inventory preserves all 490 numbered entries` | Data integrity | Checks the numbered inventory remains intact. |
| `sign-in and portal photo assets are served as WebP` | HTTP/content type | Checks image responses; no image files are copied into this inventory. |
| `the capability source PDF is available to signed-in staff` | Authorization/HTTP | Checks the relevant staff-access response. |

### Commands and prerequisites

Run from the original project root at the pinned revision with Node.js 24 and OpenSSL available. Tests use synthetic fixtures, loopback services and temporary or in-memory databases. See the pinned [package scripts](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/package.json), [identity test](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/test/identity.test.js) and [CI workflow](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/.github/workflows/ci.yml).

```sh
npm ci --ignore-scripts
npm test
node --test test/identity.test.js
node --test test/workflows.test.js
```

The CI workflow also checks the generated catalog against the committed file using Poppler, builds a Docker image and runs a container health/startup check under the image's runtime user. These checks are separate from browser, production deployment and external-provider acceptance.

## Manual checks

The project README documents a **synthetic demo walkthrough** of role-based referral, scheduling and review actions. It is a procedure, not a recorded pass: follow the [demo instructions](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/README.md#run-the-demo) in an isolated environment and record the revision, roles, result and evidence if performed. No manual check was performed during this inventory.

## Historical reports and results

| Date and revision | Recorded outcome | Evidence and limit |
| --- | --- | --- |
| **1 December 2026** · `1049851` | The hosted `Validate healthcare portal` run completed successfully. Job metadata records successful `npm test`, catalog consistency, Docker build and container startup/health steps. | [GitHub Actions run 46586993945](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/actions/runs/46586993945) (private; access required). The metadata was inspected; no individual test count is asserted. No uploaded artifact was listed for that run. |

No committed testing report or relevant test screenshot was identified in the reviewed tree. Product images are not included as test evidence. The run above is historical and does not establish current live identity, healthcare receiver or production acceptance.

## Planned tests / acceptance — not recorded as passed

The [project README](https://github.com/shah-hussain-bangash/Healthcare-Operations-AI-Platform/blob/10498513741599b7e6f7c7f448e35e2dc985fe31/README.md) calls for organization-specific identity configuration, healthcare privacy and security review, clinical workflow sign-off, backup-restore testing and recipient-specific FHIR validation before use with live patient data. These remain separate from the synthetic automated checks. Record results only after an authorized run in an identified environment.
