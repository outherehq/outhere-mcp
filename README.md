# Outhere MCP connector

Outhere is an AI trip planner: a remote MCP server you add to Claude, ChatGPT, Muse, Gemini or Grok.

```
https://mcp.outhere.com
```

On its own, an AI assistant plans a trip from memory and a web search. Outhere compares live flight, hotel and attraction-ticket prices across booking channels and direct sites, checks opening hours, weather and public holidays, and saves approved picks to a shareable trip board with sources. You make the choices. Outhere never books or pays for anything.

There is nothing to install. Add the address, sign in, and ask.

## Add it to your assistant

| Assistant | How |
|---|---|
| Claude | [Open the connector form](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Outhere&connectorUrl=https%3A%2F%2Fmcp.outhere.com), check it says mcp.outhere.com, select Continue → Confirm and add → Connect, then sign in if needed and approve |
| Claude Code | `claude mcp add --transport http outhere https://mcp.outhere.com` |
| ChatGPT | On [chatgpt.com/plugins](https://chatgpt.com/plugins) (web only): Add → Add custom MCP server, paste the address, choose OAuth, then sign in and approve (Business, Enterprise and Edu plans) |
| Codex | `codex mcp add outhere --url https://mcp.outhere.com`, then `codex mcp login outhere` |
| Gemini | On a computer at [gemini.google.com](https://gemini.google.com): Settings → Connected Apps → Add a custom app, then paste the address (US personal accounts, English, 18+) |
| Grok | [grok.com/connectors](https://grok.com/connectors), New Connector, Custom, then paste the address |
| Muse | Ask Muse to create a custom connector for Outhere with the address |

For any other assistant, see [plan.outhere.com/start](https://plan.outhere.com/start#connect) or [outhere.com/mcp](https://www.outhere.com/mcp). Only ever connect to `mcp.outhere.com`.

## What to ask

- "Search hotels in Kyoto for 2 adults from 10 to 13 April 2027, then compare booking channels and direct rates for one well-located option."
- "Find cheap flight dates from Hong Kong to Tokyo in April 2027, and check Tokyo's public holidays and usual weather for 29 April to 4 May 2027."
- "Compare Universal Studios Japan tickets for 2 adults on 15 April 2027 across the official store and resellers, and map a 2-day Tokyo & Kyoto board I can share."

Every price shows the channel, what it covers and when it was checked. Places you approve go on a trip board that every chat can open.

## Private Beta features

Automated price watches and direct social-media discovery across Instagram, TikTok and RedNote collections are currently in **Private Beta** and are not part of the standard Outhere connector at `https://mcp.outhere.com`.

## Your data

Sign in at plan.outhere.com. Your trips, saved places and preferences are stored by Outhere. Your social logins never leave your browser. Lookups are subject to daily and 30-day fair-use caps.

Searches go to the travel data services that answer them, without your account details. The [privacy policy](https://plan.outhere.com/privacy-policy) names each one and what it receives.

## Who makes it

Pinnable HK Limited runs Outhere. It is also a [network](https://www.outhere.com) that connects travel advisors with hotels, villas, yachts and guides. [About Outhere](https://www.outhere.com/about).

This page holds the setup steps only. Outhere's own code is not here.
