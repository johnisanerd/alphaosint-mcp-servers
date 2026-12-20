# Baidu Search MCP server

Registry name: `io.github.johnisanerd/baidu-search`. Maintained by AlphaOSINT (Apify developer `johnvc`, GitHub `johnisanerd`).

## What it does

Run Baidu web searches with device, location and time filters and get organic results and related search features as structured rows, paginated.

## When to use it

Baidu is the main search engine in mainland China and ranks very differently from Google. Use it for China SEO, market research and monitoring Chinese-language coverage.

## How it works

The server runs on Apify's hosted MCP endpoint, so there is nothing to install or host. Its URL pins one Actor with `?tools=johnvc/Baidu-Search-Scraper`. The Actor is a multi-tenant Server Actor, so the endpoint gives your agent one tool, `johnvc--Baidu-Search-Scraper`, that sends a single HTTP request to the Actor's server interface and returns the JSON response, usually within seconds. Each request handles one item and starts no run in your account. The agent can't start other Actors through this URL.

To also run the Actor in batch, with many items per run and the full input listed below, use `https://mcp.apify.com/?tools=call-actor,johnvc/Baidu-Search-Scraper`. It adds Apify's `call-actor` tool, which can start any Actor your Apify account allows. For general access to the whole Apify Store, use `https://mcp.apify.com` without the `tools` parameter.

## Pricing

Each request through `johnvc--Baidu-Search-Scraper` is charged to your Apify account at the Actor's prices and starts no run. A batch run through `call-actor` runs the Actor `johnvc/Baidu-Search-Scraper` on your account at the same prices:

| Charge | Price (USD) | What it covers |
|---|---|---|
| Search Start | $0.012 | One-time setup fee per Actor run |
| Page Processed | $0.02 | Fee per page of search results processed. This returns a single page of search results. |

Free-plan rates as of 2026-12-19; paid Apify plans pay less per event. Batch runs also bill a token amount per run start and stored row ($0.00001). Current prices are on the Actor's page: https://apify.com/johnvc/Baidu-Search-Scraper

## Endpoint

- Transport: Streamable HTTP
- URL: `https://mcp.apify.com/?tools=johnvc/Baidu-Search-Scraper` (the server tool only)
- URL with batch runs: `https://mcp.apify.com/?tools=call-actor,johnvc/Baidu-Search-Scraper`
- Auth: Apify OAuth (opens on first use), or the header `Authorization: Bearer <APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)

## Setup

**Claude Code**

```bash
claude mcp add --transport http baidu-search "https://mcp.apify.com/?tools=johnvc/Baidu-Search-Scraper"
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "baidu-search": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=johnvc/Baidu-Search-Scraper"
    }
  }
}
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "baidu-search": {
      "url": "https://mcp.apify.com/?tools=johnvc/Baidu-Search-Scraper"
    }
  }
}
```

**Claude Desktop**: Settings → Connectors → Add custom connector, and paste the URL. Older versions without remote connectors can bridge through `mcp-remote` in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "baidu-search": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?tools=johnvc/Baidu-Search-Scraper"
      ]
    }
  }
}
```

For batch runs, put the URL with batch runs in the same places.

## Tools

| Tool | What it does |
|---|---|
| `johnvc--Baidu-Search-Scraper` | Sends one HTTP request to the Actor's server interface (operations below) and returns the JSON response. Charged per event; starts no run. |

With the URL with batch runs, Apify also adds:

| Tool | What it does |
|---|---|
| `call-actor` | Runs the Actor (or another Actor) with an input such as the batch input below. |
| `get-actor-run` | Status of a run started by `call-actor`. |
| `get-dataset-items` | Reads a run's result rows. |
| `get-key-value-store-record` | Reads a record a run stored. |
| `abort-actor-run` | Stops a run. |

### Parameters of `johnvc--Baidu-Search-Scraper`

The tool takes `method`, `path`, and optionally `query` (query parameters by name) and `body` (a JSON body, POST only). The Actor documents these operations:

| Method | Path | What it does |
|---|---|---|
| `GET` | `/search` | One Baidu search |
| `POST` | `/search` | One Baidu search (JSON body) |

