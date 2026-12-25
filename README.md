# Neatline Apify Automation Recipes

MIT-licensed integration templates for running [Neatline](https://apify.com/neatline) pay-per-event Apify Actors in n8n workflows and MCP-compatible AI agents.

## Included Recipes

| Recipe | What it does | Entrypoint |
|---|---|---|
| [**`n8n-bookkeeping-pipeline`**](./n8n-bookkeeping-pipeline/) | n8n webhook workflow that normalizes invoices, receipts, and bank/card statements into Xero/QBO-ready CSV exports (`reconciled === true` gate) | [`workflow.json`](./n8n-bookkeeping-pipeline/workflow.json) |
| [**`apify-mcp-agent-snippet`**](./apify-mcp-agent-snippet/) | Drop-in MCP client configuration exposing Neatline extraction and normalization Actors to Claude Code, Cursor, or Antigravity via `mcp.apify.com` | [`.mcp.json`](./apify-mcp-agent-snippet/.mcp.json) |

## Neatline Apify Actors

| Actor | Purpose | Apify Store |
|---|---|---|
| **Invoice & Receipt Accounting Extractor** (`neatline/invoice-receipt-accounting-extractor`) | Extract invoices/receipts into structured JSON + integer-cent verified QBO/Xero CSVs | https://apify.com/neatline/invoice-receipt-accounting-extractor |
| **Bank & Card Statement CSV Normalizer** (`neatline/bank-statement-csv-normalizer`) | Reconcile bank/card PDFs and images with per-row running-balance verification and CSV export | https://apify.com/neatline/bank-statement-csv-normalizer |
| **ATS Jobs AI Extractor** (`neatline/ats-jobs-ai-extractor`) | Structured job-board extraction across Greenhouse, Lever, Ashby, SmartRecruiters, and Workable with optional AI enrichment | https://apify.com/neatline/ats-jobs-ai-extractor |
| **Podcast RSS & Transcript AI Pack** (`neatline/podcast-rss-ai-pack`) | Parse RSS/Atom + `<podcast:transcript>` feeds with optional AI summaries, quotes, and show-note packs | https://apify.com/neatline/podcast-rss-ai-pack |

## Requirements & Security

- An Apify account token (`APIFY_TOKEN`) supplied via your own secret manager or environment variable.
- Keep secrets out of workflow exports and `.mcp.json` files (`.mcp.json` uses `${APIFY_TOKEN}` env substitution).

## License

[MIT](./LICENSE) — Copyright (c) 2026 Neatline Data.
