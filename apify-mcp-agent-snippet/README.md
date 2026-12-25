# Apify MCP snippet: ATS jobs and podcast RSS tools for your agent

`.mcp.json` starts the official [Apify MCP server](https://github.com/apify/apify-mcp-server) with two Actors as tools:

- [neatline/ats-jobs-ai-extractor](https://apify.com/neatline/ats-jobs-ai-extractor) as `neatline--ats-jobs-ai-extractor`
- [neatline/podcast-rss-ai-pack](https://apify.com/neatline/podcast-rss-ai-pack) as `neatline--podcast-rss-ai-pack`

The server also adds four tools to read and stop runs.

## Setup

1. Install Node.js 22 or later.
2. Get an API token from Apify Console (Settings, then API & Integrations).
3. Set it in your shell: `export APIFY_TOKEN=...`
4. Copy `.mcp.json` into your project folder and start your agent there.

Claude Code fills in `${APIFY_TOKEN}` from your shell. If your MCP client does not expand variables, put the token in its private config and never commit it.

Telemetry is turned off with `--telemetry-enabled=false`. The server version is pinned to `0.25.3`.

## Example inputs

Ask your agent to call the tool with exactly this input.

### `neatline--ats-jobs-ai-extractor`

```json
{
  "companies": ["ashby:ramp"],
  "titleKeywords": ["engineer"],
  "maxJobs": 10,
  "aiEnrichment": false
}
```

### `neatline--podcast-rss-ai-pack`

```json
{
  "feedUrls": ["https://feeds.npr.org/510313/podcast.xml"],
  "maxEpisodes": 5,
  "aiContentPack": false
}
```

## Cost (Apify pay-per-event)

| Event | Price |
| --- | --- |
| Run start (both Actors) | $0.00005 |
| Job row | $0.0004 |
| AI fields for a job (`aiEnrichment: true`) | $0.015 extra |
| Episode row | $0.0005 |
| AI content pack for an episode (`aiContentPack: true`) | $0.050 extra |

The first example costs at most about $0.004, the second about $0.003. Prices can change. The Actor pages have the current ones.

## Tested

The server starts from this file and lists both tools with these input fields. The example inputs were checked against the Actor input schemas. No paid run was made.

MIT licence: see [`../LICENSE`](../LICENSE).
