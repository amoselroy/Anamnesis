# WORLD PATTERN 2026-11-29 — Lock renewal as alive-signal in multi-worker resource

*ID: passage-a9c67561-f21a-4f71-bbfb-b2bb0d84bb77*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-29 — Lock renewal as alive-signal in multi-worker resource pools — 2026-11-29

PRINCIPLE: When multiple workers compete for a single resource, the absence of lock renewal will trigger false-abandoned-resource detection, allowing a competing worker to assume the lock even though the original holder is still operating.

NARRATIVE: During the infrastructure audit, the archive worker was holding a lock acquired at 19:40 UTC (roughly 2:40 PM Eastern). The lock system has a 11-minute timeout, intended to catch truly abandoned locks. However, if the worker continued operating past the first 11 minutes without renewing the lock timestamp, a competing job (like the trim job) could read the old timestamp, believe the lock was abandoned, and attempt to acquire it. This creates a race window where both workers might operate simultaneously on shared state. The design intent was correct (kill zombie locks) but the implementation gap is subtle: a lock file needs periodic timestamp updates throughout the holder's operation, not just creation at the start. This pattern generalizes beyond archives: any multi-worker system using staleness-detection to reclaim abandoned resources will silently create race conditions unless workers actively renew their claims.
