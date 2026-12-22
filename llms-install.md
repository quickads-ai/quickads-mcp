# Installing QuickAds MCP (for AI agents such as Cline)

QuickAds is a hosted remote MCP server. Nothing to clone, build or run locally, and no API key.

## 1. Pick a server

| Name | URL | What it does |
|---|---|---|
| `quickads-discover` | `https://api.brandbooster.ai/mcp-discover` | Ad research only: real ads from Meta, TikTok, YouTube, LinkedIn and more, competitors, breakdowns, transcripts. Free with a QuickAds account. |
| `quickads` | `https://api.brandbooster.ai/mcp-quickads` | Ad research plus image and video ad creation. Creation uses plan credits; costs are shown before generation. |

If the user did not say which, use `quickads-discover`.

## 2. Add it to the MCP settings

For Cline, add one entry to `cline_mcp_settings.json`, keeping any servers already there:

```json
{
  "mcpServers": {
    "quickads-discover": {
      "type": "streamableHttp",
      "url": "https://api.brandbooster.ai/mcp-discover"
    }
  }
}
```

Transport is Streamable HTTP. Do not add headers, tokens or environment variables.

## 3. Sign in

Auth is OAuth 2.1 with dynamic client registration and PKCE. The first time a tool runs, the client opens the QuickAds sign-in page in the browser. The user signs in (or creates a free account); no key is copied anywhere.

## 4. Check it works

Ask: "Show me Nike's ads in the QuickAds library." A list of ads means it is connected. A sign-in prompt means step 3 is still pending.

## Help

- Setup for other clients: [README](README.md)
- Plans and credits: https://www.quickads.ai/pricing
- Support: support@quickads.ai
