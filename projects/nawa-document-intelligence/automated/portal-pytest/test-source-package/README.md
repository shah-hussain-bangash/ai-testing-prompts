# Source packaging

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/integration

## Purpose

Checks exclusion of runtime state and hashes for packaged files.

## Source

`tests/integration/test_source_package.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_source_package.py`

## Historical evidence

No standalone public report. [Portal handover context](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/18_PHASE_COMPLETION_STATUS.md).

## Limitations

Fixture source tree.
