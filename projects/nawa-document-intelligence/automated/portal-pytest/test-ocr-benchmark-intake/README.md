# OCR benchmark intake

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/regression

## Purpose

Manifest validation, redaction, missing/unexpected field accounting and CER/WER alignment.

## Source

`tests/integration/test_ocr_benchmark_intake.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_ocr_benchmark_intake.py`

## Historical evidence

[Portal OCR development benchmark](../../../evidence/README.md#portal-ocr-development-benchmark).

## Limitations

Parser often mocked here. See the OCR runner for model execution.
