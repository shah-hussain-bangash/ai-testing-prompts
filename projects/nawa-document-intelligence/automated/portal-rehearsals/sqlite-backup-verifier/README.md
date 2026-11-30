# SQLite backup verifier

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** offline check

## Purpose

Validates archive checksum, safe paths, database and retained originals before restoring.

## Source

[`scripts/backup_workspace.py`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/blob/6ab697bf155ee9ef61deae7cecf81382718c846e/portal/scripts/backup_workspace.py)

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

With an approved synthetic bundle, `python -m scripts.backup_workspace verify path/to/nawa.zip --expected-sha256 RECORDED_SHA256`. Use a new destination for a drill restore and a reviewed revocation ledger where appropriate.

## Historical evidence

[26 Nov SQLite recovery](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Offline SQLite bundle. Restore and access-reconciliation acceptance depend on target storage and procedures.
