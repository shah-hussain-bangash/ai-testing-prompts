# Health monitoring

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/subprocess

## Purpose

Transient signal suppression, outage, latency, recovery and component readiness transitions.

## Source

`tests/integration/test_monitor_health.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_monitor_health.py`

## Historical evidence

[11/26 component and outage checks](../../../evidence/README.md#monitoring-and-performance-evidence).

## Limitations

Disposable loopback test service.
