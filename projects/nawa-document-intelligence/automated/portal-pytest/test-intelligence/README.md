# OCR and retrieval

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/API

## Purpose

OCR page coverage, bilingual BM25, hybrid ranking, request limits and permission filters before embedding.

## Source

[tests/integration/test_intelligence.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_intelligence.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_intelligence.py`

## Historical evidence

[v0.6.0 OCR and retrieval evidence](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/20_V060_OCR_HYBRID_AND_RECOVERY.md).

## Limitations

Real OCR skips when tooling is unavailable. Hybrid responses are mocked.
