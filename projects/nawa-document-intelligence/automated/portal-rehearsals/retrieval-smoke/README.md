# Retrieval smoke

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** evaluation

## Purpose

Small bilingual lexical retrieval and abstention fixture set.

## Source

[`scripts/evaluate_retrieval.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/evaluate_retrieval.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

`python -m scripts.evaluate_retrieval`. Uses its own temporary SQLite database and `evals/retrieval-smoke.json`.

## Historical evidence

[Historical retrieval report](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/retrieval-smoke-report.json) and [6 Nov validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/03_VALIDATION.md).

## Limitations

Developer-authored retrieval smoke fixture.
