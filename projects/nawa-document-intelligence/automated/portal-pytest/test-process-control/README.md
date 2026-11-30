# Process ownership

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/native smoke

## Purpose

Recognizes project-owned processes, prevents PID reuse issues, cleans up jobs and rejects unsafe launcher states.

## Source

[tests/integration/test_process_control.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_process_control.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_process_control.py`

## Historical evidence

[v0.6.3 Windows handling](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/23_V063_WINDOWS_BACKUP_HANDLES.md).

## Limitations

The native job-object test skips on non-Windows.
