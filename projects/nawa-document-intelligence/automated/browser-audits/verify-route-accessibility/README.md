# Route accessibility

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Keyboard navigation, focus, active link, RTL/overflow and axe scans on the signed-in routes.

## Source

`scripts/verify_route_accessibility.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_route_accessibility.cjs artifacts/route_accessibility.json --assert`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · routes-after.

## Limitations

Run with `--assert`. Initial route render and sampled viewports.
