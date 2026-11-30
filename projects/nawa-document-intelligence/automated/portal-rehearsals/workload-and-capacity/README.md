# Workload and capacity

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** performance rehearsal

## Purpose

Exercises synthetic sign-in, search, procurement and review with configurable concurrency and latency threshold.

## Source

`scripts/performance_workload.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

`python -m scripts.performance_workload --concurrency 1 4 8 16 --journeys-per-session 10 --max-request-p95-ms 1000`. Add `--postgres-image postgres:17-alpine` with Docker for disposable PostgreSQL instead of SQLite.

## Historical evidence

[26–30 Nov capacity evidence](../../../evidence/README.md#monitoring-and-performance-evidence).

## Limitations

Local, short-duration fixture workload. No target gateway capacity or production service objectives implied.
