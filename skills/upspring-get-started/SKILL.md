---
name: upspring-get-started
description: "Set up and get oriented with Upspring: confirm the Upspring connection, explain what advertiser intelligence is available across 15M+ domains, and suggest first marketing questions to ask."
---

# Get started with Upspring

Upspring provides advertiser intelligence across 15M+ domains through its hosted MCP server `upspring` at `https://api.upspring.ai/mcp`. Users sign in with their Upspring account through OAuth.

## Steps

1. Check that the Upspring MCP server is connected by listing its tools. Use only tool names the server actually exposes.
2. If the connection fails or asks for sign-in, tell the user to connect Upspring and complete the Upspring OAuth sign-in. Never ask the user to paste an API key or token into the chat.
3. Briefly explain what Upspring can answer:
   - Advertiser volume and scale: spend and traffic tiers (D to A+) and percentiles among comparable advertisers.
   - Ad velocity: active ads added or removed over a time window, plus growth signals such as when an advertiser was first seen.
   - How advertisers sell: business model, customer type, offers, and the landing page types they send ad traffic to.
   - Who advertisers sell to: audience, buyer persona, gender skew, and life stage.
4. Offer starter questions:
   - "Which advertisers in skincare are scaling this week?"
   - "Benchmark the top advertisers in supplements by spend and traffic tier."
   - "Look up an advertiser by domain and tell me how big it is and how it sells."
5. When the user asks a concrete question, continue with the matching skill: advertiser market research, competitor benchmarking, ad velocity tracking, or campaign planning insights.

## Rules

- Say "advertiser" when referring to the companies running ads.
- Present spend and traffic as modelled tiers or percentiles, never as exact dollar or visit figures.
- Upspring tools that change state, such as onboarding a new advertiser or switching workspaces, should only run when the user explicitly asks.
