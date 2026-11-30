# Arabic PDF and scanned OCR

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Arabic selectable text, bilingual comparison, missing OCR handling and real English scan OCR.

## Source

[demo/tests/test_phase3.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_phase3.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_phase3.py -v`

## Historical evidence

[27 Nov 2026 scanned comparison](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/05-testing-evaluation/SYNTHETIC_SCANNED_QUOTATION_EVALUATION.md) provides related OCR benchmark evidence.

## Limitations

Real English scan test skips without Tesseract. The separate benchmark includes Arabic and mixed scans.
