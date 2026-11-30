# Staging preflight

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/regression

## Purpose

Checks HTTPS discovery, API readiness, anonymous restrictions and deployed HTML/assets with fixture responses.

## Source

`tests/integration/test_staging_identity_preflight.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_staging_identity_preflight.py`

## Historical evidence

[30 Nov 2026 loopback HTTPS preflight](../../../evidence/README.md#identity-and-staging-evidence).

## Limitations

HTTP responses mocked in the unit suite. Company SSO is separate.
