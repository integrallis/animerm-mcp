# Installing the animerm.ai MCP server

This is a hosted server. Do not clone, build or run anything.

1. Ask the user for their animerm.ai API key. It starts with `arm_`. If they don't have one, send them to https://animerm.ai to sign up and create a key on their account page.
2. Add this entry to the `mcpServers` object in the MCP settings file (`cline_mcp_settings.json` in Cline). Keep any servers that are already there.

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

3. Replace `arm_your_api_key_here` with the user's key.
4. Check the connection by calling `list_animation_presets`. It takes no arguments and does not create an export.

A 401 response means the key is missing or wrong, or that `Bearer ` is missing before it.
