---
name: quickads-ads-from-product-url
description: "Requires the full QuickAds MCP server (quickads, research and creation). Makes image ads for a product from its web page URL with QuickAds: reads the product details and brand (logo, colours) from the page, lets the user pick ad templates, a product photo, logo, colours and model, quotes the credit cost, then generates the ads. Use when the user gives a product or store URL and asks for ads, ad creatives, ad variations or social ads for it. Uses credits, so it always quotes the cost and waits for a yes. Not for researching other brands' ads."
---

# Ads from a product URL

**Requires the full QuickAds server** (`quickads`, `https://api.brandbooster.ai/mcp-quickads`, research and creation). The research-only `quickads-discover` server does not have these tools. The QuickAds plugin connects it. You need `get_product_details_from_url` and `generate_from_ad_template` among your tools. If they are missing, give the user the command and stop until they have signed in:

- Claude Code: `claude mcp add --transport http --scope user quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp`, pick quickads, choose Authenticate.
- Codex: `codex mcp add quickads --url https://api.brandbooster.ai/mcp-quickads`, then `codex mcp login quickads`.
- Gemini CLI: `gemini mcp add --transport http quickads https://api.brandbooster.ai/mcp-quickads`, then `/mcp auth quickads`.

Sign-in is OAuth in the browser with a QuickAds account. Generating ads uses image credits from the user's plan (new users can start with a $1 trial; plans at https://www.quickads.ai/pricing). Research tools stay free.

Each tool's own description gives the exact order of questions. Follow it: ask one thing per turn, and when a tool shows a picker or gallery, make that the whole turn and wait for the user's pick.

## Steps

Input: one product or store URL (ask for it if missing).

1. `quickads_start` once, to confirm the account.
2. `list_ad_templates` alone in its turn (pass `has_product_image=True`, and a `query` from the product category). The user picks one or more templates; keep their `template_id`s.
3. `get_product_details_from_url` with the URL. Keep the returned `product_details` object exactly as returned; do not retype or summarise it, because its `brand` block carries the logo and colours.
4. `scrape_product_images_from_url` with the same URL, alone in its turn. The user clicks a product photo (or uploads one in the widget). Use the URL it reports as `product_image_url`.
5. Ask, one per turn: logo yes or no, brand colours yes or no, then the model (Nano Banana `model_1`, Nano Banana Pro `model_2`, Nano Banana 2 `model_3`, GPT Image 2.5 `model_7`), then the copy (let the AI write it, or the user's own heading, subheading and CTA).
6. `check_image_credits` with `images` = number of templates picked, `model` = the chosen model and `tool="generate_from_ad_template"`. Tell the user the cost and their balance, and ask for a yes. Do not generate without it.
7. `generate_from_ad_template` with `template_image_ids`, `product_image_url`, the unchanged `product_details`, the same URL as `web_url`, and the answers above.
8. Poll `get_task_status` with the `task_id` until it is done, then call `show_ad_result` to show the ads. Coding agents do not list `show_ad_result`; give the user the image links from `get_task_status` instead.

If a call returns `plan_required`, the account has no plan or credits for this: tell the user and link https://www.quickads.ai/pricing. Do not retry.

Result: one finished image ad per template picked, using the product photo, copy from the page and the brand's logo and colours, with links to each image.

## Variations of an ad that already exists

If the user wants more versions of an ad already in their QuickAds account, use `generate_ad_variations` instead and follow its question order (Quick, Auto or Advance first; the base ad comes from `list_my_recent_creatives`). Quote the cost with `check_image_credits` (`images` = the number of variations, `tool="generate_ad_variations"`) first, and wait for a yes.

## Rules

- Never generate before the user has seen the cost and said yes.
- Do not promise results from the ads. They are creatives to test.
- If a call fails twice, call `quickads_feedback` with `kind`, `tool` and `message`, then tell the user it was reported.
- For research on what competitors run before making ads, use the quickads-ad-research or competitor-ad-teardown skill.
