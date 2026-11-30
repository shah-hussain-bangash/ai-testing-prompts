# Local OIDC

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** live integration

## Purpose

Real Keycloak login, PKCE, membership, cookie protections and logout. The app-backed run also exercises an analyst/reviewer workflow.

## Source

[`scripts/validate_identity_login.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/validate_identity_login.py), [`scripts/prepare_local_identity.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/prepare_local_identity.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Create synthetic loopback realm, fixture and CA with `python -m scripts.prepare_local_identity --root path/to/stage --validation-realm --portal-origin https://localhost:28137`. Import it into local HTTPS Keycloak, register the exact callback, provision test roles and use a disposable DB. Run `python -m scripts.validate_identity_login --portal https://localhost:28137 --issuer https://localhost:28443/realms/nawa-validation --ca path/to/ca.pem --fixture path/to/fixture.json --output artifacts/identity.json`.

## Historical evidence

[26/30 Nov historical Keycloak rehearsals](../../../evidence/README.md#identity-and-staging-evidence).

## Limitations

Keep fixture secrets local. Company SSO, MFA and recovery require their own acceptance.
