---
name: quickads-weekly-winners
description: "Requires the QuickAds Discover MCP server (quickads-discover) or the full quickads server. Builds a weekly winners report from QuickAds ad research: the strongest ads that a brand, its competitors or a niche started running in the last 7 days, with their hooks, formats and angles. Use when the user asks for a weekly ad report, this week's best or winning ads, what's new in competitors' ads, or a recurring ad digest. Research only, no credits. Not for making new ads."
---

# Weekly winners report

**Requires the QuickAds Discover MCP server.** The QuickAds plugin connects it (`quickads-discover`, `https://api.brandbooster.ai/mcp-discover`, research only). The full `quickads` server has the same research tools, so it works too. If no QuickAds tools (`quickads_start`, `search_discover_ads`) are available, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads-discover https://api.brandbooster.ai/mcp-discover`, then `/mcp`, pick quickads-discover, choose Authenticate.
- Codex: `codex mcp add quickads-discover --url https://api.brandbooster.ai/mcp-discover`, then `codex mcp login quickads-discover`.
- Gemini CLI: `gemini mcp add --transport http quickads-discover https://api.brandbooster.ai/mcp-discover`, then `/mcp auth quickads-discover`.

Sign-in is OAuth in the browser with a QuickAds account. Research uses no credits.

## Inputs

What to watch: the user's brand plus up to three competitors, or one niche keyword. Platform defaults to Meta. If the user names only their brand, call `quickads_find_competitors` and take the top three.

## Steps

1. `quickads_start` once (pass the user's `brand`).
2. For each brand watched, call `search_discover_ads` with `brand_value=["<brand>"]`, `date_preset="last_7_days"` and `sort_type="performance_score"`. For a niche, use `keyword_value=["<keyword>"]` instead of `brand_value`. If `search_ad_library` is available (coding agents), use it instead: same arguments, read-only.
3. If a brand has no ads in the last 7 days, say so for that brand. Do not widen the dates on your own; offer `last_14_days` or `last_30_days`.
4. Take the top three ads per brand (top five for a niche). For each, call `get_discover_ad_details`, and `get_discover_ad_transcript` for video ads.
5. Write the report.

## Report format

- **This week in one paragraph:** who launched the most new ads and the one pattern that stands out.
- **Per brand:** new ads this week (count "in the QuickAds library"), then the top ads, each with ad id or link, format, the hook in the ad's own words, the offer and the angle.
- **Patterns:** hooks, offers or formats that show up across brands this week.
- **Three things to test next week**, each tied to the ads it came from.

Date the report (the 7 days it covers). If the user wants it every week, tell them to run the same request each week; this skill does not schedule itself.

## Rules

- Report what the ads show. Do not claim an ad is a winner by spend or sales; "winner" here means highest QuickAds performance score in the library.
- Error codes: `invalid_input`: fix the argument and retry. `internal_error`: retry once.
- If a step fails twice, call `quickads_feedback` with `kind`, `tool` and `message`, then tell the user it was reported.
- Making ads from what you found uses credits; see the quickads-ads-from-product-url skill.
