# Scanned evidence intake

[Portal browser journeys](../README.md) · [NAWA project inventory](../../../README.md)

**Type** Playwright E2E

## Purpose

Uploads English and Arabic scans, waits for processing, checks text and downloads originals.

## Source

[tests/e2e/ocr_journey.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/e2e/ocr_journey.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-browser-journeys).

`python tests/e2e/ocr_journey.py`

## Historical evidence

[Portal OCR screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-arabic-scanned-ocr.webp) (26 Nov) and [v0.6.0 OCR evidence](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/20_V060_OCR_HYBRID_AND_RECOVERY.md).

## Limitations

Requires worker, bundled scans, Poppler, Tesseract and both language packs.
