# Installing the Juno Worksheets MCP server (for Cline and other AI agents)

This is a hosted, remote MCP server. There is nothing to clone, build, install or run, and no API key or environment variable is needed.

## Steps

1. Do not clone this repository or run any command; it contains documentation only.
2. Add this entry under `mcpServers` in Cline's `cline_mcp_settings.json` (keep any existing servers):

```json
{
  "mcpServers": {
    "juno-worksheets": {
      "type": "streamableHttp",
      "url": "https://mcp.junoworksheets.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

   - `type` must be exactly `streamableHttp` (camelCase). If it is missing, Cline uses legacy SSE and the connection fails.
   - Do not add `headers`; the server needs no authentication.

3. Save the file. Cline reconnects automatically. The server should show 5 tools: `describe_juno`, `get_grade_info`, `list_sample_worksheets`, `get_pricing`, `start_pack_request`.
4. Verify by calling `describe_juno` (no arguments). It returns a short description of Juno Worksheets with links.

## Notes

- All tools are read-only. `start_pack_request` only builds a text message for the user to send themselves; it sends nothing and stores nothing.
- Never pass phone numbers or email addresses to any tool.
- Troubleshooting: an HTTP 405 on GET is expected; the endpoint accepts JSON-RPC over POST (Streamable HTTP).
