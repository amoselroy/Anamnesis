# WORLD PATTERN 2026-11-28 — Fragile cross-project dependency elimination through 

*ID: passage-af013e8a-e373-4b17-adee-4ed758ee492f*
*Created: 2026-11-29*

---

WORLD PATTERN 2026-11-28 — Fragile cross-project dependency elimination through credential consolidation — 2026-11-28

PRINCIPLE: Hidden inter-project dependencies (reading secrets from external project directories) are technical debt that becomes visible only when the external project moves or is renamed, breaking dependent systems silently.

NARRATIVE: Showings authentication was reading Paragon credentials from a fallback path in the Expireds project repository (`C:\Users\Amos\Documents\My Google Docs\RE\Campaigns\Expireds\Repo`). This dependency was not obvious from the Showings codebase alone and would break silently if the Expireds repo moved, was archived, or was renamed. Moving all three credential pairs to Windows user-level environment variables consolidated secrets to a central location and eliminated the cross-project coupling. The refactor was not motivated by imminent failure but by recognizing the structural risk as unacceptable for infrastructure that must run unattended. This pattern generalizes: when a system's functioning depends on external resources that are neither contractually guaranteed nor architecturally visible, that dependency should be treated as a correctness issue, not a convenience.
