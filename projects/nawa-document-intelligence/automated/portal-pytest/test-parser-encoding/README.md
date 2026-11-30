# Parser output encoding

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** subprocess/API

## Purpose

Bilingual data through redirected stdout and Arabic reprocessing without original loss.

## Source

[tests/integration/test_parser_encoding.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_parser_encoding.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_parser_encoding.py`

## Historical evidence

[v0.6.2 Arabic OCR verification](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/22_V062_WINDOWS_ARABIC_OCR.md).

## Limitations

Real scan cases skip without Tesseract/Poppler. Arabic language data is needed for Arabic fixtures.
