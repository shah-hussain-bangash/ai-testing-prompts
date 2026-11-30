# Case review localization

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Case and review dialog text, controls, focus and state branches.

## Source

`scripts/verify_case_review_locale.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_case_review_locale.cjs artifacts/case_review_locale.json`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · case-review-localization.

## Limitations

Writes intercepted. Backend review integrity is covered in separate suites.
