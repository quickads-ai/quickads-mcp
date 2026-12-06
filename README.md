# QuickAds MCP

QuickAds connects your AI assistant to ad research and ad production in one remote MCP server.

- **Research:** search ads that already ran, see a brand's ad mix at a glance, find competitors and similar ads, and get a breakdown and transcript of any ad.
- **Create:** make image ads from templates or reference ads, and videos from templates, clips and storyboards.

This repository holds documentation only. QuickAds is a hosted service; no source code is published here.

## Servers

| Server | URL | What it includes |
|---|---|---|
| QuickAds | `https://api.brandbooster.ai/mcp-quickads` | Ad research + image ads + video |
| QuickAds Discover | `https://api.brandbooster.ai/mcp-discover` | Ad research only |

- Transport: Streamable HTTP
- Auth: OAuth 2.1 (dynamic client registration, PKCE). You sign in with your QuickAds account in the browser. No API key.
- Official MCP Registry: `ai.brandbooster.api/quickads` and `ai.brandbooster.api/quickads-discover`

## Connect

**Claude (claude.ai or desktop)**
Settings → Connectors → Add custom connector → paste one of the URLs above → Connect → sign in to QuickAds → Allow.

**Claude Code**
```bash
claude mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads
```
Then run `/mcp` inside Claude Code and choose Authenticate.

**ChatGPT**
Search for "Quickads" in ChatGPT's plugins, then select Install plugin and sign in.

**Cursor** (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "quickads": { "url": "https://api.brandbooster.ai/mcp-quickads" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)
```json
{
  "servers": {
    "quickads": { "type": "http", "url": "https://api.brandbooster.ai/mcp-quickads" }
  }
}
```

**Gemini CLI**
```bash
gemini extensions install https://github.com/quickads-ai/quickads-mcp
```
Then run `/mcp auth quickads` inside Gemini CLI and sign in to QuickAds in the browser.

## Tools

**Ad research (both servers)**
Search ads · Load more ads · Find similar ads · Brand ad snapshot · Find competitor brands · List search filters · Pick a brand · Get ad details · Analyze an ad · Get ad transcript

**Image ads (QuickAds server)**
Browse ad templates · Create an ad from a template · Create an ad from a reference ad · Create ad variations · Get product details from a URL · Pick product images from a URL · Upload a reference ad · Browse my recent ads · Pick a color · Show image ad result · Search avatar references · Get avatar shots · Browse all avatars

**Video (QuickAds server)**
List video models · Check video credits · Build a storyboard · Generate a video · Generate a video clip · Edit a video clip · Extend a video clip · Check generation status · Recommend video templates · Create a video from a template · Transcribe a video · Create a character sheet · Create a product sheet · Generate storyboard frames · Generate a storyboard frame · Edit a reference sheet · Preset avatars · Add a reference image · Add a reference video clip · Search stock images · Pick images from a website · Upload images · Upload an asset · Get an upload link · Get my recent uploads · Show a video · Show video clips · Get trending hooks

## Example prompts

- "Show me Nike's ad snapshot."
- "Find skincare video ads on TikTok from the last 30 days."
- "Who are the closest competitors to this brand, and what are they running?"
- "Analyze this ad and give me its transcript."
- "Make three image ad variations for this product page: https://example.com/product."
- "Check my video credits, then build a 15-second storyboard for https://example.com/product."

## Accounts and credits

You need a QuickAds account, and you can create one during sign-in. Research tools work on any account. Image and video generation use your QuickAds plan's credits; image generation over MCP needs a paid plan. Plans and pricing: https://www.quickads.ai

## Troubleshooting

**Sign-in fails or the browser does not come back**
Remove the QuickAds connector, add it again with the same URL, and sign in to QuickAds when the browser opens. Make sure pop-ups are allowed for your AI client.

**"Your QuickAds sign-in is out of date"**
Sign out of QuickAds, sign in again, then reconnect the connector.

**Some tools are missing**
Disconnect and reconnect the connector so your client reloads the tool list. Check that you used the right URL: `/mcp-discover` has ad research only, and `/mcp-quickads` adds image ads and video.

**A search comes back empty**
The QuickAds library may not have ads for that query yet. Remove a filter, widen the date range, or ask for fresh ads from the platform. A live search can take up to a minute.

**Image or video generation is refused**
Generation uses your QuickAds plan's credits, and image generation over MCP needs a paid plan. Ask your assistant to check your video credits, or see https://www.quickads.ai for plans.

**Still stuck?**
Email support@quickads.ai with the prompt you used, the time it happened and the error message you saw.

## Links

- Website: https://www.quickads.ai/mcp
- Privacy policy: https://www.quickads.ai/privacy-policy
- Terms of use: https://www.quickads.ai/terms-of-use
- Support: support@quickads.ai

## License

Documentation only. QuickAds is proprietary software operated as a hosted service. See [LICENSE](LICENSE).
