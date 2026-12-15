# Choosing a hotel

Rank by fit to the brief first, then compare sellers room by room — always including the hotel's own direct site. Follow `show` and `next` from each tool response.

## Workflow: Hotel shortlist

### When
Open hotel brief ("find me 3 quiet luxury hotels in Lisbon", "cheap clean room for 3 in Taipei").

### Check first
Connector `hotel_shortlist` (paid, up to US$0.06).

### Inputs
`areas` (1–5), `check_in`, `check_out`, `adults` (per room), `rooms`, `tier`, `style`, `must_haves`, `max_per_person_night`, `currency`, `said`.

### Steps
1. Call `hotel_shortlist(...)`.
2. Use `hotel_shortlist(mode="more", search_id=<id>)` for extra rows or `hotel_shortlist(mode="verify", search_id=<id>, items=[...])` for an unverified pick.
3. Follow `next` to call `compare_hotel_sellers` on the top pick once the traveller narrows down (or when asked to book the best one).

### Limits
Up to 5 areas, 6 verified hotels per run, US$0.06 paid cap per run.

### Verify
Never rank cheapest-first; flag unconfirmed beds, shared bathrooms, and recent negative review trends.

### Output
Follow `show`: one-line answer, one table in rank order, review themes & why lines below, gaps/assumptions, one next step.

### If it fails
Retry once or fall back to `search_hotels` + `hotel_shortlist(mode="details")`.

### Cost and time
~US$0.002–0.02 (cap US$0.06), 40–90 s.

## Workflow: Hotel search

### When
Quick Google Hotels lookup or finding an `entity_key` for a named hotel.

### Check first
Connector `search_hotels` (free).

### Inputs
`query`, `check_in`, `check_out`, `adults`, `currency`.

### Steps
1. Call `search_hotels(...)`.
2. Pass the chosen hotel's `entity_key` to `hotel_shortlist(mode="details")` or `compare_hotel_sellers`.

### Limits
Headline nightly prices only until sellers are checked.

### Verify
Exact dates, party and currency.

### Output
Follow `show`: hotel table with headline-price caveat.

### If it fails
`UNAVAILABLE`: retry after wait or hand off Google Hotels URL.

### Cost and time
Free; ~3–5 s.

## Workflow: Hotel details

### When
All Google Hotels seller rows, location scores, and review topics for one `entity_key` (free).

### Check first
Connector `hotel_shortlist(mode="details")` (free).

### Inputs
`entity_key`, `check_in`, `check_out`, `adults`, `currency`.

### Steps
1. Call `hotel_shortlist(mode="details", entity_key=<k>, check_in=<d1>, check_out=<d2>, adults=<n>)`.
2. Follow `next` to `compare_hotel_sellers` when comparing rooms across Booking.com, Agoda, Trip.com, Expedia and the hotel's own site.

### Limits
Rates are Google's partner feed; member rates are not read.

### Verify
Occupancy fits `adults`; tax status stated or "not confirmed".

### Output
Follow `show`.

### If it fails
Retry once; check hand-off links.

### Cost and time
Free; ~3–5 s.

## Workflow: Hotel sellers

### When
Compare one hotel room by room across Booking.com, Agoda, Trip.com, Expedia, the hotel's own site and other sellers.

### Check first
Connector `compare_hotel_sellers` (paid, ~US$0.035).

### Inputs
`entity_key`, `check_in`, `check_out`, `adults`, `currency`, optional `read_back`, `partner_offers`.

### Steps
1. Call `compare_hotel_sellers(...)`.
2. Execute any `handoff` (direct hotel site, unread OTA, or signed-in member price) when you have a browser, then pass `read_back`.
3. Pass offers from any first-party hotel connector in this chat via `partner_offers`.

### Limits
6 rooms per page (`offset` for more); cached 1h; 30–100 s.

### Verify
Every row states total + tax status, inclusions/cancellation, `checked_at` and direct booking link.

### Output
Follow `show`: one-line answer, one 6-column table (seller, total with tax, inclusions & cancellation, checked at, gap to cheapest, link), other rooms/sellers/reviews/perks below, gaps, one next step.

### If it fails
Partial seller timeouts: follow `next` retry (already-read sellers return free) or hand off unread sellers.

### Cost and time
~US$0.035/hotel (cached 1h), 30–100 s.
