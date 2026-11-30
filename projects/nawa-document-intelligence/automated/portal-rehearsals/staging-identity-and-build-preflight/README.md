# Staging identity and build preflight

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** HTTP

## Purpose

Verifies HTTPS, expected identity mode and issuer, anonymous boundaries and optional deployed asset bytes.

## Source

`scripts/preflight_staging_identity.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

`python -m scripts.preflight_staging_identity --portal https://portal.example.invalid --issuer https://id.example.invalid/realm --web-build path/to/dist --output artifacts/preflight.json`. Substitute approved origins and the exact approved dist. Add `--ca` for an approved private CA if required.

## Historical evidence

[30 Nov loopback HTTPS/frontend preflight](../../../evidence/README.md#identity-and-staging-evidence).

## Limitations

Public requests only. The implemented command does not exercise account login.
