---
name: quickads-ad-research
description: "Requires the QuickAds Discover MCP server (quickads-discover) or the full quickads server. Researches the ads a brand runs with QuickAds ad research (Meta Ad Library, TikTok ads, Google Ads Transparency, YouTube, LinkedIn): a brand's ad snapshot, a search for ads by keyword or brand, or a breakdown of one ad and its transcript. Use when the user asks what ads a brand is running, wants ad examples or inspiration for a niche, or wants one ad explained. For competitors' ads use competitor-ad-teardown; for a recurring report use quickads-weekly-winners. Not for making new ads."
---

# QuickAds ad research

**Requires the QuickAds Discover MCP server.** The QuickAds plugin connects it (`quickads-discover`, `https://api.brandbooster.ai/mcp-discover`, research only). The full `quickads` server has the same research tools, so it works too. If no QuickAds tools (`quickads_start`, `search_discover_ads`) are available, give the user the command for their client and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads-discover https://api.brandbooster.ai/mcp-discover`, then `/mcp`, pick quickads-discover, choose Authenticate.
- Codex: `codex mcp add quickads-discover --url https://api.brandbooster.ai/mcp-discover`, then `codex mcp login quickads-discover`.
- Gemini CLI: `gemini mcp add --transport http quickads-discover https://api.brandbooster.ai/mcp-discover`, then `/mcp auth quickads-discover`.

Sign-in is OAuth in the browser with a QuickAds account; the user can create one there. Research uses no credits. If you run with no browser and no way to hand the user a sign-in link, say so and stop. Do not sign in for the user and do not scrape ad libraries yourself.

Call `quickads_start` once at the start (pass `brand` if the user named one). It confirms the connection and the account.

## Job 1: a brand's ads at a glance

Input: a brand name (or its website).

1. `brand_snapshot` for the brand: where it advertises, formats, counts.
2. `search_discover_ads` with `brand_value=["<brand>"]` and `sort_type="performance_score"`. If the brand name is ambiguous, call `quickads_suggest_brands` first and pass the `brand_page_id` or `advertiser_token` it returns.
3. For the three strongest ads, `get_discover_ad_details`.

Result: where the brand advertises, its main formats and messages, and its three strongest ads, each with its ad id or link and one line on why it works.

## Job 2: ads for a keyword or niche

Input: a product type or niche ("protein powder", "skincare video ads").

1. If the user names filters (country, format, hook type), call `list_discover_filters` once for the allowed values.
2. `search_discover_ads` with `keyword_value=["<keyword>"]`. "Video ads" → `ad_display_format=["Video"]`; "best" → `sort_type="performance_score"`; "latest" → `sort_type="recent"`; "right now / live" → `fresh_or_live=True` (slower, ignores filters).
3. Read `interpreted` and `reason` in the response. Say one line on what was searched. Use `continue_search` only if a page has too few relevant ads.

If `search_ad_library` is available (coding agents), use it instead of `search_discover_ads`: same arguments, read-only, library only.

Result: the ads that match, grouped by the angle or format they share, each with its ad id or link.

## Job 3: explain one ad

Input: a search result `ad_id`, a Meta or TikTok Ad Library id, or an Ad Library link.

1. `get_discover_ad_details` for the ad.
2. For a video ad, `get_discover_ad_transcript`.
3. If the user wants a deeper read, `analyze_discover_ad`.

Result: the hook (first 3 seconds), offer, proof, call to action and format, quoted from the ad, and what the user could borrow from it.

## Rules

- Say "in the QuickAds library" for counts. It is not every ad a brand has ever run.
- Report what the ads show. Do not promise that an angle or ad will perform.
- Error codes: `invalid_input` or `invalid_ad_id`: fix the argument and retry. `ad_not_in_library`: search the brand instead. `internal_error`: retry once.
- If a step fails twice or the user needs something the tools cannot do, call `quickads_feedback` with `kind`, `tool` and `message`, then tell the user it was reported.
- Making new ads from what you found uses credits and needs the full `quickads` server (`https://api.brandbooster.ai/mcp-quickads`); see the quickads-ads-from-product-url skill. Plans: https://www.quickads.ai/pricing
