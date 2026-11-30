# Backend and schema

[Portal CI and build checks](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CI

## Purpose

Runs pytest and checks that the fresh schema matches Alembic head.

## Source

[Portal workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/.github/workflows/ci.yml)

## Run

See the [shared setup](../../../setup.md#portal-pytest-and-build-checks) for additional prerequisites.

After locked Python setup, run `python -m pytest -q`, then `python -m alembic upgrade head` and `python -m alembic check` in a separate empty SQLite test workspace. Create `.data` first.

## Historical evidence

[6 Nov 2026 validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/03_VALIDATION.md) documents the historical migration and drift checks.

## Limitations

Do not target the application database for a test migration. At the published snapshot the workflow is nested in `portal/.github/workflows`, so GitHub runs it only when the portal is a repository root or its workflow is configured there.
