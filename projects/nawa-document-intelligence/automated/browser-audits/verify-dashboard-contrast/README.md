# Rendered contrast

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Samples foreground/background ratios for the attention count, chart labels and sidebar note.

## Source

`scripts/verify_dashboard_contrast.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_dashboard_contrast.cjs artifacts/dashboard_contrast.json --assert`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · contrast-after.

## Limitations

Run with `--assert`. Targets sampled portions of the dashboard.
