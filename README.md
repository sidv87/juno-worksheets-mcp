# Juno Worksheets MCP server

[![Juno Worksheets MCP connector](https://glama.ai/mcp/connectors/com.junoworksheets/worksheets/badges/score.svg)](https://glama.ai/mcp/connectors/com.junoworksheets/worksheets)

[Juno Worksheets](https://junoworksheets.com) makes custom printable worksheet packs for kids from TK to 8th grade. A parent or teacher texts Juno a grade and what the kid loves (or this week's class topic) and gets back a printable PDF pack.

This is the public, hosted MCP server for Juno. It lets an AI assistant explain Juno, show what a pack covers for a grade, list sample packs, share pricing, and give a parent or teacher the exact text message to send.

> **This repository contains documentation only.** The server is hosted by Juno Worksheets; there is nothing to install, build or run. Point your MCP client at the URL below.

## Endpoint

| | |
|---|---|
| URL | `https://mcp.junoworksheets.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Behavior | Read-only. The server sends nothing and stores nothing. |
| Official MCP Registry name | `com.junoworksheets/worksheets` |

## Tools

All five tools are read-only and idempotent (`readOnlyHint: true`, `destructiveHint: false`).

| Tool | Inputs | Returns |
|---|---|---|
| `describe_juno` | none | What Juno Worksheets is: what it does, how to start, what makes it different, pricing, privacy and links. |
| `get_grade_info` | `grade` (required): TK, K, or 1 through 8 | What a Juno pack usually covers for that grade, how pages are laid out for that age, sample packs for the grade and the grade page link. |
| `list_sample_worksheets` | `grade` (optional) | Public sample worksheet packs: title, grade, what's inside, preview image and PDF link. |
| `get_pricing` | none | Juno Worksheets plans and prices. |
| `start_pack_request` | `role` (required: `parent` or `teacher`), `grade`, `interests`, `focus`, `teacher_name` | The exact text message, plus a tap-to-text `sms:` link, that a parent or teacher sends to Juno to get a custom pack. Nothing is sent or stored; the person sends the text from their own phone. Do not pass phone numbers or emails. |

The server also exposes one resource: [`llms.txt`](https://junoworksheets.com/llms.txt), a summary of Juno for AI assistants.

## Install

### Claude Code

```bash
claude mcp add --transport http juno-worksheets https://mcp.junoworksheets.com/mcp
```

### Claude (claude.ai and Claude Desktop)

Claude Desktop's `claude_desktop_config.json` only launches local servers, so add Juno as a custom connector instead:

1. Open **Customize → Connectors**.
2. Click **+ Add → Add custom connector**.
3. Name: `Juno Worksheets`. URL: `https://mcp.junoworksheets.com/mcp`.
4. Authentication: none.

### Cursor

Add to `.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for all projects:

```json
{
  "mcpServers": {
    "juno-worksheets": {
      "url": "https://mcp.junoworksheets.com/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "juno-worksheets": {
      "type": "http",
      "url": "https://mcp.junoworksheets.com/mcp"
    }
  }
}
```

Or from a terminal:

```bash
code --add-mcp '{"name":"juno-worksheets","type":"http","url":"https://mcp.junoworksheets.com/mcp"}'
```

### Cline

In the Cline panel open **MCP Servers → Remote Servers**, enter the name `juno-worksheets`, the URL `https://mcp.junoworksheets.com/mcp`, and choose **Streamable HTTP**. Or add this to `cline_mcp_settings.json` (**MCP Servers → Configure → Configure MCP Servers**):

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

`type` must be exactly `streamableHttp`; without it Cline falls back to legacy SSE, which this server does not use.

### Windsurf

In Cascade's MCP menu choose **Open MCP config file**, add the entry below to `mcp_config.json`, save, then press refresh in the MCP panel:

```json
{
  "mcpServers": {
    "juno-worksheets": {
      "serverUrl": "https://mcp.junoworksheets.com/mcp"
    }
  }
}
```

### Other clients

Any client that supports remote Streamable HTTP servers can use the URL `https://mcp.junoworksheets.com/mcp` with no authentication. A sample config is in [`mcp.json`](mcp.json).

## Example prompts

- "What is Juno Worksheets?"
- "What would a 3rd grade pack from Juno cover?"
- "Show me sample kindergarten worksheets from Juno."
- "How much does Juno cost?"
- "Help me ask Juno for a 2nd grade pack about trains."
- "I'm a teacher. Write the text I'd send Juno for a kindergarten pack on letter sounds."

## Links

- Website: https://junoworksheets.com
- How it works: https://junoworksheets.com/how-it-works
- Privacy: https://junoworksheets.com/privacy
- Terms: https://junoworksheets.com/terms
- Contact: https://junoworksheets.com/contact · hello@junoworksheets.com
- Official MCP Registry entry: [`com.junoworksheets/worksheets`](https://registry.modelcontextprotocol.io/v0/servers?search=junoworksheets) (see [`server.json`](server.json))
- Glama: https://glama.ai/mcp/connectors/com.junoworksheets/worksheets

## License

The documentation in this repository is released under the [MIT License](LICENSE). The Juno Worksheets service and its content are covered by the [terms](https://junoworksheets.com/terms).
