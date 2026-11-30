# Quotation extraction

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/API

## Purpose

Bilingual fields, OCR geometry and validity dates, supplemental recovery, draft provenance and permission gates.

## Source

[tests/integration/test_extraction.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_extraction.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_extraction.py`

## Historical evidence

[Portal OCR development benchmark](../../../evidence/README.md#portal-ocr-development-benchmark).

## Limitations

Most OCR geometries are fixtures. The benchmark invokes actual OCR.
