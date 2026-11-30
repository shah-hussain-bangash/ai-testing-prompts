# Run leases

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Expired lease recovery and rejection of stale writes.

## Source

[tests/integration/test_run_leases.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_run_leases.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_run_leases.py`

## Historical evidence

[Recovery verification](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Uses temporary SQLite. Distributed-worker and production recovery require separate validation.
