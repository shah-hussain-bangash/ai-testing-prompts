# PostgreSQL restore

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** operational rehearsal

## Purpose

Recovers database and evidence, reopens synthetic records and checks optional access reconciliation.

## Source

`scripts/rehearse_postgres_recovery.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Build `nawa-rehearsal-api:baseline` and `nawa-rehearsal-web:baseline` from source-only API and web contexts. Provide Docker/Compose, Caddy and PostgreSQL 17 images. Run `python -m scripts.rehearse_postgres_recovery --api nawa-rehearsal-api:baseline --web nawa-rehearsal-web:baseline --reconcile-access`.

## Historical evidence

[26/30 Nov PostgreSQL restore evidence](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Disposable volumes and synthetic records. Target RTO/RPO missing.
