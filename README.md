# QuickAds MCP: search competitor Facebook and Instagram ads
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-quickads-ai-quickads-mcp-671580b6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-quickads-ai-quickads-mcp-671580b6)


Give your AI agent a brand name. It gets that brand's Facebook and Instagram ads, with the ad text, start date and a link to each ad in Meta's Ad Library. It also finds paid YouTube ads, plus TikTok and LinkedIn ads.

- **Research (QuickAds Discover, free):** find a competitor's Facebook, Instagram, YouTube, TikTok and LinkedIn ads, see a brand's ad mix, and get similar ads, breakdowns and transcripts.
- **Create (QuickAds, uses credits):** make image ads from templates or reference ads, and videos from templates, clips and storyboards.

Try it in Claude Code:

```bash
claude mcp add --transport http --scope user quickads-discover https://api.brandbooster.ai/mcp-discover
```

Then ask: "Find Gymshark's newest Facebook ads and tell me what they are promoting."

**See an example:** [a weekly report on two brands' US YouTube ads](examples/weekly-youtube-ads/), with the watchlist, a dated report, a link for every ad and steps to refresh it yourself.

More skills: [quickads-video-ads](https://github.com/quickads-ai/quickads-video-ads) (hooks, UGC-style video ads, storyboards) and [quickads-image-ads](https://github.com/quickads-ai/quickads-image-ads) (image ads from a product URL or a reference ad, variations).

This repository holds documentation, client configuration and agent skills. QuickAds is a hosted service; no source code is published here.

## Servers

| Server | Name in commands | URL | What it includes |
|---|---|---|---|
| QuickAds | `quickads` | `https://api.brandbooster.ai/mcp-quickads` | Ad research + image ads + video (creating ads uses credits) |
| QuickAds Discover | `quickads-discover` | `https://api.brandbooster.ai/mcp-discover` | Competitor ad research. Free. Basic searches work without an account |

- Transport: Streamable HTTP
- Auth: OAuth 2.1 (dynamic client registration, PKCE). No API key. Basic ad searches work without signing in. Tools that need an account ask you to sign in with QuickAds in the browser. See [Accounts and credits](#accounts-and-credits).
- Official MCP Registry: `ai.quickads/quickads` and `ai.quickads/quickads-discover` (the old names `ai.brandbooster.api/quickads` and `ai.brandbooster.api/quickads-discover` still work)

## Connect

Pick one server from the table above. The commands below add `quickads`. Research only? Use the name `quickads-discover` and the `/mcp-discover` URL in the same command. You can skip the sign-in steps below if you only need basic ad searches. When a tool needs an account, your client asks you to sign in, or you can use the sign-in step for your client.

**ChatGPT**
Open the [QuickAds app in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6aa2f4b4b2b0819199dbaa94be81be12), select Install plugin and sign in. Business workspaces may need an admin to allow it.

**Claude (claude.ai or desktop)**
QuickAds Discover (research only) is in Claude's connectors directory: search for QuickAds Discover, select Connect and sign in to QuickAds. For the full QuickAds server, add a custom connector: open Customize → Connectors, select + Add → Add custom connector, name it QuickAds, paste `https://api.brandbooster.ai/mcp-quickads`, then Connect and sign in to QuickAds. On Team and Enterprise plans an owner adds it in Organization settings → Connectors (Add → Custom → Web), then each member connects. [Claude's guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)

**Claude Code**
```bash
claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads
# research only:
claude mcp add --transport http --scope user quickads-discover https://api.brandbooster.ai/mcp-discover
```
Then run `/mcp` inside Claude Code, pick quickads and choose Authenticate. Or install the plugin below, which also adds the QuickAds skills.

**Codex**
```bash
codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads
codex mcp login quickads
# research only:
codex mcp add quickads-discover --url https://api.brandbooster.ai/mcp-discover
codex mcp login quickads-discover
```
Or add `[mcp_servers.quickads]` with `url = "https://api.brandbooster.ai/mcp-quickads"` to `~/.codex/config.toml`. No local browser? Use `codex mcp login quickads --no-browser`. Codex asks you to approve ad searches, because a search saves the new ads it finds.

**Cursor** (`~/.cursor/mcp.json` for all projects, `.cursor/mcp.json` for one)
```json
{
  "mcpServers": {
    "quickads": { "url": "https://api.brandbooster.ai/mcp-quickads" }
  }
}
```
Open Cursor's MCP settings. If quickads shows Disabled, switch it on, then select Sign In.

**VS Code** (`.vscode/mcp.json`)
```json
{
  "servers": {
    "quickads": { "type": "http", "url": "https://api.brandbooster.ai/mcp-quickads" }
  }
}
```
Sign in to GitHub Copilot and send one chat message first. Then select Authentication Required above quickads, choose Authenticate and approve the sign-in. If the folder opens in Restricted Mode, trust it first.

**Gemini CLI**
```bash
gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads
# research only:
gemini mcp add --transport http quickads-discover https://api.brandbooster.ai/mcp-discover
```
Or install it as an extension: `gemini extensions install https://github.com/quickads-ai/quickads-mcp`. Then run `/mcp auth quickads` inside Gemini CLI and sign in.

**Cline** (VS Code extension)
Open Cline's MCP Servers panel, choose Configure MCP Servers, and add this to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "quickads": {
      "type": "streamableHttp",
      "url": "https://api.brandbooster.ai/mcp-quickads"
    }
  }
}
```
Research only? Use `quickads-discover` and `https://api.brandbooster.ai/mcp-discover`. Cline opens the QuickAds sign-in in your browser the first time a tool needs it. Agent-readable steps: [llms-install.md](llms-install.md).

