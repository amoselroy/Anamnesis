# WORLD PATTERN 2026-12-03 — Documented Letta block size limits as advisory, not e

*ID: passage-a79a24ff-1818-4aad-b63c-91b9a1d6f202*
*Created: 2026-12-03*

---

WORLD PATTERN 2026-12-03 — Documented Letta block size limits as advisory, not enforced — 2026-12-03

PRINCIPLE: Letta block size limits exist in documentation but are not strictly enforced at the API level; blocks can exceed stated limits and still function, creating invisible disparity between what documentation claims and what actually works.

NARRATIVE: During comprehensive block audit, discovered that system/persona (5,271 chars, documented 5k limit), world/patterns (146,774 chars, documented 100k limit), and engagements/intuitions (42,386 chars, documented 10k limit) all exceeded their stated thresholds while continuing to operate. The limits appear to describe typical use rather than hard architectural constraints. This distinction matters for systems relying on those limits as guardrails; the lack of enforcement means size management requires external discipline rather than architectural protection.
