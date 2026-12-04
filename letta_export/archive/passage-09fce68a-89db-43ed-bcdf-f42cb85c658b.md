# SESSION CHUNK 2026-12-03 — Refining the Exporter to Correctly Label and Filter T

*ID: passage-09fce68a-89db-43ed-bcdf-f42cb85c658b*
*Created: 2026-12-03*

---

SESSION CHUNK 2026-12-03 — Refining the Exporter to Correctly Label and Filter Transcript Content

STRUCTURED
Files: C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\compare_archive.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\compare_archive2.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\scan_meta.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\scan_noorigin.py, C:\Users\Amos\.claude\memshepherd\hooks\chunk_archive.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\dryrun_new_vs_old.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\context_audit.py, C:\Users\Amos\.claude\memshepherd\hooks\session_start.py, C:\Users\Amos\.claude\CLAUDE.md, C:\Users\Amos\.claude\memshepherd\constitution\CONSTITUTION.md, C:\Users\Amos\.claude\memshepherd\daimons-amendment.md, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\list_blocks.py
Errors: none
Tools used: Grep, Read, PowerShell, ListAgents, ToolSearch, Glob, Write, Edit, Bash, Agent, mcp__plugin_vercel_vercel__list_teams, mcp__plugin_vercel_vercel__list_projects

SUMMARY
The user identified that volume waste from redundant archiving — particularly test files and compaction summaries being re-processed repeatedly — was significant over time. A systematic investigation of the transcript entry flags revealed the structure needed to fix this.

An audit of all entries across 13 transcript files (411 user entries, 78MB total) found that:
- All genuine human input carries `origin: human` and `isMeta: false`
- Compaction summaries carry an explicit `isCompactSummary: true` flag
- Subagent hand-backs carry `isMeta: true`, `origin.kind: "peer"`, and `promptSource: "system"`
- Task-notification entries have `origin: "task-notification"` or `origin: "system"`
- Older slash-command records carry no `origin` field at all

A revised filtering rule was designed:
- **Keep as `User:`** entries with `origin: human`
- **Keep, labeled `Peer (<name>):`** entries with `origin: "peer"`
- **Skip entirely:** `isMeta` entries (unless peer), `isCompactSummary` entries, entries with `origin` of `task-notification` or `system`
- **Skip with fallback matching:** no-`origin` entries starting with command markers or bash wrappers

The exporter was then modified in `chunk_archive.py` to implement these rules through a new `user_entry_speaker()` classifier function. A dry run against an older session (`a5e626ff`) showed the effect: chunk 2 dropped from 44,212 to 25,485 characters (42% saved) by removing its compaction summary; chunk 3 dropped from 38,270 to 18,183 characters (52% saved). The subagent hand-back was retained and relabeled correctly. Turn counts and preview text were updated consistently across all downstream functions that depend on the classifier.

The changes compiled successfully but were only verified through replay logic, not a live archive run. A note was made that existing archived passages would not be retroactively cleaned — only new archives apply the filters.
