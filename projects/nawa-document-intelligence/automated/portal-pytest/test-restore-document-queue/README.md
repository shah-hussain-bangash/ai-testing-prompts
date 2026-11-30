# Restore document queue

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Reconciles access, recovers eligible document jobs and prevents ineligible evidence from resurfacing.

## Source

`tests/integration/test_restore_document_queue.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_restore_document_queue.py`

## Historical evidence

[SQLite and PostgreSQL recovery evidence](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Synthetic worker, account and document fixtures.
