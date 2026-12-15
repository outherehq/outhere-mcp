# Outhere connector

Outhere is an AI trip planner: a remote MCP server you add to Claude, ChatGPT, Muse, Gemini or Grok. On its own, an AI agent plans a trip from memory and a web search. The Outhere connector gives it live prices, places it has checked and the posts and videos you saved. You make the choices. Setup for each assistant is at [outhere.com/mcp](https://www.outhere.com/mcp). It is free during beta.

Outhere is also a [network](https://www.outhere.com) that connects travel advisors with hotels, villas, yachts and guides. Pinnable HK Limited runs it ([about](https://www.outhere.com/about)).

## Use it

Tell Claude where and when you are going and where your saves are (an Instagram collection, RedNote notes, YouTube links). Claude reads them, lists every claim with its source for you to check, saves the places you approve to a trip board, checks which are open, and compares flights, hotels and tours across booking sites. Every price shows the site, what it covers and when it was checked. Export the board to Google My Maps or Sheets.

## Data

Sign in at plan.outhere.com. Your trips, places and watches are stored by Outhere. Your social logins never leave your browser. Paid lookups are capped per day and per 30 days. Privacy policy: https://plan.outhere.com/privacy-policy

Who receives what (no account data is sent with any search or lookup):

- Google Flights and Google Hotels: the searches (airports, dates, cabin, travellers, hotel or area), sent through the scrape.do proxy.
- Viator, Civitatis and TourRadar: activity and tour searches (destination, dates, travellers, search words).
- treg and its data providers: post and video links, place names and search words for paid lookups (Google Maps, YouTube, Instagram, RedNote and Reddit data).
- Apify: route, dates, hotel or product links for Skyscanner, Trip.com, Agoda, Klook and KKday price lookups.
- MET Norway: the coordinates of a trip area or of a place asked about with check_dates, for its forecast.
- NASA POWER: a place's coordinates, to 2 decimals, for its climate, when your assistant cannot read web pages itself.
- data.gov.tw (Taiwan's open data portal): nothing about you; Outhere downloads the year's government holiday calendar.
- Resend: your email address and the alert or digest it sends.
- Supabase (sign-in and database), Vercel (website and server) and Sentry (error reports) process data on Outhere's behalf.

## Install

Claude Code:

```
/plugin marketplace add outherehq/outhere-plugin
/plugin install outhere@outhere
```

Then turn on updates, which are off by default for marketplaces outside Anthropic's: `/plugin`, Marketplaces, outhere, Enable auto-update. Or put this in `~/.claude/settings.json`:

```json
"extraKnownMarketplaces": {
  "outhere": { "source": { "source": "github", "repo": "outherehq/outhere-plugin" }, "autoUpdate": true }
}
```

claude.ai and Claude desktop: Customize, Plugins, Add marketplace with `outherehq/outhere-plugin`, and turn on Sync automatically so new versions arrive by themselves. Then open the plugin and connect the Outhere connector to sign in. An uploaded plugin zip does not update itself, so use the marketplace.

ChatGPT, Meta AI, Gemini and other apps: add the connector `https://connect.outhere.com/mcp`. They have no skill files to update: the tools and the guide come from the server and are current on every new chat.

If the installed skill is older than the current release, Outhere says so on the first call of each chat (`get_profile`), uses the server's guide meanwhile and tells you how to update.
