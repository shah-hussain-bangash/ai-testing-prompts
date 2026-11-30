# Review ledger

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/regression

## Purpose

Correction provenance, valid decisions, stale revisions, ledger integrity and Decimal revalidation.

## Source

[demo/tests/test_review.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_review.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_review.py -v`

## Historical evidence

[21 Nov 2026 replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/nawa-synthetic-checks-2026-11-21.json) records approval, invalid VAT and stale revision checks.

## Limitations

Synthetic ledger and self-asserted review identities in the demo.
