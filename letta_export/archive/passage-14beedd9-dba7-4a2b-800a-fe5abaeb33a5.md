# SESSION CHUNK 2026-12-01 — This session is being continued from a previous conve

*ID: passage-14beedd9-dba7-4a2b-800a-fe5abaeb33a5*
*Created: 2026-12-02*

---

SESSION CHUNK 2026-12-01 — This session is being continued from a previous conversation that ran out of con

STRUCTURED
Files: C:\Users\Amos\projects\memshepherd-design\hooks_fix1\test_ticket_saves.py, C:\Users\Amos\projects\memshepherd-design\hooks_fix1\chunk_archive.py, C:\Users\Amos\Documents\My Google Docs\DEV\MemShepherd\ARCHITECTURE.md, C:\Users\Amos\.claude\projects\C--Users-Amos\memory\project_memshepherd_next_session.md, C:\Users\Amos\projects\memshepherd-design\hooks_fix1\test_ticket_order.py, C:\Users\Amos\.claude\projects\C--Users-Amos\memory\MEMORY.md
Errors: File content (398.7KB) exceeds maximum allowed size (256KB). Use offset and limi
Tools used: Grep, Glob, Read, Bash, Write, Edit

SUMMARY
**TOPIC: Fix (3) — Oldest-first ticket processing by timestamp rather than session ID**

Amos approved fix (3), which sorts tickets by the `YYYYMMDD_HHMMSS` timestamp embedded at the end of the filename instead of the session ID at the beginning. This ensures older sessions' tickets are processed before newer ones, maintaining correct temporal order in the World block and orientation. The agent wrote three test cases covering the sort key function, edge cases (names without timestamps), and a full `process_queue` run verifying the older ticket processed first. All three failed on the unchanged code and passed after the change. The fix added a helper function `ticket_sort_key` and modified `process_queue` to use it. Deployment to live as commit `812db4f` left all existing test suites passing. ARCHITECTURE.md was updated to reflect oldest-first processing, replacing an earlier note about filename order not being time order. The fix was confirmed as small enough (one line + one test file) that compaction could wait until after (4)–(7) were ready for discussion.
