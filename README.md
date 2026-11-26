# otfPdf

Custom JavaScript that turns a multi-step Webflow form into a filled, signed PDF application and submits it, with all supporting documents, through Getform.

Built as a fixed-scope client project (Sep 2025) on top of an existing codebase, and still running in production.

## What it does

- **Multi-step form:** a Webflow slider form where each step checks its required fields before the user can move on.
- **Smart document requirements:** the list of documents to upload (bank statements, tax returns, debt schedule, balance sheet, P&L) changes with the amount requested.
- **Debt schedule:** an editable table (creditor, payment amount, frequency, interest rate, maturity date) that is exported to PDF and attached to the submission.
- **PDF application:** form values are written onto the client's PDF template in the browser with pdf-lib.
- **Signature:** the user signs on a signature pad or clicks to accept, and the signature is placed on the PDF before it can be uploaded.
- **Upload limits:** a shared 25 MB budget across all attachments, recalculated as files are added.
- **Submission:** everything is sent to Getform in one request, with success, error and redirect handling.

## Structure

| File | Purpose |
| --- | --- |
| `handler.js` | Main form flow: steps, validation, document logic, signing and submission |
| `handler-cb.js` | Callback variant of the form handler |
| `mainObject.js` | Maps form fields to positions on the PDF |
| `mypdf.js` | Loads the PDF template and writes text and images onto it |
| `debt-table.js` | Debt schedule table (Tabulator) and its PDF export |
| `theLib.js` | Bundled pdf-lib |
| `AlertBox.js` | User-facing messages and validation alerts |
| `requestSubmitPolyfill.js` | `requestSubmit()` support for older browsers |
| `pdf/editor.js` | PDF editor: places form values onto the template |
| `pdf/signatureBox.js` | Signature pad: draws the user's signature and adds it to the PDF |

## Why custom code

Webflow forms can't generate documents on their own, and the client wanted a complete, signed application per submission without adding a backend. The workflow runs fully in the browser and plugs into the client's existing Webflow site and Getform setup.

## Client feedback

> "What impressed me most was his ability to step into someone else's codebase, quickly get up to speed, and deliver a clean, reliable solution without cutting corners. Everything he implemented worked seamlessly and exactly as intended."
