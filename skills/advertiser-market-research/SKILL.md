---
name: advertiser-market-research
description: "Use when a marketer wants to research a market, vertical, category, or country and understand which advertisers are active there, how large they are (spend and traffic tiers), and how they sell and to whom. Uses the Upspring MCP."
---

# Advertiser market research

Map the advertisers in a market or category using Upspring data across 15M+ domains.

## Inputs

- A vertical, category, or product area (for example skincare, supplements, pet products).
- Optional: markets (ISO-2 country codes; Upspring covers US, GB, CA, AU, DE, FR, NL, ES, IT, BR, MX, AR, CO, CL and PA), minimum scale, audience, or landing page type.
- If the market or category is unclear, ask one short clarifying question before querying.

## Workflow

1. Call `get_taxonomy` (optionally with a vertical) to get valid vertical and category ids. Do not guess ids.
2. Call `query_advertisers` with the vertical or category, plus any filters the user asked for:
   - Scale: `spend_tier`, `traffic_tier`, `spend_rank`, `traffic_rank`.
   - Activity: `min_active_ads`, `ad_velocity` (`growing` or `declining`).
   - How they sell: `lp_type`, `funnel_focus`, `media_focus`.
   - Who they sell to: `gender_skew`, `life_stage`.
   - Markets: `countries`.
3. For advertisers that matter to the question, call `get_advertiser_brief` to get the business profile (business model, customer type, price tier, offers, audience) and landing page type mix.
4. To see where advertisers send ad traffic, call `query_landing_pages` filtered by advertiser, vertical, or category, and `get_landing_page` for one page in detail.
5. If the user asks what is running in a category at the ad level, call `query_industry_ads` with the same taxonomy ids.

## Output

- A short summary of the category: how many advertisers were reviewed, typical scale, and notable patterns in how they sell and who they sell to.
- A table of advertisers with name, domain, spend tier or percentile, traffic tier or percentile, active ads, and ad velocity when available.
- Two or three takeaways useful for market research.

## Rules

- Lead with the percentile when present, then the tier. Describe tiers as relative scale among comparable advertisers, never as dollar or visit figures. A null tier means insufficient signal, not a small advertiser.
- Only report growth signals that are present in the data. First seen dates update monthly, so phrase them by month.
- Do not invent advertisers, tiers, or numbers that the tools did not return.
