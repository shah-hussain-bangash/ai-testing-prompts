# Workspace core

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API/integration

## Purpose

Session and OIDC validation, tenancy, CSRF, upload/evidence, procurement arithmetic and review, reports, preferences and tickets.

## Source

[tests/integration/test_workspace.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_workspace.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_workspace.py`

## Historical evidence

[6 Nov 2026 application/security evidence](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/03_VALIDATION.md).

## Limitations

Temporary SQLite and mocked OIDC provider. See the [live Keycloak](../../portal-rehearsals/local-oidc/README.md) and [PostgreSQL](../../portal-rehearsals/postgresql-restore/README.md) rehearsals.
