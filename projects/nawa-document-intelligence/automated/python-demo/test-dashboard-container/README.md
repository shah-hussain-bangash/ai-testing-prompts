# Container entrypoint

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit

## Purpose

Container bind and shutdown, plus unchanged local bind.

## Source

[demo/tests/test_dashboard_container.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_dashboard_container.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_dashboard_container.py -v`

## Historical evidence

[Historical CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) for the suite.

## Limitations

Mocks the server in these tests. The [Docker smoke check](../docker-smoke/README.md) exercises a real image.
