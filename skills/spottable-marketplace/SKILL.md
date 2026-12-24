---
name: spottable-marketplace
description: Search Facebook Marketplace, shortlist real listings, inspect photos, and run local price-comp and scam checks using the Spottable MCP server without wasting credits.
---

# Spottable Marketplace Workflow

Use the Spottable MCP tools (`search_marketplace`, `get_listing`, `get_listings`, `get_listing_photos`, `analyze_listing`, `account_status`) in a shortlist-first sequence so every credit goes toward real candidates.

## Workflow

1. **Shortlist with `search_marketplace`**
   - Pass a clear `query` and a human-readable `location` (for example `"Sydney, NSW"` or `"Austin, TX"`), plus `priceMin` / `priceMax` / `radiusKm` when the user gave a budget or distance.
   - Filter out obvious dealers, parts-only posts, rentals, or wrong models from the returned cards before spending detail credits.

2. **Inspect shortlisted candidates**
   - For 1 candidate, call `get_listing`.
   - For 2 to 10 candidates, batch them in one `get_listings` call.
   - Surface missing facts (odometer, title/registration status, condition, location) explicitly — never treat missing details as safe.

3. **Fetch photos only when useful**
   - Call `get_listing_photos` when visual inspection helps (damage, wear, accessories, box-only stock photos) or when the user asks to see images.

4. **Vet finalists with `analyze_listing`**
   - Call `analyze_listing` on top finalists for local Facebook Marketplace price comps, a deal verdict, red flags, and a suggested opening message.
   - Matching cached analyses are free; fresh analyses cost 1 credit.

5. **Respect the read-only boundary**
   - Spottable never messages sellers or buys items. Always include the direct Facebook Marketplace listing URL so the user can message the seller themselves.
   - If a tool returns a recovery URL (upgrade, restore access, or buy credits), share that clickable URL directly with the user.
