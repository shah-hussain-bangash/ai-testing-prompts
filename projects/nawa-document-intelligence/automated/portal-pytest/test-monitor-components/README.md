# Component monitors

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit/subprocess

## Purpose

Document worker heartbeat, separate processing grace, database poll and storage/component signals.

## Source

`tests/integration/test_monitor_components.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_monitor_components.py`

## Historical evidence

[26 Nov 2026 component and outage checks](../../../evidence/README.md#monitoring-and-performance-evidence).

## Limitations

Needs loopback sockets, subprocess launch and inherited backend/src on PYTHONPATH.
