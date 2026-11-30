# Access lifecycle

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CLI/API

## Purpose

Membership changes, session revocation, guarded validation and per-change audit.

## Source

`tests/integration/test_access_lifecycle.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_access_lifecycle.py`

## Historical evidence

[Restore access rehearsal](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Temporary seeded database and synthetic identities.
