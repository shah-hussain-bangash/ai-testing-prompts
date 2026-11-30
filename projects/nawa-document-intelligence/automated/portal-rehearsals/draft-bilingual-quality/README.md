# Draft bilingual quality

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** evaluation

## Purpose

Scores retrieval, abstention, and scan-field checks on the draft corpus.

## Source

[`scripts/evaluate_quality.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/evaluate_quality.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

`python nawa.py quality --output artifacts/quality-report.json`. Configure the intended lexical or approved hybrid mode in isolated local settings. For scan scoring, install Poppler and Tesseract with both language packs.

## Historical evidence

[Historical quality and captured replay](../../../evidence/README.md#quality-and-retrieval-replay-evidence).

## Limitations

Developer-authored draft judgments. Captured-vector replay makes no fresh embedding call. Live hybrid execution needs a configured model.
