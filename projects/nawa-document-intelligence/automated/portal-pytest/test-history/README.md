# Version history

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API/database

## Purpose

Pins originals and approvals to versions, rejects stale updates, validates tenant constraints and SQLite upgrade/backup.

## Source

[tests/integration/test_history.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_history.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_history.py`

## Historical evidence

[Evidence-history rehearsal](../../../evidence/README.md#evidence-history-and-document-recovery).

## Limitations

Temporary database and synthetic originals.
