# Restore comparison runs

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Resumes eligible leased runs and rejects withdrawn or owner-ineligible work.

## Source

`tests/integration/test_restore_comparison_runs.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_restore_comparison_runs.py`

## Historical evidence

[SQLite and PostgreSQL recovery evidence](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Temporary stores and synthetic leases.
