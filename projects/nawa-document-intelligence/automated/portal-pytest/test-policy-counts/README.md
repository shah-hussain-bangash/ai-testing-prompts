# Source-bound counts

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/API

## Purpose

Bilingual minimum counts, conflicting/missing evidence, source page/version checks and access filters.

## Source

[tests/integration/test_policy_counts.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_policy_counts.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_policy_counts.py`

## Historical evidence

[v0.6.6 historical count replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/26_V066_SOURCE_BOUND_COUNTS.md).

## Limitations

Developer-authored cases and captured failures. General generated prose is outside the suite.
