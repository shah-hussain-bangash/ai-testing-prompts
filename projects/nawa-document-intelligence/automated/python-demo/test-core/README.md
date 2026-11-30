# Quotation core

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit

## Purpose

Bilingual label and digit handling, Decimal VAT, invalid amounts and comparison of valid AED quotations.

## Source

[demo/tests/test_core.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_core.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_core.py -v`

## Historical evidence

[21 Nov 2026 replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/nawa-synthetic-checks-2026-11-21.json) of bundled English, Arabic and invalid-VAT cases.

## Limitations

Synthetic labelled text and AED only.
