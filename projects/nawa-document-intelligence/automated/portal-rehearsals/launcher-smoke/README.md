# Launcher smoke

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** HTTP

## Purpose

Demo login, tenant workspace and cited search. The optional workflow creates and independently approves a synthetic comparison.

## Source

[`scripts/devtools.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/devtools.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Start the isolated demo portal. Run `python nawa.py smoke --url http://localhost:5173`. Add `--workflow` only on the writable disposable portal.

## Historical evidence

[6 Nov clean archive validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/06_CURSOR_VALIDATION.md).

## Limitations

Loopback HTTP and demo accounts.
