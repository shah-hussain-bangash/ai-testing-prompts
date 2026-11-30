# Worker recovery

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API/integration

## Purpose

Lease expiry, retry budgets, explicit retry and protection of withdrawn sources/revoked memberships.

## Source

[tests/integration/test_worker_recovery.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_worker_recovery.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_worker_recovery.py`

## Historical evidence

[Database reconnection and restore drills](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Temporary queues and synthetic worker state.
