# Flights

Follow `show` and `next` from each tool answer. Compare all-in totals (with bags when asked) side by side, direct airline channel included.

## Workflow: Flight search

### When
Fixed route and dates ("flights HKG to Taipei 10 to 17 Apr").

### Check first
Connector `search_flights` (free); fallback: Google Flights in browser.

### Inputs
Origin/destination IATA (`find_airports`), `departure_date`, optional `return_date`, `adults`, `cabin`, `currency`.

### Steps
1. Call `search_flights(origin, destination, departure_date, return_date, adults, cabin, currency, fare_rules=true)` when bags/change/refund rules matter (or default `fare_rules=false` for quick price checks).
2. For a carrier missing from top round-trip results (e.g. an LCC or preferred carrier), re-call with `airlines=["XX"]`.
3. Follow `handoff` for any unread airline bag/change/refund rules on the airline's own page, then send `read_back`.
4. Only if `confirm_flight` is in `tools/list`, use it on the final chosen flight for NDC/GDS fare brands.

### Limits
1–9 adults; 1–10 `outbounds` on round trips.

### Verify
Prices match exact dates, party, currency and tax-included basis; airline rules carry link + read date.

### Output
Follow `show`: one-line answer, one table (airline/flight numbers/times/stops/duration, fare & bags, total, gap to cheapest, link), assumptions/gaps, one next step from `next`.

### If it fails
`GOOGLE_THROTTLED`/`UNAVAILABLE`: retry after the stated wait or hand off Google Flights URL.

### Cost and time
`search_flights` free (~5–30 s); `fare_rules=true` ~US$0.00015/airline page (cached 1h).

## Workflow: Cheapest dates

### When
Flexible dates in a window ("cheapest week in April").

### Check first
Connector `search_dates` (free).

### Inputs
Origin, destination, `start_date`, `end_date`, `trip_nights`, `adults`, `currency`.

### Steps
1. Call `search_dates(...)`.
2. Follow `next` to call `search_flights` on the cheapest dates.

### Limits
At most 31 days per window (1 page load/day).

### Verify
Every date price matches `trip_nights` and `currency`.

### Output
Follow `show`: cheapest dates table with links and one next step.

### If it fails
`PAGE_LOADS`: narrow the window to 14 days.

### Cost and time
Free; ~20–30 s.

## Workflow: Explore destinations

### When
Open destination ("where can I fly from HKG in May?").

### Check first
Connector `search_explore` (free).

### Inputs
`origin`, `departure_date`, `trip_nights`, `currency`.

### Steps
1. Call `search_explore(...)`.
2. Hand top picks to `search_flights` once chosen.

### Limits
One origin and window per call.

### Verify
Currency and dates match ask.

### Output
Follow `show`: destination table with dates, price and link.

### If it fails
Retry once or ask the traveller for 2–3 candidate cities.

### Cost and time
Free; ~5 s.

## Workflow: Skyscanner sellers

### When
Deprecated fallback only when explicitly asked to cross-check Skyscanner.

### Check first
Prefer `search_flights` + airline direct channel (or Skyscanner in the browser, read only).

### Inputs
Origin, destination, dates, `adults`, `currency`.

### Steps
1. Prefer `search_flights` + direct airline hand-off.

### Limits
Unofficial scraper; hidden by default.

### Verify
Quote seller, link and `checked_at`.

### Output
Follow `show`.

### If it fails
Stand on Google Flights + airline direct page.

### Cost and time
~US$0.03 if enabled; 20–40 s.
