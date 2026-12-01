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

## Workspace search follow-up

**Run date** 1 December 2026, Asia/Dubai. This separate Playwright run used Chrome on Windows and the seeded analyst role on the same public preview. Open the search in the portal header for these checks.

| Check | Query | Observed result |
| --- | --- | --- |
| English page | `doCuMenTs` | The **Documents** page appeared. |
| English case | `Cloud infrastructure renewal` | The seeded case appeared with reference `PR-2026-1001`. |
| English document | `Supplier due diligence` | **Supplier due diligence checklist** appeared. |
| English empty results | `d9z-nawa-search-nomatch` | **No results found** appeared. Pressing Escape closed the dialog. |
| Arabic document | Switch to Arabic and enter `المشتريات التجريبي`. | The seeded Arabic document **دليل المشتريات التجريبي** appeared. |
| Arabic page | In Arabic, enter `المستندات`. Then enter `Documents`. | The Arabic page label returned no matching page. The English term returned the translated page link, which opened the documents route. |

The page-name gap is reproduced. Source inspection at the deployed revision found that page matching uses English navigation labels, while displaying translated labels. This run exercised navigation names and seeded record titles. Full-text retrieval and the quotation review workflow were outside its scope.

## Bilingual workspace search fix

**Run date** 1 December 2026, Asia/Dubai. Render deployed preview revision `c69aaf9e540b056103e98c9977b15ead95f7a7f8`. The earlier Arabic page-name gap was reproduced on the preceding revision and is retained above as historical evidence.

Page search now indexes the English and Arabic navigation labels in both interface languages. Playwright in Chrome on Windows verified the behavior against a local Docker build and the public Render preview.

- On the English interface, `doCuMenTs` and `المستندات` both found **Documents**. The case reference `PR-2026-1001` and the query `Supplier due diligence` still found the expected seeded records.
- On the Arabic interface, `Documents` and `المستندات` both found **المستندات**. Selecting the result opened the documents page. `المشتريات التجريبي` still found the seeded Arabic document.
- A separate live sign-in smoke check verified that incorrect credentials were rejected, the published demo credentials opened the dashboard, and the documents route retained the session.

The search check covers page labels, case references, and document titles. Full-text retrieval and the full quotation review workflow were outside this run.

## Scope

The initial run checked public sign-in, session behavior, two labels, and delivery of the two bundled synthetic files. The sample check verified the response and PDF signature. Extraction accuracy, Arabic search, the review workflow, load, and recovery were outside this run. The [testing inventory](README.md) describes those areas and distinguishes them from this public check.
