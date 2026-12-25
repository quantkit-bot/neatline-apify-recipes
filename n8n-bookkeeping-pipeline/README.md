# n8n bookkeeping pipeline: invoices and statements to Xero or QuickBooks Online CSV

`workflow.json` runs two Apify Actors and downloads their CSV files:

- [neatline/invoice-receipt-accounting-extractor](https://apify.com/neatline/invoice-receipt-accounting-extractor) (bills)
- [neatline/bank-statement-csv-normalizer](https://apify.com/neatline/bank-statement-csv-normalizer) (bank and card statements)

Only rows that pass the arithmetic check go into a CSV. A CSV is "Xero-style" or "QuickBooks-style": review it before you import it.

## Setup

1. In n8n, import `workflow.json`.
2. Create a **Header Auth** credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`.
3. Select that credential in the four HTTP Request nodes.
4. Open **Configure jobs** and set:
   - `invoiceUrls`: public links to invoices or receipts
   - `statementUrls`: public links to statements (empty by default, so the bank job is skipped)
   - `format`: `xero` or `qbo`
   - `maxChargeUsd`: hard cost cap for each Actor run
5. Run the workflow. The CSV files are in the output of **Download CSV**. Add a Drive, email or disk node after it to keep them.

If **No verified rows** runs, no document passed the check. Open `summary` on that item to see why.

## Privacy

`aiExtraction` is on: scanned pages, images and files that cannot be read as text are sent to Google Vertex AI. Set it to `false` in **Configure jobs** to stop this. Document links must be public, so use only files you may share that way.

## Cost (Apify pay-per-event)

| Event | Invoices | Statements |
| --- | --- | --- |
| Run start | $0.00005 | $0.00005 |
| Document or statement, text layer | $0.004 (up to 3 pages) | $0.020 (up to 5 pages) |
| Document read by AI | $0.020 first page, $0.008 each further page | $0.020 (up to 5 pages) |
| Extra page | $0.001 (text layer, page 4 on) | $0.002 (page 6 on) |
| CSV file | $0.005 | $0.005 |

Prices can change. The Actor pages have the current ones.

## Tested

Imported and run in n8n 2.50.20 and 3.7.6 against a local stand-in for the Apify API. It has not been run against the live Actors.

MIT licence: see [`../LICENSE`](../LICENSE).
