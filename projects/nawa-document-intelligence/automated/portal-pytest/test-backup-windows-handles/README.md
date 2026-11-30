# Backup file handles

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** regression

## Purpose

Restore/backup failure cleanup, handle closure and verification without publishing.

## Source

[tests/integration/test_backup_windows_handles.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_backup_windows_handles.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_backup_windows_handles.py`

## Historical evidence

[v0.6.3 backup verification](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/23_V063_WINDOWS_BACKUP_HANDLES.md).

## Limitations

Tests emulate Windows boundaries. See native-run caveat in the historical guide.
