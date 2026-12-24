# Card & perks feed — provenance contract

Dated snapshots of **official issuer product data**, fetched by
`scripts/fetch_card_feed.py` (curl against the issuer's own domain; the
pages are server-rendered) and committed here for review.

## Rules (binding, from the 2026-12-24 feedback round)

1. **Official sources only.** Every entry carries `officialUrl` (the
   issuer's own page) and the fetch date in the filename
   (`<issuer>_perks_<YYYY-MM-DD>.json`). Aggregators are never a source.
2. **Dated, never "current".** Perks and fees change; a snapshot is a
   snapshot. Consumers must show the fetch date ("as of …") and must not
   present figures as live facts.
3. **Agent-run, human-reviewed.** The fetcher is run by the agent
   (terminal egress); the JSON is reviewed in the diff before commit.
   The user never fills these fields in.
4. **Verify-before-rely.** The JSON `note` field says to verify against
   the issuer before acting on figures.
5. **No user data, no secrets.** Product marketing pages only.

## Consumption (planned)

The in-app "Update card & perks data" action (its own network purpose,
NOT gated behind GitHub sync, per user directive 2026-12-24) will ship
the bundled snapshot as the default and accept a configurable feed URL
for live refresh; preview + apply + audit on confirm. Until that ships,
this directory is the source of truth for catalog enrichment.

## Coverage so far

- `icici_perks_2026-12-24.json` — 7 ICICI products (Coral, RubyX,
  Sapphiro, Emeraude, Amazon Pay, MakeMyTrip co-brand, RuPay UPI).
  Verified against the official hub (1.5 MB server-rendered HTML) on
  2026-12-24: catalog entries `icici-cashback`,
  `icici-instant-platinum`, `icici-white-contactless`, `icici-student`
  and `icici-infinia` have NO current official ICICI product page, and
  the `coral-rupay-card` slug 301-redirects to the generic RuPay UPI
  page — none of these are mapped (mapping a redirect target would
  misattribute content, which this contract forbids).
  TODO: remaining issuers (HDFC, SBI, Axis, Kotak, IDFC, AU, SC, Amex)
  — site reachability from this machine varies; the old icicibank.com
  host is walled but www.icici.bank.in (official successor domain)
  serves server-rendered HTML and sitemaps. HDFC/Axis/IDFC landings
  arrive via the r.jina.ai reader but are marketing shells without
  structured per-product fee/perk data; SBI is walled even to the
  reader. Revisit with native web tools (enabled for sessions after
  2026-12-24) rather than forcing unverified lines into the feed.