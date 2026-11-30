# Docker smoke

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CI

## Purpose

Builds the dashboard image and checks localhost readiness, HTML, sample API and expected quote total under restricted container settings.

## Source

[Docker smoke workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/.github/workflows/docker-smoke.yml)

## Run

See the [shared setup](../../../setup.md#public-python-demo) for additional prerequisites.

Push or open a pull request in a permitted checkout to trigger the workflow, or run its build and smoke steps on Linux with Docker, curl and Python. Build command `docker build --tag nawa-phase10:ci .`.

## Historical evidence

[Docker Actions run](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038120) for `823565f` (16 Nov 2026 case-study baseline).

## Limitations

Synthetic sample, localhost and a single container.
