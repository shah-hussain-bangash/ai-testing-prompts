# Restore permissions

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Applies a reviewed revocation ledger and rejects invalid ledgers before publishing restored data.

## Source

`tests/integration/test_restore_revocations.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_restore_revocations.py`

## Historical evidence

[SQLite and PostgreSQL recovery evidence](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Synthetic memberships and offline restore.
