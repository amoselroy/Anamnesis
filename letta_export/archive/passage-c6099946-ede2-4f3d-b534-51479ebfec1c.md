# WORLD PATTERN 2026-11-28 — Read-only canary monitoring for third-party infrastru

*ID: passage-c6099946-ede2-4f3d-b534-51479ebfec1c*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-28 — Read-only canary monitoring for third-party infrastructure change detection — 2026-11-28

PRINCIPLE: Schedule periodic read-only monitoring that detects structural changes in third-party systems without modifying anything, using a reference entity whose response structure indicates whether the system remains compatible.

NARRATIVE: The ShowingsDaemon depends on consistent HTML structure in Paragon (MLS listings) and ShowingTime (booking interface). These platforms change their UI without notice. Rather than discovering breakage when automated booking fails, a nightly canary task at 3:30 AM (safe window outside business hours) logs into Paragon, opens a known reference listing, and reads specific fields to verify they're still present and formatted correctly. The check books nothing and changes nothing — it's purely observational. If the page structure has drifted (fields missing, format changed, page unloadable), it alerts immediately. This catches infrastructure incompatibility before it crashes production bookings. The pattern generalizes: any system depending on third-party platforms should have a read-only health check that observes a fixed reference entity rather than attempting fixes; observation cost is negligible and early warning prevents cascading failures.
