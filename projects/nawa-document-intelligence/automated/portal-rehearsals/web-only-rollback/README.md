# Web-only rollback

[Portal evaluation and operational rehearsals](../README.md) · [NAWA project inventory](../../../README.md)

**Type** release rehearsal

## Purpose

Rejects an incomplete web build, restores previous assets and verifies the existing session and case.

## Source

`scripts/rehearse_web_release.py`

## Run

See the [shared setup](../../../setup.md#portal-operational-rehearsals) for additional prerequisites.

Build two different web revisions. Run `python -m scripts.rehearse_web_release --baseline path/to/previous/dist --candidate path/to/candidate/dist`.

## Historical evidence

[26 Nov web rollback](../../../evidence/README.md#recovery-and-rollback-evidence).

## Limitations

Temporary SQLite and web-only swap.
