# Answer reports

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API

## Purpose

Tenant-scoped status and outcome totals, old-report paging/search, resolution notes and reopening.

## Source

`tests/integration/test_answer_feedback_counts.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_answer_feedback_counts.py`

## Historical evidence

[PostgreSQL answer feedback](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Synthetic report lifecycle. No model-quality measurement.
