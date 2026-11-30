# Analytics localization

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Periods, totals, chart and explanatory text, error handling and layout.

## Source

`scripts/verify_analytics_locale.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_analytics_locale.cjs artifacts/analytics_locale.json`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · analytics-localization.

## Limitations

Reads workspace data. No forecast-accuracy claim.
