# Load-harness defenses

[Portal pytest suites](../README.md) · [NAWA project inventory](../../../README.md)

**Type** unit

## Purpose

Capacity option validation, tier reporting and enforcement of the latency argument.

## Source

`tests/integration/test_performance_workload.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-pytest-and-build-checks).

`python -m pytest -q tests/integration/test_performance_workload.py`

## Historical evidence

[Local workload and capacity rehearsals](../../../evidence/README.md#monitoring-and-performance-evidence).

## Limitations

Harness fixtures and patched workloads here. Live workload driver is listed separately.
