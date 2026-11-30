# Health and alert routing

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** operational check

## Purpose

Watches readiness, worker/storage signals and delivers outage/recovery events with retry/checkpoint handling.

## Source

`scripts/monitor_health.py`, `scripts/route_alerts.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Against an isolated portal run `python -m scripts.monitor_health --url http://127.0.0.1:5173/ --data-dir .data/browser-test`. Set up a permitted test receiver and local relay settings before running `python -m scripts.route_alerts --responder "NAWA Operations"`.

## Historical evidence

[26 Nov monitoring and routing reports](../../../evidence/README.md#monitoring-and-performance-evidence).

## Limitations

Use a test receiver. Existing evidence has no real on-call delivery confirmation.
