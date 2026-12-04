# SESSION CHUNK 2026-12-03 — Static Foundational Documents and Dynamic Hook Output

*ID: passage-cff62b42-abca-4bf3-b401-8d976405d48f*
*Created: 2026-12-03*

---

SESSION CHUNK 2026-12-03 — Static Foundational Documents and Dynamic Hook Output

STRUCTURED
Files: C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\compare_archive.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\compare_archive2.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\scan_meta.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\scan_noorigin.py, C:\Users\Amos\.claude\memshepherd\hooks\chunk_archive.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\dryrun_new_vs_old.py, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\context_audit.py, C:\Users\Amos\.claude\memshepherd\hooks\session_start.py, C:\Users\Amos\.claude\CLAUDE.md, C:\Users\Amos\.claude\memshepherd\constitution\CONSTITUTION.md, C:\Users\Amos\.claude\memshepherd\daimons-amendment.md, C:\Users\Amos\AppData\Local\Temp\claude\s\986997510264\scratchpad\list_blocks.py
Errors: none
Tools used: Grep, Read, PowerShell, ListAgents, ToolSearch, Glob, Write, Edit, Bash, Agent, mcp__plugin_vercel_vercel__list_teams, mcp__plugin_vercel_vercel__list_projects

SUMMARY
A critical correction occurred when the user pointed out that the Constitution and Amendment should be static foundational documents, not regenerated from Letta blocks each session. Review of the code confirmed this was a misunderstanding: `session_start.py` actually reads both files from the repo, not from Letta blocks. Only persona and human are generated from Letta blocks by the hook.

The design was refined:
- **Constitution and Amendment:** static repo files, imported directly by CLAUDE.md, never touched by the hook
- **Persona and human:** written by the hook each session from Letta blocks, also imported by CLAUDE.md

Both foundational documents were timestamped at their top to record when they were last edited and when the current session loaded them, using git's file modification times and UTC timestamps.

The plan then shifted: rather than continue loading test files, replace them with real imports. The hook was modified to:
1. Write persona and human to `loaded/persona.md` and `loaded/human.md` atomically, with failure safety
2. Stop outputting the Constitution, Amendment, persona, and human into its own message (they were duplicates)

CLAUDE.md was updated to import:
- `loaded/persona.md` (Letta, written by hook)
- `loaded/human.md` (Letta, written by hook)
- `constitution/CONSTITUTION.md` (static repo file)
- `daimons-amendment.md` (static repo file)

This change removed ~325k characters of test filler and replaced it with ~66k characters of real foundational content. The hook was run by hand to create the first versions of persona.md and human.md, and the hook's own output size dropped from 254k to 189k characters (patterns and intuitions only, now sitting in the hook's preview and no longer duplicated elsewhere).
