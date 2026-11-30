# Synthetic scanned-quotation benchmark

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CLI

## Purpose

Measures exact fields, page references, VAT results and time for six one-page scans.

## Source

[`scripts/evaluate_scanned_quotations.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/scripts/evaluate_scanned_quotations.py)

## Run

See the [shared setup](../../../setup.md#public-python-demo) for additional prerequisites.

Install `demo/requirements-pdf.txt` and `Pillow==13.0.0` under Python 3.12. Use Pillow with RAQM, Tesseract with `eng` and `ara`, and DejaVu Sans. From `demo`, `PYTHONPATH=. python ../scripts/evaluate_scanned_quotations.py /path/to/DejaVuSans.ttf`.

## Historical evidence

[27 Nov 2026 report](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/05-testing-evaluation/SYNTHETIC_SCANNED_QUOTATION_EVALUATION.md) at app baseline `984597c` recorded 12/12 English fields and rejection of all Arabic and mixed samples.

## Limitations

Simple one-page synthetic layout. Neither representative OCR accuracy nor bounding-box accuracy was measured.
