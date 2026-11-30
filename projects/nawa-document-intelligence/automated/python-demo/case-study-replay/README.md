# Case-study replay

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CLI

## Purpose

Reproduces selected quotation, review and retrieval/evaluation examples.

## Source

[`reproduce_synthetic_checks.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/reproduce_synthetic_checks.py)

## Run

See the [shared setup](../../../setup.md#public-python-demo) for additional prerequisites.

From repo root, `python docs/07-case-study/evidence/reproduce_synthetic_checks.py --repo . --output replay.json`. Use the source version declared in the replay record for historical reproduction.

## Historical evidence

[21 Nov 2026 machine-readable replay](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/evidence/nawa-synthetic-checks-2026-11-21.json).

## Limitations

Selected standard-library checks. PDF, OCR, browser, PostgreSQL and Docker have separate runs.
