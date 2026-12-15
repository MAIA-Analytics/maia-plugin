# MAIA plugin for Claude

[MAIA](https://www.maia-analytics.com) is a geospatial research engine for questions about places in the United States. Ask Claude in plain language, and it uses MAIA in one of two ways:

- **Search and lookup** answer in the chat, in seconds, from public records and third-party place listings: which parcels and businesses match your criteria, and what the records say about one address or parcel, each fact with its source. They cover San Francisco for now; see [what is covered](https://www.maia-analytics.com/docs/api/limits).
- **Projects** cover other counties and deeper research. MAIA's agent builds your answer as a map and a table, with owners, contacts or other details for each row, and you can open and share it in MAIA.

Which of these you have depends on your MAIA account. Claude uses the ones your account has.

## What the plugin contains

- **MAIA connector** (`.mcp.json`): connects Claude to MAIA's remote MCP server at `https://api.maia-analytics.com/mcp`. The first time you use it, Claude opens MAIA's sign-in page (OAuth). The plugin stores no credentials.
- **`maia` skill** (`skills/maia/SKILL.md`): tells Claude when to use MAIA, and which of your account's MAIA tools fits a question.

The plugin runs no local code, scripts or hooks.

## Example requests

- Which vacant, industrial-zoned lots in San Francisco are over half an acre?
- What are the zoning, lot size and flood zone of 2001 Mission St, San Francisco?
- Which bakeries in the Mission District, San Francisco, are open on Sundays?

## Data handling

The plugin sends your requests, and any file you ask Claude to import, to MAIA's server only. MAIA keeps the requests it receives, and stores your projects in your MAIA account. See the [privacy policy](https://www.maia-analytics.com/privacy) and [terms](https://www.maia-analytics.com/terms).

## Setup and support

Setup guide: <https://www.maia-analytics.com/install>. Support: support@maia-analytics.com.
