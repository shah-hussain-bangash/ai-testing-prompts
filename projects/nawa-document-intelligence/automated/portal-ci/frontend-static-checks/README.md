# Frontend static checks

[Portal CI and build checks](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CI

## Purpose

Checks reproducible package install, TypeScript/Vite production build and Prettier formatting.

## Source

[Portal workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/.github/workflows/ci.yml) and [web package scripts](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/apps/web/package.json)

## Run

See the [shared setup](../../../setup.md#portal-pytest-and-build-checks) for additional prerequisites.

From `apps/web`, run `npm ci`, `npm run build`, then `npm run format:check`. From the portal root, `python nawa.py check` combines the backend, fresh schema and frontend checks after `python nawa.py setup`.

## Historical evidence

[Historical initial validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/03_VALIDATION.md) and [30 Nov 2026 local build](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Build and format checks give no browser coverage. The later report records a build and does not report a new format check.
