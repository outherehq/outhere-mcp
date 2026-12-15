# Things to book: tours, tickets, transfers, passes, eSIMs

Always put the attraction's official store beside resellers (Klook, KKday, Viator, Civitatis) for the exact date and party. Follow `show` and `next` from each tool response.

## Workflow: Attraction tickets

### When
Named attraction admission ("Universal Studios Japan tickets", "Singapore Oceanarium tickets").

### Check first
Connector `compare_ticket_sellers` (paid).

### Inputs
`attraction`, `city`, `date`, `travellers`, optional `ticket`, `currency`, `read_back`.

### Steps
1. Call `compare_ticket_sellers(...)`.
2. Execute any `handoff` (official calendar or Klook/KKday inclusions/redemption prose) via your browser — or `browse_page` if you have no browser and `next` offers it — then pass `read_back`.
3. Offer `manage_reminder(action="add")` if the ticket is not on sale yet or is sold out.

### Limits
Viator public MCP has no date check; `NOT_READ` official sites are handed off to the traveller.

### Verify
Flag mismatched tickets (`not_same_ticket`); distinguish dated prices vs undated "from" prices.

### Output
Follow `show`: one-line answer, one table (official first, total with fees, includes/excludes, cancellation, redemption, link), gaps, one next step.

### If it fails
Retry failed seller via `next` or fall back to `search_activities`.

### Cost and time
~US$0.03–0.06 (cached 1h), 12–30 s.

## Workflow: Activity search

### When
Open tour/experience discovery ("food tours in Taipei", "day trips from Tokyo").

### Check first
Connector `search_activities` (free: Viator + Civitatis) or `search_multiday_tours` (free: TourRadar).

### Inputs
`destination`, `start_date`, `end_date`, `travellers`, `query`, `currency`.

### Steps
1. Call `search_activities(...)`.
2. Use `confirm_on_start_date=true` once a day is picked; use `compare_ticket_sellers` for specific ticketed attractions.

### Limits
10 rows per page (`offset` for more); Viator has no live date check.

### Verify
Quote currency, `price_basis`, rating and link.

### Output
Follow `show`.

### If it fails
Drop narrow `query` words on empty results (`next`).

### Cost and time
Free; ~2–4 s.

## Workflow: Klook

### When
Klook ticket/activity check.

### Check first
Prefer `compare_ticket_sellers` (includes Klook dated calendar) or browser on klook.com.

### Inputs
Attraction/activity name, date, party, currency.

### Steps
1. Call `compare_ticket_sellers(...)`, then follow `handoff` for full inclusions/redemption.

### Limits
Standalone Klook search is hidden (DataDome 403); use `compare_ticket_sellers` or browser.

### Verify
Dated price vs "from" price stated.

### Output
Follow `show`.

### If it fails
Hand off Klook search link.

### Cost and time
Inside `compare_ticket_sellers` (~US$0.03, cached 1h).

## Workflow: KKday

### When
KKday ticket/activity check.

### Check first
Prefer `compare_ticket_sellers` (includes KKday dated calendar) or browser on kkday.com.

### Inputs
Attraction/activity name, date, party, currency.

### Steps
1. Call `compare_ticket_sellers(...)`, then follow `handoff` for full inclusions/redemption.

### Limits
Standalone KKday search is hidden; use `compare_ticket_sellers` or browser.

### Verify
Package name and date match ask.

### Output
Follow `show`.

### If it fails
Hand off KKday link.

### Cost and time
Inside `compare_ticket_sellers` (~US$0.015–0.025, cached 1h).

## Workflow: Compare activities

### When
Comparing 2–3 tours or ticket options side by side.

### Check first
`compare_ticket_sellers` (tickets) or `search_activities` (tours).

### Inputs
Options, date, party, currency.

### Steps
1. Gather dated totals, inclusions, exclusions, cancellation and redemption for each option.
2. Put official channel first beside resellers.

### Limits
Never mix different ticket tiers without flagging the difference.

### Verify
Every cell carries source + read time or "not confirmed".

### Output
Follow `show`: one table, cheapest marked with trade-offs, gaps, one next step.

### If it fails
Show checked options and name unchecked ones.

### Cost and time
Free to ~US$0.06 depending on sellers.
