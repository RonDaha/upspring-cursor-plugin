---
name: ad-velocity-tracking
description: "Use when a marketer wants to know which advertisers are scaling or declining, how many ads an advertiser added or removed over a time window, or which advertisers are newly seen in a category. Uses the Upspring MCP."
---

# Ad velocity tracking

Track ad velocity, meaning ads added or removed over time, and growth signals for advertisers across 15M+ domains.

## Inputs

- A category, vertical, market, or specific advertiser.
- Optional: the time window in days (7 to 90) and whether the user cares about scaling, declining, or newly seen advertisers.

## Workflow

1. If the user names a category or vertical, call `get_taxonomy` to get valid ids.
2. Call `query_advertisers` with the right recipe:
   - Scaling: `ad_velocity` "growing", or `ad_change_days` with `ad_change_min` (for example 30 for strong scaling), sorted by `ad_change`.
   - Declining: `ad_velocity` "declining", or a negative `ad_change_min_pct` (for example -50), sorted by `ad_change_pct`.
   - Newly seen: `first_seen_from` with a recent month, sorted by `first_seen`.
   - Add `min_active_ads` (for example 20) to focus on advertisers with meaningful volume.
3. For a specific advertiser, resolve it with `query_advertisers` or `resolve_advertiser`, then read its growth object from `get_advertiser_brief`.
4. Comparable ad history starts on 2026-11-05, so keep windows within the available history.

## Output

- A ranked table: advertiser, active ads at the start and end of the window, change and percent change, spend and traffic tier or percentile.
- A short read on which advertisers are ramping up or pulling back, and what that could mean for the user's market.

## Rules

- A null ad change says nothing about ads, and a zero change may mean the advertiser was not re-checked. Never say "no change" or "stable".
- For very large jumps, say "ramped up sharply" instead of quoting a huge percent.
- First seen and popularity climb update monthly with about a six-week lag. Say "first seen in October", never "launched last week", and never call an established advertiser new.
- Do not invent dates or counts that the tools did not return.
