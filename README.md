# Upspring

Official plugin for [Upspring](https://upspring.ai): live ads intelligence across 15M+ domains.

We process the ads. Your AI does the thinking.

## What you get

A remote MCP server at `https://api.upspring.ai/mcp`. After install, your client opens Upspring OAuth (same flow as the [Claude connector](https://claude.ai/directory/connectors/upspring)). Sign in with your Upspring account at [app.upspring.ai](https://app.upspring.ai). No API keys in this repo.

Tools cover live ads, advertisers, taxonomy, advertiser spend and traffic tiers, and how advertisers sell and who they sell to. Competitive intelligence, not a raw data dump.

## Install in Cursor

1. Install **Upspring** from the Cursor Marketplace, or from [cursor.directory](https://cursor.directory/).
2. Connect when Cursor prompts for Upspring OAuth.
3. Ask things like: "Which advertisers in skincare are scaling this week?" or "Look up the advertiser behind example.com and tell me how big it is and how it sells."

## Install in Claude

1. Add **Upspring** from the Claude directory on claude.ai, or install this repository as a plugin.
2. Open the plugin, and under **Connectors** connect **upspring**, then sign in with your Upspring account through Upspring OAuth.
3. Ask things like: "Which advertisers in skincare are scaling this week?"

## Install in Google Antigravity

1. Install **Upspring** from the Antigravity Marketplace, or install this repository as a plugin.
2. Connect when Antigravity prompts for Upspring OAuth.
3. Use a suggested prompt, or ask the same kinds of questions as above.

## Install in Grok

1. Install **Upspring** from the xAI Plugin Marketplace, or install this repository as a plugin.
2. Connect when prompted for Upspring OAuth.
3. Ask the same kinds of questions as above.

## Skills

- **upspring-get-started**: connect Upspring and see what it can answer.
- **advertiser-market-research**: map the advertisers in a market or category and how large they are.
- **competitor-benchmarking**: compare an advertiser with its competitors by volume, scale and ad velocity.
- **ad-velocity-tracking**: find advertisers that are scaling or declining, and newly seen advertisers.
- **campaign-planning-insights**: pull advertiser data for a category into campaign planning.
- **upspring-ad-context**: general live ads intelligence across 15M+ domains through the Upspring MCP.

## Data

The plugin itself sends nothing. When you ask about advertisers, your client calls the Upspring MCP server at `api.upspring.ai` with your question's advertiser, category or domain, using your Upspring account from OAuth. Answers use your plan's credits. The plugin does not change anything in your ad accounts or workspaces unless you ask. Privacy: https://www.upspring.ai/privacy-policy

Self-serve: [app.upspring.ai](https://app.upspring.ai). REST docs: [public-api.upspring.ai](https://public-api.upspring.ai/v1/docs/ui). Privacy: [upspring.ai/privacy-policy](https://www.upspring.ai/privacy-policy).

## Auth

OAuth 2.1 against `https://api.upspring.ai`. Your client registers automatically. Do not put tokens in config.

## License

MIT © Spring AI Tech Ltd
