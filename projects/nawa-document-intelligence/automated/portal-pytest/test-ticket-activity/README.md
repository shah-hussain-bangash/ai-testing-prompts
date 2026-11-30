# Request activity

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** API

## Purpose

Same-title isolation, history, audited priority editing, stale-change conflict and role checks.

## Source

`tests/integration/test_ticket_activity.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_ticket_activity.py`

## Historical evidence

[Service Desk workflow evidence](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Synthetic tickets and same-tenant staff roles.
