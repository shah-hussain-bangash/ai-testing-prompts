# Request queues

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API

## Purpose

Tenant counts, paging, age/priority/sort/active filters, bilingual text search and backlog/age totals.

## Source

`tests/integration/test_ticket_queue.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_ticket_queue.py`

## Historical evidence

[30 Nov 2026 Service Desk evidence](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Uses a temporary database with known timestamps and priorities.
