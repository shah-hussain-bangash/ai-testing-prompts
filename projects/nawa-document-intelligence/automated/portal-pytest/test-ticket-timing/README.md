# Request timing

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API

## Purpose

Median first start/resolution, reopening history, missing elapsed data and tenant isolation.

## Source

`tests/integration/test_ticket_timing.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_ticket_timing.py`

## Historical evidence

[30 Nov 2026 timing evidence](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Audit-linked timestamps only.
