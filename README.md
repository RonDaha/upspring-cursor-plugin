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

## Install in Google Antigravity

1. Install **Upspring** from the Antigravity Marketplace, or install this repository as a plugin.
2. Connect when Antigravity prompts for Upspring OAuth.
3. Use a suggested prompt, or ask the same kinds of questions as above.

Self-serve: [app.upspring.ai](https://app.upspring.ai). REST docs: [public-api.upspring.ai](https://public-api.upspring.ai/v1/docs/ui). Privacy: [upspring.ai/privacy-policy](https://www.upspring.ai/privacy-policy).

## Auth

OAuth 2.1 against `https://api.upspring.ai`. Your client registers automatically. Do not put tokens in config.

## License

MIT © Spring AI Tech Ltd
