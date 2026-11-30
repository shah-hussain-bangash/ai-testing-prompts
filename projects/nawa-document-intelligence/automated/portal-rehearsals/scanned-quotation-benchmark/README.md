# Scanned quotation benchmark

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** OCR evaluation

## Purpose

Measures field accuracy, missing and wrong fields, CER/WER and financial-field outcomes for English, Arabic and mixed layouts.

## Source

`scripts/evaluate_ocr.py`, `evals/README-ocr-benchmark.md`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

`python nawa.py ocr-benchmark --output artifacts/ocr-quotation-benchmark.json`. Install Poppler, Tesseract and `eng+ara`. To use a separately approved local labeled fixture, add `--manifest path/to/manifest.json`.

## Historical evidence

[26 and 30 Nov portal-side OCR reports](../../../evidence/README.md#portal-ocr-development-benchmark).

## Limitations

Synthetic documents and bounded layouts. This is a separate benchmark from the public Python demo.
