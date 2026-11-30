# Dependency locks

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** static regression

## Purpose

Checks hashes, pinned records and Windows dependency markers for supported Python versions.

## Source

[tests/integration/test_lock_platforms.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_lock_platforms.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_lock_platforms.py`

## Historical evidence

[Windows lock validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/07_WINDOWS_LOCK_FIX.md).

## Limitations

Lock inspection does not install each package. See the Windows CI job for install coverage.
