# WORLD PATTERN 2026-11-29 — Startup memory footprint from Constitution/Amendment 

*ID: passage-85f96fda-710b-49d6-a3a0-914fb992f0eb*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-29 — Startup memory footprint from Constitution/Amendment documents in live context — 2026-11-29

PRINCIPLE: Foundational documents loaded into every inference context window should be evaluated for token cost and either compressed, versioned separately, or moved to external reference if size exceeds a fixed threshold.

NARRATIVE: During the audit, full startup loads were truncated to 2KB previews because the Constitution and Amendment together account for significant token overhead (230.2KB MemShepherd memory file) that gets injected on every session start. This is not a defect—these documents ground the system's philosophy and agent identity. But the cost scales: a system with five foundational documents at similar size rapidly exhausts context window before any work can proceed. The tradeoff is explicit: include foundational material in context (agent sees itself in real-time philosophical context) or externalize it (save tokens but lose integration). Systems should measure and decide this consciously rather than allowing document accumulation to silently consume context budget.
