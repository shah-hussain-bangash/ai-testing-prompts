# Public Python demo

[NAWA project inventory](../../README.md) · [Setup](../../setup.md#public-python-demo)

The **16 November 2026** [hosted test run](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) at `823565f` is historical. The case study records 122 tests in the general job with two PostgreSQL skips and two tests in the separate PostgreSQL job. The [Docker smoke run](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038120) is from the same revision.

- [Quotation core](test-core/README.md) · unit
- [Dashboard](test-dashboard/README.md) · API and HTTP integration
- [Container entrypoint](test-dashboard-container/README.md) · unit
- [Evaluation harness](test-evaluation/README.md) · regression
- [Grounded Q&A](test-grounded-qa/README.md) · unit/regression
- [PDF ingestion](test-pdf-ingest/README.md) · unit/integration
- [Arabic PDF and scanned OCR](test-phase3/README.md) · integration
- [PostgreSQL persistence](test-postgres-integration/README.md) · integration
- [RAG adapter](test-rag/README.md) · unit/regression
- [Retrieval](test-retrieval/README.md) · unit/regression
- [Review ledger](test-review/README.md) · unit/regression
- [Docker smoke](docker-smoke/README.md) · CI
- [Scripted RAG evaluation](scripted-rag-evaluation/README.md) · CLI
- [Case-study replay](case-study-replay/README.md) · CLI
- [Synthetic scanned-quotation benchmark](synthetic-scanned-quotation-benchmark/README.md) · CLI
- [Scoped retrieval evaluation](scoped-retrieval-evaluation/README.md) · CLI
- [PostgreSQL container restart smoke](postgresql-container-restart-smoke/README.md) · CLI
