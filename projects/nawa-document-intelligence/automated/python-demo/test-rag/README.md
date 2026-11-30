# RAG adapter

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/regression

## Purpose

Mock generation, exact citations, abstention, unsupported fields and access scope.

## Source

[demo/tests/test_rag.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/tests/test_rag.py)

## Run

From `demo`, after completing the [demo setup](../../../setup.md#public-python-demo).

`python -m unittest discover -s tests -p test_rag.py -v`

## Historical evidence

[21 Nov 2026 replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/nawa-synthetic-checks-2026-11-21.json) and [historical CI](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065).

## Limitations

Deterministic mock. No live model credential is required.
