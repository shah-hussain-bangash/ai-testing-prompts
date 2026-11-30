# Optional local services

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** configuration/regression

## Purpose

Local model allowlisting, mocked Ollama citation validation and private local identity material.

## Source

[tests/integration/test_free_local.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_free_local.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_free_local.py`

## Historical evidence

[v0.6.0 service evidence](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/20_V060_OCR_HYBRID_AND_RECOVERY.md).

## Limitations

Mock model HTTP. Live service coverage requires separate configured checks.
