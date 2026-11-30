# NAWA verified test results

[NAWA testing inventory](README.md) · [Development projects](../../README.md#development-projects)

This page lists checks with recorded successful outcomes for NAWA. Each result applies to the dated run and environment shown. The public Python demo and the full portal are separate test baselines.

## Full NAWA portal

| Successfully tested | Recorded result | Date and evidence |
| --- | --- | --- |
| Frontend build and backend integration | The TypeScript/Vite build completed and 330 integration tests passed. | 30 Nov 2026 · [Portal build and integration evidence](evidence/README.md#service-desk-and-knowledge-assistant-evidence) |
| Local sign-in, dashboard and bilingual search | Demo sign-in succeeded, all 38 dashboard items appeared, and English and Arabic search returned the expected matches. | 30 Nov 2026 · [Dashboard verification](evidence/README.md#service-desk-and-knowledge-assistant-evidence) |
| Service Desk workflow and Analytics | Status and priority updates, retained activity, conflict handling, first-resolution display, and bilingual backlog counts matched the recorded expectations. The 7-day and 30-day totals matched the linked queues. | 30 Nov 2026 · [Service Desk verification](evidence/README.md#service-desk-and-knowledge-assistant-evidence) |
| Knowledge Assistant and answer reports | English and Arabic retrieval opened the cited source versions. Queries for a missing field abstained. The PostgreSQL rehearsal recorded answer-report outcomes and verified tenant isolation. | 26 and 30 Nov 2026 · [Knowledge Assistant evidence](evidence/README.md#service-desk-and-knowledge-assistant-evidence) |
| Procurement comparison and independent review | Same-currency arithmetic and budget checks matched expected results. A currency mismatch blocked review. A change request, revised comparison and independent approval preserved prior feedback. | 26 Nov 2026 · [Procurement and reviewer results](evidence/README.md#procurement-and-pilot-evidence) |
| Document history and processing recovery | Historical source versions reopened. A replacement for an encrypted synthetic PDF became readable while the prior processing failure stayed in its history. | 26 Nov 2026 · [Document recovery verification](evidence/README.md#evidence-history-and-document-recovery) |
| Dashboard and route accessibility | Recorded keyboard and automated accessibility checks covered English and Arabic dashboard views and 36 initial-render route views. NVDA recorded ten expected announcement steps per language with a silent synthesizer. | 26 Nov 2026 · [Browser, contrast and NVDA evidence](evidence/README.md#bilingual-ui-and-accessibility-evidence) |
| Local Keycloak sign-in and access | The loopback HTTPS rehearsal verified the authorization flow, session protections, a separate analyst/reviewer workflow and logout using synthetic identities. | 26 and 30 Nov 2026 · [Local identity evidence](evidence/README.md#identity-and-staging-evidence) |
| Local workload and alerts | The disposable PostgreSQL workload completed 39 synthetic workflows and 364 HTTP requests with zero recorded failures. The alert rehearsal verified delivery and retry against a controlled receiver. | 26 Nov 2026 · [Performance and monitoring evidence](evidence/README.md#monitoring-and-performance-evidence) |
| Backup, recovery and rollback | Local SQLite and PostgreSQL restore rehearsals reopened evidence and workflow records. The worker resumed queued processing after database recovery. Release rollback retained staged sessions and case/evidence access. | 26 and 30 Nov 2026 · [Recovery and rollback evidence](evidence/README.md#recovery-and-rollback-evidence) |

## Public Python demo

| Successfully tested | Recorded result | Date and evidence |
| --- | --- | --- |
| Unit and integration CI | The hosted CI run recorded 120 successful tests in the general job and two successful PostgreSQL tests in a separate job. | 16 Nov 2026 · [Hosted test run](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) |
| Container smoke | The hosted Docker smoke verified the local dashboard response, sample API and expected quotation total. | 16 Nov 2026 · [Docker smoke run](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038120) |
| English scanned quotation fixtures | Both one-page English synthetic scans returned all six expected fields and the expected VAT outcome. | 27 Nov 2026 · [Historical OCR evaluation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/05-testing-evaluation/SYNTHETIC_SCANNED_QUOTATION_EVALUATION.md) |
