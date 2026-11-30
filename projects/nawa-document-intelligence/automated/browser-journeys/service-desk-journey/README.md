# Service Desk

[Portal browser journeys](../README.md) · [NAWA project inventory](../../../README.md)

**Type** Playwright E2E

## Purpose

Creates a request, changes status and priority, checks activity, keyboard, paging, Arabic search, concurrency, aging and Analytics links.

## Source

`tests/e2e/service_desk_journey.py`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-browser-journeys).

`python tests/e2e/service_desk_journey.py`

## Historical evidence

[30 Nov Service Desk verification](../../../evidence/README.md#service-desk-and-knowledge-assistant-evidence).

## Limitations

Creates synthetic tickets on a test-mode portal. No production service targets are tested.
