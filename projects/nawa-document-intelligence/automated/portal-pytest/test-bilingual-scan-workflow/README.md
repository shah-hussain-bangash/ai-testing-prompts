# Scanned procurement

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Both language scans reach independent procurement review.

## Source

`tests/integration/test_bilingual_scan_workflow.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_bilingual_scan_workflow.py`

## Historical evidence

[Portal OCR screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-arabic-scanned-ocr.webp) shows the source inspection interface.

## Limitations

Skips without Poppler, Tesseract and both language packs.
