# Installing Arca Life Sciences in an MCP client

Arca Life Sciences is a hosted remote MCP server. There is nothing to clone, build or run locally. Sign in to Arca Platform or use a [Platform key](https://platform.arca.inc/keys) before your first search. New Search connector accounts get $5 once. When that credit runs out, add prepaid credit in [Platform Billing](https://platform.arca.inc/billing#search-credit) to continue at $12 per 1,000 searches. Listing datasets and reading records are free.

Add this server to the client's MCP settings (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "arca-life-sciences": {
      "type": "streamableHttp",
      "url": "https://app.arca.inc/api/public/mcp"
    }
  }
}
```

If the client only supports local (stdio) servers, use the `mcp-remote` bridge instead:

```json
{
  "mcpServers": {
    "arca-life-sciences": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.arca.inc/api/public/mcp"]
    }
  }
}
```

To check it works, call `list_datasets` with no arguments. To run a metered search after signing in, call `search_papers` with `{"query": "GLP-1 cardiovascular outcomes"}`.

Docs: https://www.arca.inc/mcp
