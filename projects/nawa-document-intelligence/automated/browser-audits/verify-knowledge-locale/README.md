# Knowledge UI localization

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

Localized controls, suggested questions, response branches and pinned citations.

## Source

`scripts/verify_knowledge_locale.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_knowledge_locale.cjs artifacts/knowledge_locale.json`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · knowledge-localization.

## Limitations

Query responses intercepted. The Python journey checks real retrieval.
