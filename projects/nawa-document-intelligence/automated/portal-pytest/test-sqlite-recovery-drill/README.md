# Offline SQLite recovery

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Reopens a restored reviewed case and both retained original versions.

## Source

`tests/integration/test_sqlite_recovery_drill.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_sqlite_recovery_drill.py`

## Historical evidence

[SQLite recovery drill](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Temporary database and evidence, no target storage.
