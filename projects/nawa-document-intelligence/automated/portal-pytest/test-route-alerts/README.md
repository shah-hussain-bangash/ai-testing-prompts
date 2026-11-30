# Operator alert delivery

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** integration

## Purpose

HTTPS policy, retry, restart and delivery checkpoint progression with a controlled receiver.

## Source

`tests/integration/test_route_alerts.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_route_alerts.py`

## Historical evidence

[Health routing report](../../../evidence/README.md#monitoring-and-performance-evidence).

## Limitations

Loopback receiver, no production pager.
