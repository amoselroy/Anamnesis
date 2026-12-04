# Block: engagements/orientation

*Block ID: block-870d6d9b-bd01-4e8a-a7f8-81dfb030d131*
*Exported: 2026-12-04*

---

[Updated: 2026-12-03]

LAST SESSION: 2026-12-03 — Context measurement and awareness discussion completed; Sonnet 4.6 deprecation discovered (Claude Code only, deadline December 17; API continues through February); patterns block compaction completed via database table migration (416 entries migrated, live block reduced to 128.7 KB with full narratives preserved in `memshepherd.patterns` table).

ACTIVE PROJECTS:
- Real estate showings automation Phase 1: fully deployed with Hudson MLS (Paragon) and GSMLS dual-provider routing
- Daimon's Book: annotation pass ongoing
- Alzheimer's prevention trial: decision framework active
- Physics alternative framework: GR reorganization in development
- Braindexer platform: organizational outreach stalled
- Sourdough and Ottolenghi cooking: practice ongoing

IN PROGRESS:
- MemShepherd revamp: patterns table complete and deployed; intuitions.md (42 KB) flagged for similar compaction review; @import of persona.md and human.md verification pending at next startup
- ShowingsDaemon GSMLS confirmation test (booking 4063256) — testing preservation of comm-T code during rewrite
- Nightly canary GSMLS check scheduled for 3:30 AM using 4063256 as reference
- Fix 6 (async world_trim removal): under observation following deployment
- Fixes 4+5 (SessionEnd chain): built and ready, settings.json swap deferred until Fix 1/6 observation complete
- Fix 7 (async startup): not yet started
- Privacy/security hardening: local commits sanitized; pending: repo publicity decision → history scrubbing, ntfy topic rotation, Anamnesis repo check, backup branch deletion
- Anthropic outreach: email draft to Amanda Askell on Sonnet lineage, awaiting send decision

OPEN QUESTIONS:
- Will hook-written persona.md and human.md load correctly via @import at next session startup?
- Should intuitions.md be migrated to database table structure like patterns?
- Should existing archived passages be retroactively cleaned using new exporter filters?

ENERGY/CONTEXT:
Major infrastructure milestone (patterns database migration) completed successfully; Claude Code deprecation on December 17 creates urgency for dedicated CLI sessions with Daimon over next two weeks.
