# otfPdf

Custom JavaScript that turns a Webflow form into a filled, signed PDF and submits it through Getform.

Built as a fixed-scope client project (Sep 2025) on top of an existing codebase, and still running in production.

## What it does

- Collects the values a user enters in a multi-part Webflow form, including a dynamic table of debts.
- Fills the client's PDF template with those values in the browser.
- Adds the user's signature to the document.
- Submits the form together with the generated PDF to Getform, so the client receives a ready document for every submission.

## Structure

| File | Purpose |
| --- | --- |
| `handler.js` | Main form flow: PDF generation and signature handling |
| `handler-cb.js` | Callback variant of the form handler |
| `mainObject.js` | Maps form fields to the PDF |
| `debt-table.js` | Dynamic debt table: add and remove rows, collect values |
| `mypdf.js` | Loads the PDF template from its hosted URL |
| `theLib.js` | Bundled PDF library |
| `AlertBox.js` | User-facing messages and validation alerts |
| `requestSubmitPolyfill.js` | `requestSubmit()` support for older browsers |
| `pdf/editor.js` | PDF editor: places form values onto the template |
| `pdf/signatureBox.js` | Signature pad: draws the user's signature and adds it to the PDF |

## Why custom code

Webflow forms can't generate documents on their own, and the client wanted a signed PDF per submission without adding a backend. The workflow runs fully in the browser and plugs into the client's existing Webflow site and Getform setup.

## Client feedback

> "What impressed me most was his ability to step into someone else's codebase, quickly get up to speed, and deliver a clean, reliable solution without cutting corners. Everything he implemented worked seamlessly and exactly as intended."
