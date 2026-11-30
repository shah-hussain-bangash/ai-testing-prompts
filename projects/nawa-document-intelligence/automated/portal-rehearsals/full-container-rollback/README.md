# Full container rollback

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** release rehearsal

## Purpose

Detects a missing entry asset through the gateway, restores the baseline and verifies worker, session, case, evidence bytes and schema.

## Source

`scripts/rehearse_stack_release.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Build the [isolated API and web images](../postgresql-restore/README.md#run). In a temporary build context, build a third web image from the baseline with its `index-*.js` removed, tagged `nawa-rehearsal-web:broken`. Run `python -m scripts.rehearse_stack_release --api nawa-rehearsal-api:baseline --web nawa-rehearsal-web:baseline --broken-web nawa-rehearsal-web:broken`.

## Historical evidence

[26/30 Nov stack rollback evidence](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Loopback demo identity and disposable PostgreSQL. No rollback across a schema change or target infrastructure.
