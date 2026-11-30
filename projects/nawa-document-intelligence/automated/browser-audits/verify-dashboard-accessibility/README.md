# Dashboard accessibility

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Keyboard flow, axe WCAG A/AA rules, capability counts, announcement and related-link labels.

## Source

`scripts/verify_dashboard_accessibility.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_dashboard_accessibility.cjs artifacts/dashboard_accessibility.json --assert`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · after / chromium / firefox / webkit / chromium-forced-colors.

## Limitations

Run with `--assert`. Firefox/WebKit and forced colors require the [browser audit setup](../../../setup.md#portal-javascript-browser-audits). Initial dashboard states only.
