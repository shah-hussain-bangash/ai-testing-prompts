# PDF ingestion

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/integration

## Purpose

Selectable text, multi-page provenance, comparison and scanned-file rejection without OCR.

## Source

[demo/tests/test_pdf_ingest.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_pdf_ingest.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_pdf_ingest.py -v`

## Historical evidence

[Historical CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) for the suite.

## Limitations

Needs PyMuPDF and the bundled synthetic PDFs.
