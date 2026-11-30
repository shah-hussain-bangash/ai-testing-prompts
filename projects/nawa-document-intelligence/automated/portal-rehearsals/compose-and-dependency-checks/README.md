# Compose and dependency checks

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** command-line checks

## Purpose

Parses deployment profiles and checks installed frontend dependencies against advisories.

## Source

[`compose.yaml`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/compose.yaml), [`compose.production.yaml`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/compose.production.yaml), [`apps/web/package-lock.json`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/apps/web/package-lock.json)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

With Docker Compose and isolated documented variables, run `docker compose config --quiet` and `docker compose -f compose.yaml -f compose.production.yaml config --quiet`. With Node dependencies installed, run `npm audit --json` from `apps/web` using the approved registry.

## Historical evidence

[6 Nov validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/03_VALIDATION.md) and [archived npm audit](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/npm-audit.json).

## Limitations

Configuration parsing and a point-in-time advisory check. No deployment verification.
