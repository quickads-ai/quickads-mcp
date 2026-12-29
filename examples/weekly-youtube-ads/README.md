# Weekly YouTube ads report

See what changed in the US paid YouTube ads of the brands you follow, with a link for every ad. This example follows Nike and Notion. It uses research tools only, so it costs no credits.

- [Watchlist](watchlist.json): the brands, country and week
- [Report, 29 December 2026](reports/2026-12-29.md): the first one, saved as the baseline
- [Snapshot, 29 December 2026](snapshots/2026-12-29.json): the same ads as data, for next week's comparison

## Refresh it

1. Use a coding agent, such as Claude Code, Codex or Cursor. Connect **QuickAds Discover** (`quickads-discover`) with the [steps for your agent](../../README.md#connect), then sign in with your own QuickAds account.
2. Get the files and open this folder in your agent:
   ```bash
   git clone https://github.com/quickads-ai/quickads-mcp
   cd quickads-mcp/examples/weekly-youtube-ads
   ```
3. Paste this:

   > Refresh this report for the last full Monday to Sunday week.
   >
   > 1. Read `watchlist.json` and the newest file in `snapshots/`.
   > 2. For each brand, search QuickAds with `search_ad_library` only, with `detail` set to `full`. Set `platform` to `youtube_ads`, `brand_value` to the `advertiser` name exactly as written, `countries` to the watchlist country, and `date_end` to the Sunday of the report week. Set `date_start` to the Monday of the week before, or to the earliest `last_shown_library` date in the whole old snapshot if that is earlier. Use the same dates for every brand. If you do not have `search_ad_library`, stop and tell me. Do not use `search_discover_ads` instead: it can fetch live ads even when you do not ask.
   > 3. If a page has 15 ads, get the next page, until a page has fewer than 15. Ignore `has_more` on a shorter page.
   > 4. Keep the country and date filters on. If a search is empty, write "no ads found in the library". Do not fetch live ads and do not run an analysis.
   > 5. Show me each ad's Google link with `?region=US&platform=YOUTUBE` added. Wait for me to give you the "Last shown" dates. If I skip one, write "unknown", even if the old snapshot has a date. Also show me each brand's Google list for the week before and the report week, using the list links in the last report with new dates, and ask me for the two counts, which new ads are missing from the earlier list, and, if I can, the ad IDs on each list. Without the IDs, write "unknown" for "only this week" and "only the week before".
   > 6. Compare with the old snapshot by `creative_id`. "New this week" needs both: its first shown date is in the report week, and I confirmed it is missing from Google's list for the week before. Without my answer, write "possibly new", because the first shown date can be the day the library saved the ad. "New in the library" means it is not under `ads` or `also_in_library` there. List every ad you found under `ads`. An ad that did not come back is "unknown", not "stopped"; keep its ID under `also_in_library`.
   > 7. Save a new snapshot and a new report in the same format, named with today's date. If that name is taken, add `-2`. Do not change the old files. Write "unknown" for anything you cannot see.

4. Open the Google links and give your agent the "Last shown" dates. Your agent then saves both files.

## Snapshot fields

| Field | Where it comes from |
|---|---|
| `creative_id` | `archive_id` in the search result |
| `first_shown_library`, `last_shown_library` | `ad_start_date`, `ad_end_date` |
| `saved_in_library` | `created_at`, only with `detail` set to `full` |
| `countries_in_library` | `country`, only with `detail` set to `full` |
| `last_shown_us_google` | "Last shown" on the Google link, read by you |
| `counted` | `true` if Google last showed it in the US in the two weeks or later, `false` if earlier, `"unknown"` if you have no date |
| `also_in_library` | more library ads, by ID only |
| `google_us_youtube_lists` | optional: IDs on Google's list for each week, read by you |
| `video_link` | `ad_external_link`, or the YouTube link. Do not save signed media links, they expire |
| `landing_page` | optional |
| `video_title` | the title on YouTube, optional |

## Good to know

- **Use the advertiser name, not only the brand name.** For Notion, search "Notion Labs".
- **Check Google's list too.** The QuickAds library may not have every ad, and its last date can come from another country or be older than Google's.
- **Same ads as last week?** The library may not have saved this brand again yet. Each ad's `saved_in_library` date shows how old the data is.
- **Your own brands:** find the advertiser name on [Google Ads Transparency Center](https://adstransparency.google.com/?region=US) and add it to `watchlist.json`. If the library has no YouTube ads for a brand yet, the report will say so.
