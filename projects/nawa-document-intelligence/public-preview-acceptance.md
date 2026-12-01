# NAWA public preview acceptance

**Run date** 1 December 2026, Asia/Dubai.

**Environment** Public Render Free preview of NAWA portal v0.6.6, deployed from private source revision `092cae08086777c99dbdfd0037784435e0c2e923`. The check used Playwright with Chrome on Windows, a fresh browser context, and the seeded analyst role. All reproduction steps below are available to public visitors.

## Results and reproduction

| Check | How to reproduce | Observed result |
| --- | --- | --- |
| Sign-in first | Open the [live preview](https://nawa-document-intelligence-demo.onrender.com/) in a private browser window. | Username and password fields, a masked password input, and the public demo credentials appeared. The dashboard was absent. |
| Incorrect credentials | Enter the displayed username with an incorrect password and submit. | The page displayed the incorrect-credentials error and the browser had no authenticated session. The API also returned HTTP 401 for omitted credentials and a wrong username. |
| Valid credentials | Enter the credentials shown on the sign-in page using the default analyst role. | The Overview link appeared and the session check succeeded. |
| Internal navigation | While signed in, open the [documents route](https://nawa-document-intelligence-demo.onrender.com/documents), then reopen the [homepage](https://nawa-document-intelligence-demo.onrender.com/). | Evidence library opened with the active session. The homepage opened at sign-in again. |
| Arabic sign-in labels | On the sign-in page, choose **العربية**. | The Arabic username and password labels appeared. |
| English sample | Open [English sample](https://nawa-document-intelligence-demo.onrender.com/samples/scanned-quotation-en.pdf). | HTTP 200, `application/pdf`, and a valid PDF signature. |
| Arabic sample | Open [Arabic sample](https://nawa-document-intelligence-demo.onrender.com/samples/scanned-quotation-ar.pdf). | HTTP 200, `application/pdf`, and a valid PDF signature. |

## Dashboard register follow-up

**Run date** 1 December 2026, Asia/Dubai. A separate Playwright run used Chrome on Windows, a fresh browser context, and the default analyst role on the same public preview.

| Check | How to reproduce | Observed result |
| --- | --- | --- |
| English register | On **Overview**, find **38 capabilities to build and verify**. In **Search the register**, enter `CURRENCY AND VAT`. Expect the quotation comparison entry. | All 38 list entries were visible before searching. The uppercase query returned exactly one result, **Compare quotations and check totals, currency and VAT**. |
| Arabic register | Use the header language switch, then search for `العملة والضريبة` in **بحث في السجل**. | The page switched to right-to-left, all 38 list entries were visible, and the query returned exactly one result, **مقارنة العروض والتحقق من الإجماليات والعملة والضريبة**. |
| Empty results and reset | Search for `nawa-no-match-3827` in English or `لايوجد٨٢٧` in Arabic, then clear the field. | Both views showed the localized no-results message. Clearing the search restored all 38 entries. |

These results cover the dashboard register and its search. Capability implementation and workspace-wide search require separate verification.

## Scope

The initial run checked public sign-in, session behavior, two labels, and delivery of the two bundled synthetic files. The sample check verified the response and PDF signature. Extraction accuracy, Arabic search, the review workflow, load, and recovery were outside this run. The [testing inventory](README.md) describes those areas and distinguishes them from this public check.
