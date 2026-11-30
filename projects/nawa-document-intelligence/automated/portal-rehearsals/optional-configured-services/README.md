# Optional configured services

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** live smoke

## Purpose

Checks OCR dependencies and configured identity, generation and embedding endpoints.

## Source

[`scripts/validate_services.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/validate_services.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

`python nawa.py services --output artifacts/service-validation.json`. Set up only the local or approved services being exercised.

## Historical evidence

[v0.6.0 verification notes](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/20_V060_OCR_HYBRID_AND_RECOVERY.md).

## Limitations

Availability checks are conditional. Missing models, provider access or language data limit the result.
