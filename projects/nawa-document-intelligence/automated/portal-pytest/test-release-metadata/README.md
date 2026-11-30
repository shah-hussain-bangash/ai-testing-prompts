# Release metadata

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit

## Purpose

Version changes and lock repair retain dependency records and backups.

## Source

[tests/integration/test_release_metadata.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_release_metadata.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_release_metadata.py`

## Historical evidence

[v0.6.3 release verification](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/23_V063_WINDOWS_BACKUP_HANDLES.md).

## Limitations

Temporary source trees.
