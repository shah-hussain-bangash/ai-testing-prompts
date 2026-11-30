# PostgreSQL persistence

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

Migrations, persisted review events and HTTP records surviving an application restart.

## Source

[demo/tests/test_postgres_integration.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_postgres_integration.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_postgres_integration.py -v`

## Historical evidence

[Historical dedicated PostgreSQL CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) at `823565f`.

## Limitations

Both tests skip unless `NAWA_TEST_POSTGRES=1` and the connection is provided.
