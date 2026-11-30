# Readiness probe

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** performance smoke

## Purpose

Samples latency and failures for readiness under concurrent local requests.

## Source

[`scripts/load_probe.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/load_probe.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Start isolated portal, then `python -m scripts.load_probe --url http://127.0.0.1:5173 --requests 100 --concurrency 4`.

## Historical evidence

[v0.6.0 readiness evidence](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/20_V060_OCR_HYBRID_AND_RECOVERY.md).

## Limitations

Small readiness-only load and no workflow sizing.
