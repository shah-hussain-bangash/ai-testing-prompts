# NAWA Document Intelligence testing inventory

Reviewed on **30 November 2026**; public evidence rechecked on **1 December 2026**. This inventory covers implemented tests and checks in two NAWA codebases. The review inspected source, configuration and existing evidence. No tests were rerun for this inventory. All results cited below are historical.

- **Public Python quotation demo** at [default-branch revision `bd59270`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/tree/bd59270b264e12eb2547a106fef5eb15af70269e). Run its commands in the public repository.
- **Full NAWA portal** at local release **v0.6.6**, including follow-up changes through 30 November. The local source had no Git metadata. The published [portal snapshot `6ab697b`](https://github.com/shah-hussain-bangash/nawa-document-intelligence/tree/6ab697bf155ee9ef61deae7cecf81382718c846e/portal) is older and lives under `portal/` at that revision. A linked portal source path identifies a file available in that snapshot. Plain paths describe files in the newer local source. Replaying the newer checks requires that local release source.

Each existing test suite or check has one folder. A suite keeps its original individual test cases together. [Historical evidence](evidence/README.md) summarizes local reports without publishing private paths, identities, configuration or raw diagnostics.

## Browse the tests

| Group | Existing suites and checks |
| --- | ---: |
| [Public Python demo](automated/python-demo/README.md) | 17 |
| [Portal CI and build checks](automated/portal-ci/README.md) | 3 |
| [Portal pytest suites](automated/portal-pytest/README.md) | 39 |
| [Portal browser journeys](automated/browser-journeys/README.md) | 12 |
| [Portal browser and accessibility audits](automated/browser-audits/README.md) | 20 |
| [Portal evaluation and operational rehearsals](automated/portal-rehearsals/README.md) | 17 |
| [Documented manual checks](manual/README.md) | 5 |

[Shared setup](setup.md) · [Historical evidence](evidence/README.md) · [Planned acceptance](planned/README.md)

The inventory contains **113** documented suites and checks. The planned acceptance page lists pending work separately.

## Later published test evidence

[Additional local synthetic browser, identity, quotation and recovery checks](evidence/README.md#additional-published-synthetic-checks--30-november1-december-2026) were published after the original inventory. They are recorded separately from the 113-suite count above. The linked timed review study remains planned.
