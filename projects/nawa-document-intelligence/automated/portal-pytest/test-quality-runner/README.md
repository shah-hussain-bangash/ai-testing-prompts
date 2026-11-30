# Evaluation runner

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/process

## Purpose

Bilingual file decoding, cleanup on failure and forwarding local configuration/output.

## Source

[tests/integration/test_quality_runner.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/integration/test_quality_runner.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_quality_runner.py`

## Historical evidence

[v0.6.4 quality replay](../../../evidence/README.md#quality-and-retrieval-replay-evidence).

## Limitations

Mock search/config for some cases. See separate quality command for metrics.
