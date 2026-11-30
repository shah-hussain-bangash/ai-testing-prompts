# PostgreSQL container restart smoke

[Public Python demo](../README.md) · [NAWA project inventory](../../../README.md)

**Type** CLI

## Purpose

Seeds one synthetic quotation and verifies the approved review revision after a dashboard container restart.

## Source

[`demo/nawa_demo/phase11_smoke.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/nawa_demo/phase11_smoke.py) and [isolated Compose file](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/compose.phase11-qa.yaml)

## Run

See the [shared setup](../../../setup.md#public-python-demo) for additional prerequisites.

Build `docker build -t nawa-phase11-test .`. In a scratch checkout, supply `.env.postgres` for a disposable database as documented in [Phase 11](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/demo/README_PHASE11.md). Start `docker compose -p nawa-phase11-qa -f compose.phase11-qa.yaml up -d`, wait for the API, then use the same Compose prefix with `exec -T nawa python -m nawa_demo.phase11_smoke seed`, `restart nawa` and, after readiness, `exec -T nawa python -m nawa_demo.phase11_smoke verify`.

## Historical evidence

No standalone public run artifact was available for this specific runner. The [PostgreSQL Actions run](https://github.com/shah-hussain-bangash/nawa-document-intelligence/actions/runs/43840038065) uses the related unittest suite.

## Limitations

Uses an empty disposable database, no published host ports and a synthetic record.
