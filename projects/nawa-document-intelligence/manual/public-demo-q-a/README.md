# Public demo Q&A

[Documented manual checks](../README.md) · [NAWA project inventory](../../README.md)

**Type** manual CLI smoke

## Purpose

Inspect a supported English and Arabic answer and a no-evidence response.

## Source

[Extractive walkthrough](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/README_PHASE5.md) and [mock-RAG walkthrough](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/README_PHASE6.md)

## Run

From `demo`, run `python -m nawa_demo.qa_cli --tenant demo-a --principal reviewer-a --question 'Example English Supplies grand total 1050'`. Repeat with the Arabic and unsupported fixtures in the walkthrough. The mock provider path uses `python -m nawa_demo.rag_cli` with the same arguments.

## Historical evidence

[21 Nov selected replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/nawa-synthetic-checks-2026-11-21.json). A separate recording of the manual commands was unavailable.

## Limitations

Synthetic corpus and caller-supplied scope. The mock path requires no API key.
