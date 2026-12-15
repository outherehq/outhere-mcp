# What each workflow needs

Report your capabilities once in `get_profile(capabilities=[...])`: `own_browser` (traveller's signed-in browser), `app_browser` (app's built-in browser), `computer_use`, `web_search`, `shell`, `files`. Never announce checks as preamble — answer the user's ask directly, and only mention missing capabilities when a workflow actually requires them.

## Capability codes

- **C1**: Outhere MCP connector (`get_profile`).
- **C2**: Browser control (`own_browser` or `app_browser`).
- **C3**: Traveller signed into target site in `own_browser` (saved posts, member prices, Google Maps lists).
- **C4**: Shell/files (`shell`, `files`) for bulk scripts/exports.
- **C5**: Paid research budget left (`get_profile(include_usage=true)`).

## Workflows and fallbacks

| Workflow | Needs | Fallback if missing | Guide |
|---|---|---|---|
| Saved Instagram / RedNote / TikTok bulk import | C1 + C2 + C3 (or C5 for link reads) | Read pasted public links via `read_posts` | [sources.md](sources.md), [videos.md](videos.md) |
| Research with nothing saved | Web search; C1 + C5 for `social_search` | Web search + public pages only; state social gap | [research.md](research.md) |
| Trip board, budget, sharing, groups | C1 | Plain markdown itinerary | [board.md](board.md), [group.md](group.md) |
| Google Maps saved lists | C1 + C2 + C3 (`own_browser`) | `export_trip` CSV for Google My Maps | [maps-lists.md](maps-lists.md) |
| Flights (search, dates, explore, watches) | C1 (free) | Google Flights link in browser | [flights.md](flights.md) |
| Hotels (shortlist, details, sellers) | C1 (C5 for shortlist & seller matrix) | `search_hotels` + `hotel_shortlist(mode="details")` (free) + `handoff` | [hotels.md](hotels.md) |
| Attraction tickets & activities | C1 (C5 for `compare_ticket_sellers`) | `search_activities` (free) + `handoff` / `browse_page` | [activities.md](activities.md) |
| Restaurants & long-tail rules | C1 (`read_sources`) + C2 or `browse_page` | Hand off booking URL to traveller | [research.md](research.md) |
| Weather, holidays, checklists, compare | C1 (`check_dates`, free) + web fetch | Official gov/met links | [checklist.md](checklist.md), [compare.md](compare.md) |

## Paid work: ask first

Before bulk paid jobs (>10 posts/places), call `get_profile(include_usage=true)` and tell the traveller the count and estimated cost. Single-item comparisons (`compare_hotel_sellers`, `compare_ticket_sellers`, `hotel_shortlist`) run directly unless the user asks for free-only.
