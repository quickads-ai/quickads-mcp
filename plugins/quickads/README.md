# QuickAds plugin

Ad research and ad creation for Claude Code and Codex. The plugin connects two hosted QuickAds MCP servers and adds four skills that run whole ad jobs.

## Servers

| Name | URL | What it does |
|---|---|---|
| `quickads-discover` | `https://api.brandbooster.ai/mcp-discover` | Ad research: search ads that already ran on Meta, TikTok, YouTube, Google and LinkedIn, a brand's ad snapshot, competitors, ad details and transcripts. Free. Basic searches work without an account. |
| `quickads` | `https://api.brandbooster.ai/mcp-quickads` | The same research tools plus image ads and video. Creating ads uses your plan's credits. |

Basic ad searches work without signing in. When a tool needs an account, sign in to QuickAds once for each server, with OAuth in the browser. You can create a free account there. There is no API key.

## Skills

- `quickads-ad-research`: a brand's ads at a glance, ads for a keyword or niche, or one ad explained with its transcript.
- `competitor-ad-teardown`: finds a brand's competitors, pulls their strongest ads and writes up the hooks, offers, formats and angles that repeat.
- `quickads-weekly-winners`: the strongest ads a brand, its competitors or a niche started in the last 7 days, as a dated report.
- `quickads-ads-from-product-url`: reads a product page, lets you pick a photo and templates, quotes the credit cost and makes image ads after your yes.

The research skills need `quickads-discover` (or `quickads`). The product URL skill needs `quickads`.

## Install

Claude Code:

```
/plugin marketplace add quickads-ai/quickads-mcp
/plugin install quickads@quickads
```

Codex:

```bash
codex plugin marketplace add quickads-ai/quickads-mcp
```

Plans and credits: https://www.quickads.ai/pricing. Setup for other clients, troubleshooting and support: https://github.com/quickads-ai/quickads-mcp

## License

Documentation, configuration and skills only. QuickAds is proprietary software operated as a hosted service. See [LICENSE](LICENSE).
