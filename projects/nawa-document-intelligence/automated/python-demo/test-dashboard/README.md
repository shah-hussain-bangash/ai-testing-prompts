# Dashboard

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API and HTTP integration

## Purpose

Sample selection/upload, comparison, correction and approval, storage errors, assets and origin restrictions.

## Source

[demo/tests/test_dashboard.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_dashboard.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_dashboard.py -v`

## Historical evidence

[21 Nov 2026 screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-current-comparison.png) of the synthetic comparison, plus [historical CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065).

## Limitations

Local HTTP and in-memory fixtures. The demo has no authenticated reviewer accounts.
