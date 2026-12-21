---
name: campaign-planning-insights
description: "Use when a marketer is planning a campaign and wants data on the advertisers in a category: who is active and scaling, how large they are, how they sell (offers, landing page types, funnel focus), and who they sell to (audience and life stage). Uses the Upspring MCP."
---

# Campaign planning insights

Turn Upspring advertiser data across 15M+ domains into inputs for campaign planning.

## Inputs

- The product or category being planned, and optionally the target audience, market, or funnel stage.
- Optional: reference advertisers the user wants to learn from.

## Workflow

1. Call `get_taxonomy` to resolve the vertical and category ids.
2. Call `query_advertisers` for the category, using filters that match the plan:
   - Audience: `life_stage`, `gender_skew`.
   - How they sell: `lp_type`, `funnel_focus`, `media_focus`.
   - Scale and momentum: `spend_tier`, `traffic_tier`, `ad_velocity`, `min_active_ads`.
   - Markets: `countries`.
3. If the user named reference advertisers, resolve them and call `find_similar_advertisers` to widen the set.
4. Call `get_advertiser_brief` for the most relevant advertisers to get business profile details (business model, customer type, price tier, main conversion action, offers) and landing page type mix.
5. Call `query_landing_pages` for the category or advertisers to see which landing page types carry the largest share of active ads, and `get_landing_page` for details on a specific page.
6. Optionally call `get_watched_advertisers` to see which advertisers the user's workspace follows, and include them when relevant.

## Output

- Category snapshot: leading advertisers by scale, and which are scaling or declining.
- How advertisers sell: common landing page types, funnel focus, offers, and conversion actions.
- Who they sell to: audience, buyer persona, and life stage patterns.
- Three to five planning considerations grounded in the data, labelled as suggestions.

## Rules

- Keep observations tied to returned data and separate them from suggestions.
- Present spend and traffic as tiers or percentiles, never as exact figures.
- Do not invent offers, audiences, or numbers that the tools did not return.
