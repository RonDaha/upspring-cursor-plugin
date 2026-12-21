---
name: competitor-benchmarking
description: "Use when a marketer wants to benchmark one advertiser against its competitors: compare advertiser volume and scale (spend and traffic tiers), active ads, ad velocity, how they sell, and who they sell to. Uses the Upspring MCP."
---

# Competitor benchmarking

Compare an advertiser with its competitors using Upspring data across 15M+ domains.

## Inputs

- The advertiser to benchmark, given as a name or website domain.
- Optional: a list of competitors named by the user, a market, or the dimensions to compare.

## Workflow

1. Find the advertiser with `query_advertisers` using `name`. If it is not found, call `resolve_advertiser` with the name. If the status is not "ready", tell the user the advertiser is not yet available in Upspring and ask before taking any other step.
2. Get competitors:
   - If the user named competitors, resolve each one the same way.
   - Otherwise call `find_similar_advertisers` with the advertiser (name, domain, or advertiser_id). Use `match_on` "competitors" for advertisers selling similar products to the same audience.
3. Call `get_advertiser_brief` for the main advertiser and each competitor being compared to get the scale block, business profile, and landing page type mix.
4. For a deeper head-to-head on how two advertisers position and sell, call `compare_advertisers` with their advertiser ids.
5. For landing pages, call `query_landing_pages` filtered by `advertiser_id`.

## Output

- A comparison table: advertiser, spend tier or percentile, traffic tier or percentile, active ads, ad change over the window, main landing page types, and audience.
- A short narrative: who is largest, who is scaling or declining, and where competitors differ in how they sell and who they sell to.
- Implications for the user's positioning or campaign planning, clearly separated from the data.

## Rules

- Lead with the percentile when present, then the tier. Never convert tiers into dollar or visit figures.
- Check that `find_similar_advertisers` resolved the intended advertiser; if a name is ambiguous, use the advertiser id from `query_advertisers`.
- Do not invent competitors or metrics. If data is missing for an advertiser, say so.
