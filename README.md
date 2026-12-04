# AI Testing Prompts

This repository preserves historical test plans and verification records. Continue prompt design and evaluation work in [Prompt Engineering](https://github.com/shah-hussain-bangash/Prompt-Engineering). Existing CI receipts and evidence links below remain available.

## Verified test evidence

| Project | What the evidence covers | Result and source |
| --- | --- | --- |
| [NAWA Document Intelligence](projects/nawa-document-intelligence/README.md) | Public Python demo tests and a separate record of local bilingual portal checks | Both hosted demo jobs succeeded. The local portal record reports 330 integration tests passed in its November 30 run. [Demo CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) · [Portal evidence](projects/nawa-document-intelligence/verified-tests.md) · [Authenticated recovery and verification rerun](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/5221349eaac2648f0b74fbb1b93bef1f188c39cb/docs/07-case-study/AUTHENTICATED_PORTAL_RECOVERY_REHEARSAL.md) |
| [FinAgent Enterprise](projects/finagent-enterprise/README.md) | Synthetic AML workspace checks across the web, security, quality, integration, and image jobs | All five jobs succeeded on the tested revision. [Hosted CI](https://github.com/shah-hussain-bangash/finagent-enterprise/actions/runs/44917079385) |
| [NEXUS AI Control](projects/nexus-ai-control/README.md) | Backend Python 3.12/3.14, frontend Node 22/24, PostgreSQL, Windows, Chromium, OPA, Compose and image checks | 1 December 2026: all ten jobs passed on merged revision `91a0bc1`; optional-fixture skips remain documented. [Final CI](https://github.com/shah-hussain-bangash/nexus-ai-control/actions/runs/46647354480) · [Integration receipt](projects/nexus-ai-control/evidence/integration-review-2026-12-01.json) |
| [Aviation Intelligence Nexus](projects/aviation-intelligence-nexus/README.md) | Prespecified flight-delay model evaluation on 597,574 eligible May 2025 arrivals | ROC-AUC 0.6506 and 4.53% lower log loss than the constant training-prior baseline. At the demo threshold, precision was 30.22% and recall 74.21%. The research gate passed. Operational approval remains open. [Protocol and results](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/07157fec1fb2c27b8e7a6c98699a5ee80e743113/docs/DELAY_V2.md) · [Run report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/07157fec1fb2c27b8e7a6c98699a5ee80e743113/docs/reports/Delay_v2.json) |
| [DataNexus AI Enterprise](projects/datanexus-ai-enterprise/README.md) | Local January 2024 taxi snapshot and Power BI reporting integrity | The published snapshot records **9/9** local checks passed. **2,964,624** source rows reconcile to **2,926,996** accepted plus **37,628** quarantined. Excluding **17** out-of-month accepted rows leaves **2,926,979** for January. Production control approvals are tracked separately. [Reconciliation and report evidence](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/360021d7ce2ddcfd4b49faad75b2bf09e066858c/README.md#power-bi-data-analysis-report) · [Refresh instructions](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/360021d7ce2ddcfd4b49faad75b2bf09e066858c/dashboards/powerbi/README.md) |

For each project, record the test objective, environment, source revision, expected and observed outcomes, date, and evidence link. Mark prompts as proposed until a run is recorded. Use synthetic examples and publish only evidence cleared for public sharing. Report each result at the scope of its run.

The development list below tracks the full scope. A project can be in scope while its test evidence is still being collected.

## Development projects

The following 14 development repositories are the project scope for this testing prompt collection. They include applications, automation workflows, website portfolios, and practical hardware engineering projects at different stages of development.

[AI test types checklist](docs/ai-test-types.md) covers the test types to consider during development. Project inventory links identify checks already implemented in that project.

1. [finagent-enterprise](projects/finagent-enterprise/README.md)
2. [nawa-document-intelligence](projects/nawa-document-intelligence/README.md) · [Verified test results](projects/nawa-document-intelligence/verified-tests.md)
3. [nexus-ai-control](projects/nexus-ai-control/README.md)
4. [aviation-intelligence-nexus](projects/aviation-intelligence-nexus/README.md) · [Evaluation report](https://github.com/shah-hussain-bangash/aviation-intelligence-nexus/blob/07157fec1fb2c27b8e7a6c98699a5ee80e743113/docs/reports/Delay_v2.json) · [Testing inventory](projects/aviation-intelligence-nexus/README.md)
5. [DataNexus-AI-Enterprise](projects/datanexus-ai-enterprise/README.md) · [Reporting integrity evidence](https://github.com/shah-hussain-bangash/DataNexus-AI-Enterprise/blob/360021d7ce2ddcfd4b49faad75b2bf09e066858c/README.md#power-bi-data-analysis-report)
6. [Healthcare-Operations-AI-Platform](projects/healthcare-operations-ai-platform/README.md)
7. [ENTERPRISE-AI-PRODUCTION-SYSTEMS](projects/enterprise-ai-production-systems/README.md)
8. [AI-Edge-Semiconductor-Career-Projects.](projects/ai-edge-semiconductor-career-projects/README.md)
9. [IndustrialAI-Sentinel](projects/industrialai-sentinel/README.md)
10. [dubai-property-developers](projects/dubai-property-developers/README.md)
11. [SupplyPilot-AI](projects/supplypilot-ai/README.md)
12. [uae-banking-ai-control-platform](projects/uae-banking-ai-control-platform/README.md)
13. [Android-Mobile-Applications-Development](projects/android-mobile-applications-development/README.md)
14. AI-Projects-Development
