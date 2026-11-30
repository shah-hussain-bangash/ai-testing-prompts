# Grounded fields

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/API

## Purpose

Requires supplier-bound values and authorized evidence, abstains on missing or conflicting fields.

## Source

[tests/integration/test_grounding.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_grounding.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_grounding.py`

## Historical evidence

[Grounding documentation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/21_V061_FIELD_GROUNDING.md).

## Limitations

Synthetic evidence. No live model is needed for these regressions.
