# Evaluation harness

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** regression

## Purpose

Fixture validation, repeatability, scope, abstention and scripted negative cases.

## Source

[demo/tests/test_evaluation.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_evaluation.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_evaluation.py -v`

## Historical evidence

[21 Nov 2026 replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/nawa-synthetic-checks-2026-11-21.json) records 11 scripted fixture outcomes.

## Limitations

Scripted provider and developer-authored expectations.
