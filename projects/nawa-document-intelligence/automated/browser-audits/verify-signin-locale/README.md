# Sign-in localization

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Demo login, language persistence, failure/retry and SSO button presentation.

## Source

`scripts/verify_signin_locale.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_signin_locale.cjs artifacts/signin_locale.json`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · sign-in-localization.

## Limitations

SSO UI branch uses a fixture. Real OIDC validated separately.
