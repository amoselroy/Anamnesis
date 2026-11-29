# WORLD PATTERN 2026-11-27 — System recency windows create invisible scope boundar

*ID: passage-524b5fcb-3e81-41ae-b2cf-cb9927169aae*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-27 — System recency windows create invisible scope boundaries in historical queries — 2026-11-27

PRINCIPLE: Data-filtering systems that silently exclude older records based on recency thresholds create invisible scope boundaries where queries return zero results even though historical data exists in the system elsewhere.

NARRATIVE: Paragon's listing search returns active listings and "recent" expired/withdrawn/rented listings, but only within a 45-day window. Listings older than 45 days are silently excluded from search results as if they never existed, even though they remain in the database as historical records. This recency boundary is not surfaced to the user; a query for a withdrawn listing returns "not found" if the withdrawal occurred 46+ days ago, indistinguishable from never having existed. When interfacing with systems that have implicit recency filters, the absence of results cannot be distinguished from true absence. The pattern: query results from systems with implicit recency filtering are ambiguous—they mean either "doesn't exist" or "exists but older than the recency window." Documentation or explicit scope parameters are necessary to remove the ambiguity.
