# SESSION CHUNK 2026-11-27 — Paragon Listing Extraction and Line Formatting

*ID: passage-416caec6-fd77-49bf-ba8b-faa983231964*
*Created: 2026-11-29*

---

SESSION CHUNK 2026-11-27 — Paragon Listing Extraction and Line Formatting

STRUCTURED
Files: C:\Users\Amos\projects\showings\login_session.py, C:\Users\Amos\projects\showings\config.json, C:\Users\Amos\projects\showings\.gitignore, C:\Users\Amos\projects\showings\paragon.py, C:\Users\Amos\AppData\Local\Temp\claude\013b21368d7f50b6\d1f488ff-322f-472a-bb03-0264330c9444\scratchpad\show_visits.py, C:\Users\Amos\.claude\projects\C--Users-Amos\memory\project_showings_automation.md, C:\Users\Amos\.claude\projects\C--Users-Amos\memory\MEMORY.md, C:\Users\Amos\projects\showings\lines.py, C:\Users\Amos\projects\showings\towns.py, C:\Users\Amos\projects\showings\explore1.py, C:\Users\Amos\projects\showings\explore2.py, C:\Users\Amos\projects\showings\settings.py, C:\Users\Amos\projects\showings\explore3.py, C:\Users\Amos\projects\showings\explore4.py, C:\Users\Amos\projects\showings\explore5.py, C:\Users\Amos\projects\showings\explore6.py, C:\Users\Amos\projects\showings\explore7.py, C:\Users\Amos\projects\showings\listing.py, C:\Users\Amos\projects\showings\try_lookup.py, C:\Users\Amos\projects\showings\resolve.py, C:\Users\Amos\projects\showings\try_resolve.py, C:\Users\Amos\projects\showings\visit.py, C:\Users\Amos\projects\showings\preview_visit.py, C:\Users\Amos\projects\showings\explore8.py, C:\Users\Amos\projects\showings\st_probe.py, C:\Users\Amos\projects\showings\st_grid.py, C:\Users\Amos\projects\showings\st_book.py, C:\Users\Amos\projects\showings\st_links.py, C:\Users\Amos\projects\showings\explore9.py, C:\Users\Amos\projects\showings\st_cancel.py, C:\Users\Amos\projects\showings\access.py, C:\Users\Amos\projects\showings\test_access.py, C:\Users\Amos\projects\showings\st_history.py, C:\Users\Amos\projects\showings\match.py, C:\Users\Amos\projects\showings\conflicts.py, C:\Users\Amos\projects\showings\plan.py, C:\Users\Amos\projects\showings\check_conflicts.py, C:\Users\Amos\projects\showings\visit_cli.py, C:\Users\Amos\.claude\skills\visit\SKILL.md, C:\Users\Amos\AppData\Local\Temp\claude\013b21368d7f50b6\d1f488ff-322f-472a-bb03-0264330c9444\scratchpad\events_test.json, C:\Users\Amos\projects\showings\travel.py, C:\Users\Amos\projects\showings\backtest.py, C:\Users\Amos\projects\showings\st_form.py, C:\Users\Amos\projects\showings\st.py, C:\Users\Amos\projects\showings\st_run.py, C:\Users\Amos\projects\showings\book_tour.py, C:\Users\Amos\projects\showings\explore2b.py, C:\Users\Amos\projects\showings\explore2c.py, C:\Users\Amos\projects\showings\fixtures\confirm_14e42nd_3.txt, C:\Users\Amos\projects\showings\fixtures\confirm_492broadway_2.txt, C:\Users\Amos\projects\showings\apply_emails.py, C:\Users\Amos\projects\showings\gmail_probe.py, C:\Users\Amos\projects\showings\email_text.py, C:\Users\Amos\projects\showings\google_clients.py, C:\Users\Amos\projects\showings\google_auth.py, C:\Users\Amos\projects\showings\daemon.py, C:\Users\Amos\projects\showings\test_daemon.py, C:\Users\Amos\projects\showings\install_daemon.ps1, C:\Users\Amos\.claude\projects\C--Users-Amos\memory\feedback_backslash_trap_in_patch_scripts.md, C:\Users\Amos\projects\showings\legal\index.html, C:\Users\Amos\projects\showings\legal\privacy.html, C:\Users\Amos\projects\showings\legal\terms.html
Errors: Permission for this action was denied by the Claude Code auto mode classifier. R; Exit code 127
/usr/bin/bash: line 1: jq: command not found; The MCP server returned HTTP 400 for this tool call. Server error detail: Invali; Exit code 1
URL: https://hudson.paragonrels.com/ParagonLS/Home/Default.mvc
Trac; Exit code 1
Traceback (most recent call last):
  File "C:\Users\Amos\projects\s; Exit code 1
Traceback (most recent call last):
  File "<string>", line 1, in <m; File does not exist. Note: your current working directory is C:\Users\Amos\proje; Exit code 1
link: Return to listings | javascript:backToListings();
link:  | /H; Exit code 1
url: https://schedulingsso.showingtime.com/Requests
Traceback (most; Exit code 1
gh -> not found
git -> C:\Program Files\Git\cmd\git.exe; Permission to use PowerShell denied by plugin cc-plugin-privacy: This call was r
Tools used: Bash, mcp__claude_ai_Google_Calendar__search_events, PowerShell, Write, Grep, Glob, Edit, Read, mcp__claude_ai_Google_Calendar__list_events, mcp__claude_ai_Gmail__search_threads, mcp__claude_ai_Gmail__get_message, mcp__claude_ai_Google_Calendar__list_calendars, ToolSearch, mcp__claude_ai_Google_Calendar__create_event, mcp__claude_ai_Google_Calendar__delete_event, mcp__claude_ai_Google_Calendar__update_event, WebSearch, TaskStop

SUMMARY
Once login was stable, Daimon explored Paragon's search interface and found the POWER SEARCH box on the home page accepts an address or MLS number and returns a dropdown of matching listings with status (Active, Active Rental, Rented, Withdrawn, etc.). Daimon built a strict resolver that returns exactly one listing when possible, or flags ambiguity (e.g., multiple units in the same building without a unit number) for Amos to resolve.

Key discoveries:
- **Fuzzy matching**: bare addresses like "45 broadway bayonne" return multiple fuzzy hits; units are required when a building has multiple active listings.
- **Recency window**: rented, withdrawn, and expired listings are only shown as "recent" if they occurred within a 45-day window (configurable). Listings older than that are silently ignored as historical.
- **Status categories**: Active, Active Rental, and recent (rented/withdrawn/expired/cancelled) listings are schedulable. Under Contract and Atty Review are treated as not found (Daimon clarified this with Amos, who confirmed it was ahead of his initial expectations).

Daimon built the line formatter that reproduces Amos's calendar format: `MLS - ADDRESS - AGENT NAME PHONE - RENT - UTILITIES - [SPLIT]`. The test against sample line 260020216 (45 Broadway #23 Bayonne) matched perfectly: `$1,695 (H+HW+G)` with water left out as Amos specified.

An important gap remained: lockbox codes and showing instructions don't live in the Paragon listing report. Amos confirmed they come from the listing agent upon communication or from the ShowingTime confirmation process itself.
