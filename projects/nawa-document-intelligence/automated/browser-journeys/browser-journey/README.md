# Core portal journey

[Portal browser journeys](../README.md) · [NAWA project inventory](../../../README.md)

**Type** Playwright E2E

## Purpose

Navigation, evidence upload, cited search, procurement comparison, reviewer approval, mobile/RTL, browser errors and screenshots.

## Source

[tests/e2e/browser_journey.py](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/tests/e2e/browser_journey.py)

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-browser-journeys).

`python tests/e2e/browser_journey.py`

## Historical evidence

[6 Nov validation](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/docs/implementation/03_VALIDATION.md) plus [26 Nov synthetic dashboard screenshot](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/bd59270b264e12eb2547a106fef5eb15af70269e/docs/07-case-study/assets/nawa-portal-overview.webp).

## Limitations

Creates data. Requires seeded roles and a running worker for processing uploads.
