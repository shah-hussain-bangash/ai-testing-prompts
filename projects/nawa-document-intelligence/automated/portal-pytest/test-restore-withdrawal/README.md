# Restore withdrawn sources

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Reapplies source withdrawal and verifies visibility stays restricted after recovery.

## Source

`tests/integration/test_restore_withdrawal.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_restore_withdrawal.py`

## Historical evidence

[SQLite and PostgreSQL recovery evidence](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Synthetic evidence. Data-retention policy acceptance is separate.
