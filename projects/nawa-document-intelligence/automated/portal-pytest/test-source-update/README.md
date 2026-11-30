# Source updater

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Checks checksums, backup, preservation of configuration/data and rollback on partial failure.

## Source

[tests/integration/test_source_update.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_source_update.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_source_update.py`

## Historical evidence

[Published v0.6.6 update notes](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/26_V066_SOURCE_BOUND_COUNTS.md).

## Limitations

Synthetic installation trees.
