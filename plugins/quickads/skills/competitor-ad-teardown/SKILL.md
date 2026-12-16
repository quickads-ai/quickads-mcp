---
name: competitor-ad-teardown
description: Requires the QuickAds Discover MCP server (quickads-discover) or the full quickads server. Tears down the ads a brand's competitors run (hooks, offers, formats, angles) with QuickAds ad research. Use when the user asks what ads a competitor runs, wants a competitor ad analysis, ad ideas from rivals, or a breakdown of a brand's Meta, TikTok, YouTube, Google or LinkedIn ads. Not for making new ads or managing ad accounts.
---

# Competitor ad teardown

**Requires the QuickAds Discover MCP server** (`quickads-discover`, `https://api.brandbooster.ai/mcp-discover`, research only). The full `quickads` server has the same research tools, so it works too. The QuickAds plugin connects it for you. If no QuickAds tools (`quickads_start`, `search_discover_ads`) are available, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads-discover https://api.brandbooster.ai/mcp-discover`, then `/mcp`, pick quickads-discover, choose Authenticate.
- Codex: `codex mcp add quickads-discover --url https://api.brandbooster.ai/mcp-discover`, then `codex mcp login quickads-discover` (add `--no-browser` on a machine without a browser).
- Gemini CLI: `gemini mcp add --transport http quickads-discover https://api.brandbooster.ai/mcp-discover`, then `/mcp auth quickads-discover` inside Gemini CLI.

Sign-in is OAuth in the browser with a QuickAds account; the user can create one there. Research tools use no credits. If you run in a sandbox with no browser and no way to hand the user a sign-in link, say so and stop: do not try to sign in for the user or scrape ad libraries instead.

## Steps

1. Call `quickads_start` once (pass `brand` if the user named one). It confirms the connection and the account.
2. If the user named no competitors, call `quickads_find_competitors` for their brand. Each result line carries the arguments to search that competitor.
3. For the top three competitors, call `search_discover_ads` with those arguments. Platform defaults to Meta; add `sort_type="performance_score"` for the strongest ads. Use `continue_search` only if a page has too few relevant ads. If `search_ad_library` is available (coding agents), use it instead: same arguments, read-only, no approval prompt.
4. For the two or three ads that matter most, call `get_discover_ad_details` and, for video ads, `get_discover_ad_transcript`. A search result `ad_id`, a Meta or TikTok Ad Library id, or an Ad Library link all work as the ad id.
5. Write the teardown. For each competitor: the hooks, offers, formats and angles that repeat, each tied to the ad it came from (ad id or link). End with three angles the user's brand could test, and say why each one.

## Rules

- Say "in the QuickAds library" for counts. It is not every ad a brand has ever run.
- Report what the ads show. Do not promise that an angle will perform.
- Error codes: `invalid_input` or `invalid_ad_id`: fix the argument and retry. `ad_not_in_library`: search the brand instead. `internal_error`: retry once.
- If a step fails twice or the user needs something the tools cannot do, call `quickads_feedback` with `kind`, `tool` and `message`, then tell the user it was reported.
- Making new ads from what you found uses credits and needs the full `quickads` server (`https://api.brandbooster.ai/mcp-quickads`). Quote the cost and get a yes first. Plans: https://www.quickads.ai/pricing
