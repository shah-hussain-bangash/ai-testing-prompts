# Windows dependency validation

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** lock verification

## Purpose

Checks resolved wheel availability and dependency metadata against the universal lock.

## Source

[`scripts/validate_windows_lock.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/validate_windows_lock.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Download the approved Windows wheels to a scratch folder using the documented platform selectors, then `python -m scripts.validate_windows_lock validate --wheels path/to/wheels`. [Wheel setup](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/07_WINDOWS_LOCK_FIX.md)

## Historical evidence

[Historical Windows lock validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/07_WINDOWS_LOCK_FIX.md).

## Limitations

Wheel inspection on another operating system is separate from native install/run.
