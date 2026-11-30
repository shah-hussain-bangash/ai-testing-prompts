# Retrieval profiles

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/regression

## Purpose

Requested source language, ACLs, hybrid fusion and weak-match abstention. Replays captured embedding scores.

## Source

[tests/integration/test_retrieval_profile.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_retrieval_profile.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_retrieval_profile.py`

## Historical evidence

[v0.6.5 retrieval verification](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/25_V065_CROSS_LANGUAGE_RETRIEVAL.md).

## Limitations

Captured scores and mocks. A fresh model run needs the optional service.
