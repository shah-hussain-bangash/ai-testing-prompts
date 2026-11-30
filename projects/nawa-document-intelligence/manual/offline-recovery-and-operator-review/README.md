# Offline recovery and operator review

[Documented manual checks](../README.md) · [NAWA project inventory](../../README.md)

**Type** manual checklist

## Purpose

Verify the archive digest, restore to a new destination, reconcile revocations and verify approved evidence and access before reopening a synthetic portal.

## Source

`docs/implementation/verification/sqlite-recovery/README.md` and `docs/implementation/verification/database-incident/README.md`

## Run

On a stopped **test** workspace, run the [backup verifier](../../automated/portal-rehearsals/sqlite-backup-verifier/README.md). Use `python nawa.py restore path/to/nawa.zip path/to/new-restore --revoked-memberships path/to/reviewed-ledger.json` with an approved synthetic ledger. After startup, inspect case/evidence access and record the outcome.

## Historical evidence

[26–30 Nov recovery rehearsals](../../evidence/README.md#recovery-and-rollback-evidence) are related automated evidence. A separate public operator recording was unavailable.

## Limitations

Requires a reviewed ledger, known checksum, unused restore path and documented permissions. Target-environment operator acceptance remains open.
