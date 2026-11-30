# Launcher/config

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/integration

## Purpose

UTF-8/BOM, literal env, safe errors, port conflicts, subprocess errors and loopback smoke boundaries.

## Source

[tests/integration/test_devtools.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_devtools.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_devtools.py`

## Historical evidence

[v0.1.1 clean package check](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/06_CURSOR_VALIDATION.md).

## Limitations

Uses fake children and local ports in targeted cases.
