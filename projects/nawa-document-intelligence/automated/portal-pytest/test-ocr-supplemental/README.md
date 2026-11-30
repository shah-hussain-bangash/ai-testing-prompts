# Supplemental OCR

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit

## Purpose

Arabic second-pass layout fallback and primary transcript preservation.

## Source

`tests/integration/test_ocr_supplemental.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_ocr_supplemental.py`

## Historical evidence

[Portal OCR development benchmark](../../../evidence/README.md#portal-ocr-development-benchmark).

## Limitations

Mocked engine and timeout behavior.
