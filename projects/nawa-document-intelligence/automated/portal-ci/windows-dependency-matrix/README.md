# Windows dependency matrix

[Portal CI and build checks](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CI

## Purpose

Installs hashed dependencies and collects/runs pytest on Windows Python 3.12 and 3.13.

## Source

[Portal workflow](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/.github/workflows/ci.yml)

## Run

See the [shared setup](../../../setup.md#portal-pytest-and-build-checks) for additional prerequisites.

For each interpreter on Windows, run the [locked install](../../../setup.md#portal-pytest-and-build-checks) and `python -m pytest -q -rs`.

## Historical evidence

[Historical Windows lock documentation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/07_WINDOWS_LOCK_FIX.md). A public hosted run for the newer local portal matrix was unavailable.

## Limitations

Native operating-system behavior and optional OCR dependencies affect which tests run.