Query parameters of `GET /search`:

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | yes | The search term to search for on Baidu. |
| `device` | string |  | The device type to simulate for the search. |
| `localization` | integer |  | Language filter for results. 1 = All languages (default), 2 = Simplified Chinese only, 3 = Traditional Chinese only. |
| `page` | integer |  | The starting page number for search results (default: 1). |
| `num_results` | integer |  | Number of results to retrieve per page (max 50, default: 10). |
| `time_period` | string |  | Filter results by date range using Unix timestamps. Format: 'stf=START_UNIX,END_UNIX\|stftype=1'. Example for last 7 days: 'stf=1748994000,1749600000\|stftype=1'. Leave blank to get results from all dates. |
| `max_pagination` | integer |  | Pages to fetch, 1 to 3 over HTTP (default 1). Each page is one row and one page_processed charge. For more pages, or no limit, start a normal Actor run. |


### Batch input (for `call-actor`)

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `query` | string | yes | `"python tutorial"` | The search term to search for on Baidu. |
| `device` | string: desktop, mobile, tablet |  | `"desktop"` | The device type to simulate for the search. |
| `localization` | integer |  | `1` | Language filter for results. 1 = All languages (default), 2 = Simplified Chinese only, 3 = Traditional Chinese only. |
| `page` | integer |  | `1` | The starting page number for search results (default: 1). |
| `num_results` | integer |  | `10` | Number of results to retrieve per page (max 50, default: 10). |
| `time_period` | string |  |  | Filter results by date range using Unix timestamps. Format: 'stf=START_UNIX,END_UNIX\|stftype=1'. Example for last 7 days: 'stf=1748994000,1749600000\|stftype=1'. Leave blank to get results from all dates. |
| `max_pagination` | integer |  | `3` | Maximum number of pages to fetch (0 = no limit, default: 3 to avoid too many requests). |
| `output_file` | string |  |  | Optional filename to save results. If not provided, will auto-generate based on query and parameters. |

### Example

Ask the agent in plain language, or call `johnvc--Baidu-Search-Scraper` with arguments such as:

```json
{
  "method": "GET",
  "path": "/search",
  "query": {
    "query": "python tutorial"
  }
}
```

A batch run through `call-actor` takes the Actor and its input:

```json
{
  "actor": "johnvc/Baidu-Search-Scraper",
  "input": {
    "query": "python tutorial"
  }
}
```

### Output

The server tool's JSON response carries result rows with these fields (batch runs write the same rows):

| Field | Type | Description |
|---|---|---|
| `query` | string | The search term submitted to Baidu. |
| `device` | string | Device used for the search: desktop, mobile, or tablet. |
| `localization` | integer | Language filter. 1=All, 2=Simplified Chinese, 3=Traditional Chinese. |
| `page` | integer | First page of results fetched. |
| `num_results` | integer | Number of results requested per page. |
| `max_pagination` | integer | Maximum pages fetched (0 = unlimited). |
| `pages_processed` | integer | Result pages fetched so far: each row counts the pages delivered up to and including its own page, so the last row holds the run's total. The final run totals (pages_processed, total_results_found, search_metadata and p… |
| `total_results_found` | integer | Organic results returned so far: each row counts the results of the pages delivered up to and including its own page, so the last row holds the run's total. |
| `search_timestamp` | string | ISO 8601 timestamp of when the search was executed. |
| `search_metadata` | object | Run configuration and pagination summary. |
| `pagination_info` | object | Details about pages fetched: total pages, current page, limit reached. |
| `organic_results` | array | List of organic search results with title, URL, snippet, position, and rich data. |
| `answer_box` | array | Direct answer results shown above organic listings. |
| `related_videos` | array | Video results shown on the search page. |
| `people_also_search_for` | array | Related query suggestions shown by Baidu. |
| `related_searches` | array | Related search queries listed at the bottom of the page. |
| `top_searches` | array | Trending search terms surfaced by Baidu. |
| `time_period` | string | Unix timestamp range filter used for the search, if any. |

## Data source and terms

Baidu public search results, collected by scraping. The server returns the data as published at the time of the call. You are responsible for using it in line with the source's terms and the laws that apply to you. AlphaOSINT is not affiliated with the source.

## Links

- Actor on Apify: https://apify.com/johnvc/Baidu-Search-Scraper
- Docs page: https://alphaosint.com/mcp/baidu-search/
- All AlphaOSINT MCP servers: [index](../../README.md)
