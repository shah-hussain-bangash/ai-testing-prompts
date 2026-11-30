# Grounded Q&A

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/regression

## Purpose

Bilingual extractive answers, exact quotes, role and tenant scoping, and deterministic abstention.

## Source

[demo/tests/test_grounded_qa.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_grounded_qa.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_grounded_qa.py -v`

## Historical evidence

[Historical CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) for the suite.

## Limitations

Synthetic corpus and caller-supplied scope.
