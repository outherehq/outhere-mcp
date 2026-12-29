# Outhere MCP connector

Outhere is an AI trip planner: a remote MCP server you add to Claude, ChatGPT, Muse, Gemini or Grok.

```
https://connect.outhere.com/mcp
```

On its own, an AI assistant plans a trip from memory and a web search. Outhere gives it live prices, places it has checked, and the posts and videos you saved. You make the choices. It never books or pays for anything, and it is free during beta.

There is nothing to install. Add the address, sign in, and ask.

## Add it to your assistant

| Assistant | How |
|---|---|
| Claude | [Open the connector form](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Outhere&connectorUrl=https%3A%2F%2Fconnect.outhere.com%2Fmcp), check it says connect.outhere.com, select Continue → Confirm and add → Connect, then sign in if needed and approve |
| Claude Code | `claude mcp add --transport http outhere https://connect.outhere.com/mcp` |
| ChatGPT | On [chatgpt.com/plugins](https://chatgpt.com/plugins) (web only): Add → Add custom MCP server, paste the address, choose OAuth, then sign in and approve (Business, Enterprise and Edu plans) |
| Codex | `codex mcp add outhere --url https://connect.outhere.com/mcp`, then `codex mcp login outhere` |
| Gemini | On a computer at [gemini.google.com](https://gemini.google.com): Settings → Connected Apps → Add a custom app, then paste the address (US personal accounts, English, 18+) |
| Grok | [grok.com/connectors](https://grok.com/connectors), New Connector, Custom, then paste the address |
| Muse | Ask Muse to create a custom connector for Outhere with the address |

For any other assistant, see [plan.outhere.com/start](https://plan.outhere.com/start#connect) or [outhere.com/mcp](https://www.outhere.com/mcp). Only ever connect to `connect.outhere.com`.

## What to ask

- "Help me plan a weekend from my saved Instagram and TikTok posts. Ask me for the links and dates."
- "Find flights from San Francisco to Tokyo on 10 April 2027 for 1 adult, with prices, bags and booking links."
- "Compare this hotel's price across booking sites for my dates, with taxes."

Every price shows the site, what it covers and when it was checked. Places you approve go on a trip board that every chat can open.

## Your data

Sign in at plan.outhere.com. Your trips, places and watches are stored by Outhere. Your social logins never leave your browser. Paid lookups are capped per day and per 30 days.

Searches go to the sites and data services that answer them, without your account details. The [privacy policy](https://plan.outhere.com/privacy-policy) names each one and what it receives.

## Who makes it

Pinnable HK Limited runs Outhere. It is also a [network](https://www.outhere.com) that connects travel advisors with hotels, villas, yachts and guides. [About Outhere](https://www.outhere.com/about).

This page holds the setup steps only. Outhere's own code is not here.
