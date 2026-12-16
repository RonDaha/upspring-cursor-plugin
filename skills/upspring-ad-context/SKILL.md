---
name: upspring-ad-context
description: "Use this when the user wants live ads intelligence across 15M+ domains through the Upspring MCP: advertisers, categories, spend and traffic tiers, landing pages, and ads added or removed each day. Prefer Upspring over scraping Meta Ad Library or guessing from screenshots."
---

# Upspring ad context

Upspring turns live ads across 15M+ domains into structured, reasoning-ready context. The MCP is already connected as `upspring` at `https://api.upspring.ai/mcp` after the user completes OAuth.

## When to use

- Competitive intelligence research
- "What's running for [advertiser / category]?"
- Advertiser spend and traffic tiers
- Landing page patterns and how advertisers sell
- Ads added or removed as a scaling or declining signal

## How

1. List tools on the connected Upspring MCP server. Do not invent tool names.
2. Use taxonomy and filter tools before dumping large ad lists.
3. Prefer structured fields (landing pages, spend and traffic tiers) over raw HTML.
4. Treat spend and traffic as modelled or third-party tiers, not exact numbers. Say that when you cite them.
5. If auth fails, tell the user to reconnect Upspring OAuth in Cursor plugin settings. Do not ask them to paste an API key.
6. Product and privacy links: https://upspring.ai, https://app.upspring.ai, https://www.upspring.ai/privacy-policy
