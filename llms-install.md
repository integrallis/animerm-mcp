# Installing the animerm.ai MCP server

This is a hosted server. Do not clone, build or run anything.

## 1. Get the key

Ask the user for their animerm.ai API key. It starts with `arm_`. If they don't have one, send them to https://animerm.ai to sign up and create a key on their account page.

## 2. Add the server

**Cline CLI.** If the `cline` command is available, run this with the user's key. Do not edit any file by hand:

```bash
cline mcp add animerm https://api.animerm.ai/mcp --transport streamableHttp --header "Authorization: Bearer arm_your_api_key_here" --yes
```

**Cline in an editor.** Open MCP Servers, Configure, Configure MCP Servers. That opens the settings file, `cline_mcp_settings.json`. Add this entry under `mcpServers` and keep any servers that are already there:

```json
{
  "mcpServers": {
    "animerm": {
      "type": "streamableHttp",
      "url": "https://api.animerm.ai/mcp",
      "headers": {
        "Authorization": "Bearer arm_your_api_key_here"
      }
    }
  }
}
```

## 3. Check it

Cline loads the tools when a session starts, so they are not available in the session that added the server. Setup is finished once the server is added. Tell the user to start a new session and ask: "List the animerm animation presets." That calls `list_animation_presets`, which does not create an export.

A 401 response means the key is missing or wrong, or that `Bearer ` is missing before it.
