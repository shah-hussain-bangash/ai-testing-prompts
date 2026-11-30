# Bundle backup/restore

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Restores the database and originals, rejects changed or unsafe archive content.

## Source

[tests/integration/test_backup_bundle.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_backup_bundle.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_backup_bundle.py`

## Historical evidence

[SQLite recovery drill](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Filesystem and SQLite fixtures.
