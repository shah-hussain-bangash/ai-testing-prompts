# Policy effective dates

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/API

## Purpose

Explicit header dates, date validation and filtering before extraction while preserving ACLs.

## Source

`tests/integration/test_policy_dates.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_policy_dates.py`

## Historical evidence

[30 Nov 2026 policy-date verification](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Ambiguous or undocumented dates do not establish authoritative policy dates.
