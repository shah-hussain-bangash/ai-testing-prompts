# Quotation extraction and draft

[Portal browser journeys](../README.md) · [NAWA project inventory](../../../README.md)

**Type** Playwright E2E

## Purpose

Checks source-backed extracted fields, draft creation, review handoff and Arabic layout.

## Source

[tests/e2e/quotation_draft_journey.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/e2e/quotation_draft_journey.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-browser-journeys).

`python tests/e2e/quotation_draft_journey.py`

## Historical evidence

[v0.4 workflow guide](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/13_STEP_01_QUOTATION_DRAFTS.md) and [26 Nov review screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-independent-review.webp).

## Limitations

Needs synthetic source records and a writable test server. Captures screenshots.