## Plugin and skill

This repository is also a plugin marketplace. The `quickads` plugin connects two servers: `quickads-discover` (research, `/mcp-discover`, free) and `quickads` (research and creation, `/mcp-quickads`, creating ads uses credits). You sign in once for each server, when a tool needs an account. It adds four skills:

- `quickads-ad-research`: a brand's ads at a glance, ads for a keyword or niche, or one ad explained with its transcript.
- `competitor-ad-teardown`: name a brand and it finds the competitors, pulls their strongest ads and writes up the hooks, offers, formats and angles that repeat.
- `quickads-weekly-winners`: the strongest ads a brand, its competitors or a niche started in the last 7 days, as a dated report.
- `quickads-ads-from-product-url`: give a product page URL; it reads the product and brand, lets you pick a photo and templates, quotes the credit cost and makes the image ads after your yes.

**Claude Code**
```
/plugin marketplace add quickads-ai/quickads-mcp
/plugin install quickads@quickads
```

**Codex**
```bash
codex plugin marketplace add quickads-ai/quickads-mcp
```
Then install `quickads` from the plugin list.

Using another agent? Copy the folders under `plugins/quickads/skills/` into its skills folder (for example `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code) and connect the server as shown above.

Your MCP client may also list job prompts from the server: `competitor_ad_teardown`, `brand_ad_snapshot`, `winning_hooks`, and on `/mcp-quickads` also `ad_to_new_ad`.

## Tools

**Start and feedback (both servers)**
Start here: what QuickAds can do, your plan and credits, three example asks · Send feedback to QuickAds

**Ad research (both servers)**
Search ads · Load more ads · Find similar ads · Brand ad snapshot · Find competitor brands · List search filters · Pick a brand · Get ad details · Analyze an ad · Get ad transcript

**Image ads (QuickAds server)**
Browse ad templates · Create an ad from a template · Create an ad from a reference ad · Create ad variations · Get product details from a URL · Pick product images from a URL · Upload a reference ad · Browse my recent ads · Pick a color · Show image ad result · Search avatar references · Get avatar shots · Browse all avatars

**Video (QuickAds server)**
List video models · Check video credits · Build a storyboard · Generate a video · Generate a video clip · Edit a video clip · Extend a video clip · Check generation status · Recommend video templates · Create a video from a template · Transcribe a video · Create a character sheet · Create a product sheet · Generate storyboard frames · Generate a storyboard frame · Edit a reference sheet · Preset avatars · Add a reference image · Add a reference video clip · Search stock images · Pick images from a website · Upload images · Upload an asset · Get an upload link · Get my recent uploads · Show a video · Show video clips · Get trending hooks

## Example prompts

- "Find Gymshark's newest Facebook ads and tell me what they are promoting."
- "What Instagram ads is this competitor running? Link each one."
- "What paid YouTube ads did Nike start in the US this week? Link each one."
- "Show me Nike's ad snapshot."
- "Find skincare video ads on TikTok from the last 30 days."
- "Who are the closest competitors to this brand, and what are they running?"
- "Analyze this ad and give me its transcript."
- "Make three image ad variations for this product page: https://example.com/product."
- "Check my video credits, then build a 15-second storyboard for https://example.com/product."

## Accounts and credits

Without an account, all your calls share one limit: 100 a day per IP address, and up to 10 of them can be live searches.

| | Without an account | Free account | Paid plan |
|---|---|---|---|
| Search saved ads, similar ads, brand snapshot, competitors, ad details | Yes | Yes | Yes |
| Live search for fresh ads | Up to 10 a day | Up to 20 a day | Yes |
| Ad breakdowns | Saved ones only | Yes, up to 20 new ones a day | Yes |
| Ad transcripts | No | Yes | Yes |
| Make image ads | No | No | Yes, uses credits |
| Make videos | No | Needs credits | Yes, uses credits |

You can create a free account during sign-in. Image and video generation use your QuickAds plan's credits; image generation over MCP needs a paid plan. New users can start with a $1 trial. Plans and pricing: https://www.quickads.ai/pricing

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
Generation uses your QuickAds plan's credits, and image generation over MCP needs a paid plan. Ask your assistant to check your video credits, or see https://www.quickads.ai/pricing for plans.

**Still stuck?**
Ask your assistant to send feedback with `quickads_feedback`; it reaches the QuickAds team and returns a reference. Or email support@quickads.ai with the prompt you used, the time it happened and the error message you saw.

## Changes

**18 Dec 2026**
- Ads from a product URL: the skill now asks for the template first, then the product, logo, colours and model, and quotes the cost for the model the user picked.
- New skill repos for video ads and image ads, linked above.

**16 Dec 2026**
- Server names in every command: `quickads-discover` for `/mcp-discover` and `quickads` for `/mcp-quickads`. The plugin's research server was called `quickads` and its creation server `quickads-create`; reconnect if you added them under the old names.
- Official MCP Registry names are now `ai.quickads/quickads` and `ai.quickads/quickads-discover`. The old names still work.
- QuickAds Discover is published in Claude's connectors directory. Claude setup above says how to connect from there.

**10 Dec 2026**
- Plugin marketplace for Claude Code and Codex, with four skills: ad research, competitor ad teardown, weekly winners and ads from a product URL.
- Setup steps for every client in this README, including Codex and the `gemini mcp add` command.
- Claude: setup now says to add a custom connector.

**9 Dec 2026** (live since 15 Dec)
- New tools on both servers: `quickads_start` (capabilities, plan, credits, example asks) and `quickads_feedback` (report a bug or a missing feature from the chat).
- Job prompts: `competitor_ad_teardown`, `brand_ad_snapshot`, `winning_hooks`, and `ad_to_new_ad` on `/mcp-quickads`.
- Coding agents (Claude Code, Codex, Gemini CLI) get compact results with the next step written out, instead of picker widgets they cannot show.
- Ad tools accept Meta and TikTok Ad Library ids and links.
- Coding agents also get `search_ad_library`: the same search, read-only, so it never asks for approval.
- Clear error codes (`invalid_input`, `invalid_ad_id`, `ad_not_in_library`, `internal_error`) in place of raw server errors.
- Credit messages link the pricing page. A failed video task says why, what happened to the credits and what to do next.

**6 Dec 2026**
- `/mcp-discover` tool descriptions now only say what each tool does and takes. Every tool on both servers has a readable title.

## Links

- Website: https://www.quickads.ai/mcp
- Privacy policy: https://www.quickads.ai/privacy-policy
- Terms of use: https://www.quickads.ai/terms-of-use
- Support: support@quickads.ai

## License

Documentation, configuration and skills only. QuickAds is proprietary software operated as a hosted service. See [LICENSE](LICENSE).
