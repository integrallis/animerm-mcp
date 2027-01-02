# animerm.ai MCP server

Ask your AI assistant for an animated diagram and get back a GIF or MP4. The assistant writes the [Mermaid](https://mermaid.js.org) code, and [animerm.ai](https://animerm.ai) animates it and returns a download link.

![Mermaid diagrams building step by step](assets/demo.gif)

This is a hosted server, so there is nothing to build or run. This repository holds the setup instructions and the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=animerm) entry. The server's code is not public.

- **URL:** `https://api.animerm.ai/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** sign in with your browser (OAuth), or send an API key as `Authorization: Bearer arm_...`
- **Claude directory:** [claude.ai/directory/animerm](https://claude.ai/directory/animerm)
- **Registry name:** `ai.animerm/animerm`

## Setup

Sign up at [animerm.ai](https://animerm.ai) first. Claude signs in with your browser, so it needs no API key.

### Claude (web and desktop)

Open [animerm.ai in the Claude directory](https://claude.ai/directory/animerm) and connect it. Sign in to animerm.ai and choose Allow.

### Claude Code

Run this, then type `/mcp` to sign in:

```bash
claude mcp add --transport http animerm https://api.animerm.ai/mcp
```

### Other clients

Create an API key on your animerm.ai account page. Keys start with `arm_`. Replace `arm_your_api_key_here` below with your key.

### VS Code

In `.vscode/mcp.json`. VS Code asks for the key when the server starts:

```json
{
  "servers": {
    "animerm": {
      "type": "http",
      "url": "https://api.animerm.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${input:animermApiKey}"
      }
    }
  },
  "inputs": [
    {
      "id": "animermApiKey",
      "type": "promptString",
      "description": "Enter your animerm.ai API key",
      "password": true
    }
  ]
}
```

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "animerm": {
      "url": "https://api.animerm.ai/mcp",
      "headers": {
        "Authorization": "Bearer arm_your_api_key_here"
      }
    }
  }
}
```

### Windsurf

Same as Cursor, with `serverUrl` in place of `url`.

### Cline

See [llms-install.md](llms-install.md).

## Tools

| Tool | What it does |
| --- | --- |
| `create_animated_diagram` | Renders Mermaid code as an animated GIF or MP4 and returns a download link |
| `list_animation_presets` | Lists the available animations |
| `get_export_status` | Checks an export that is still running |

`create_animated_diagram` takes `mermaid_code`, and optionally `animation_preset`, `output_format` (`gif` or `mp4`) and `resolution` (`720p` or `1080p`).

## Things to ask for

- "Create a flowchart of a user login with email and password validation, and animate it."
- "Take this sequence diagram and reveal it step by step as a GIF."
- "Draw a state diagram for an order processing system and export it."

## Cost

A new account has 10 free credits, and exports use credits. Free exports are GIFs with a watermark. MP4, 1080p and some animations need a paid plan. See [pricing](https://animerm.ai/pricing).

## Help

Setup guide: [animerm.ai/mcp](https://animerm.ai/mcp). Questions: [support@animerm.ai](mailto:support@animerm.ai) or an issue in this repository. Never post your API key in an issue.
