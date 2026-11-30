# Database incident

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** operational rehearsal

## Purpose

Checks liveness/readiness behavior during PostgreSQL loss and verifies recovery. The reconnect mode checks that the same worker resumes queued processing.

## Source

`scripts/rehearse_database_incident.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Follow the [isolated Docker image setup](../postgresql-restore/README.md#run). Run `python -m scripts.rehearse_database_incident --api nawa-rehearsal-api:baseline --web nawa-rehearsal-web:baseline --require-worker-reconnect`. Omit the final flag for the original restart rehearsal.

## Historical evidence

[26 Nov worker reconnection](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Stops only the disposable database. No live outage or production escalation measured.
