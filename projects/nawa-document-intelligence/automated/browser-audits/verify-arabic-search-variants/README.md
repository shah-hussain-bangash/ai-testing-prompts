# Bilingual search variants

[Portal browser and accessibility audits](../README.md) · [NAWA project inventory](../../../README.md)

**Type** browser audit

## Purpose

English queries and Arabic letters/digits across dashboard, global search and list routes. Counts all 38 capability items.

## Source

`scripts/verify_arabic_search_variants.cjs`

## Run

From the portal root, after completing the [shared setup](../../../setup.md#portal-javascript-browser-audits).

`node scripts/verify_arabic_search_variants.cjs artifacts/arabic_search_variants.json`

## Historical evidence

[26 Nov 2026](../../../evidence/README.md#bilingual-ui-and-accessibility-evidence) · arabic-search-variants.

## Limitations

Some list records intercepted. Original display text remains unchanged.
